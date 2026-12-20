# Peta scripting penelitian ESP32-S3

Dokumen ini menjelaskan peran **26 script utama, 4 modul library, dan 1 file pengujian** yang ada di repository. Mulai dari alur eksperimen, kemudian gunakan tabel untuk menemukan script yang ingin dipelajari lebih dalam.

Di VS Code, buka file ini melalui **Markdown Preview Enhanced** untuk melihat keenam diagram Mermaid. Diagram alur utama juga tersedia sebagai [gambar SVG](mapping_scripting.svg) dan [source Mermaid](mapping_scripting.mmd).

## 1. Gambaran besar

Python dijalankan di komputer Windows. PlatformIO dan ESP-IDF membangun firmware C, sedangkan alat Espressif berkomunikasi dengan ESP32-S3 melalui serial. Script Python mengatur pekerjaan tersebut, menyimpan bukti, membaca kembali hasilnya, dan menghitung metrik penelitian.

```mermaid
flowchart TD
    A["1. Identitas run dan versi tool<br/>capture_versions.py"] --> B["2. Identitas hardware<br/>preflight.py + capture_efuse.py"]
    B --> C["3. Build dan arsip<br/>build_evidence.py"]
    C --> D["4. Flash dan boot<br/>Script sesuai skenario + capture_serial.py"]
    D --> E["5. Akuisisi raw flash<br/>acquire_flash.py"]
    E --> F["6. Analisis dump<br/>analyze_dump.py"]
    F --> G["7. Ringkasan eksperimen<br/>compare_results.py"]
    E -.-> H["Forensik lanjutan<br/>Ekstraksi app, NVS, credential"]
    E -.-> I["Metrik durasi dari log run<br/>compile_timing_metrics.py"]
    classDef setup fill:#e6f0ff,stroke:#4173b6,color:#102b4f
    classDef device fill:#fff0d9,stroke:#b7791f,color:#512c00
    classDef result fill:#e4f6ec,stroke:#38855d,color:#16442d
    classDef optional fill:#f1edfc,stroke:#8765bb,color:#38245d
    class A,B,C setup
    class D,E device
    class F,G result
    class H,I optional
```

Panah utuh menunjukkan urutan pekerjaan utama oleh operator. Panah putus-putus menunjukkan pekerjaan tambahan yang menggunakan bukti yang sudah ada. Khusus skenario aman, sebelum menjalankan firmware pertama kali, ikuti batas provisioning pada bagian 4.

| Skenario | Environment PlatformIO | Flash Encryption | Secure Boot V2 |
| --- | --- | --- | --- |
| `A_BASELINE` | `baseline` | OFF | OFF |
| `B_SECURE_BOOT` | `secure_boot` | OFF | ON |
| `C_FLASH_ENCRYPTION` | `flash_encryption` | ON | OFF |
| `D_FULL_SECURITY` | `full_security` | ON | ON |

Tabel menunjukkan konfigurasi yang direncanakan. Status aktual perangkat diperoleh dari eFuse dan bukti eksperimen. Repository saat ini memiliki direktori evidence untuk A, B, dan C. D mempunyai konfigurasi build dan memerlukan pelaksanaan tersendiri.

## 2. Memahami satu run eksperimen

Sebuah **run** adalah satu folder bukti dengan identitas skenario, board, waktu, dan ID unik. `--run` mengarahkan script ke folder yang sama agar hasil setiap tahap dapat dikorelasikan.

```text
evidence/<SCENARIO>/<timestamp>_<board_id>_<run_id>/
├── manifest.json          Identitas dan status terbaru run
├── events.jsonl           Kronologi kejadian eksperimen
├── audit.jsonl            Catatan perubahan manifest dan eksekusi command
├── host/                  Versi tool, command, stdout, stderr, durasi
├── build/                 Firmware hasil build, konfigurasi, SHA-256
├── device/                Identitas board, eFuse, log flashing
├── runtime/               Log boot, heartbeat, percobaan capture
├── acquisition/           Raw dump, metadata akuisisi, SHA-256
└── analysis/              Hasil marker scan dan forensik
```

### Alur baseline dari awal sampai hasil

Setiap baris berikut menunjuk file yang dijalankan pada tahap tersebut beserta data yang perlu diperiksa setelahnya.

| Step | Script | Cara bekerja | Bukti utama dalam run |
| --- | --- | --- | --- |
| 1 | [`capture_versions.py`](../scripts/capture_versions.py) | Membuat run baru jika `--scenario` dan `--board-id` diberikan. Merekam Python, PlatformIO, package, esptool, espefuse, espsecure, Git, OpenSSL dan host. | `manifest.json`, `host/versions.json`, `host/tool_versions.txt` |
| 2 | [`preflight.py`](../scripts/preflight.py) | Membaca port serial, chip dan flash ID. Memeriksa kapasitas 16 MiB dan mencatat PSRAM jika terdeteksi. Input marking dan wiring berasal dari operator. | `device/preflight.json`, `chip_info_raw.txt`, `flash_id_raw.txt` |
| 3 | [`capture_efuse.py`](../scripts/capture_efuse.py) | Memanggil `espefuse summary` untuk snapshot `before` atau `after` dengan `no-reset`. Mengambil JSON, menurunkan status security, dan membuat diff pada fase after jika kedua snapshot tersedia. | `device/efuse_before.json`, `efuse_after.json`, `efuse_diff.json`, raw text |
| 4 | [`build_evidence.py`](../scripts/build_evidence.py) | Memilih environment berdasarkan skenario, menjalankan `pio run -e ...`, menyalin artefak dan konfigurasi, lalu menghitung SHA-256. | `build/build.log`, `build/build_manifest.json`, resolved sdkconfig, BIN, ELF, map jika tersedia |
| 5 | [`flash_baseline.py`](../scripts/flash_baseline.py) | Memvalidasi run A, kapasitas flash 16 MiB, dan build berhasil. Menjalankan upload PlatformIO untuk baseline. | `device/flashing.log`, status `flashing_success` |
| 6 | [`capture_serial.py`](../scripts/capture_serial.py) | Membuka serial 115200 baud, merekam log boot/runtime serta timing setiap percobaan. Mencari banner dan heartbeat sebagai bukti boot, dan memeriksa kebocoran marker rahasia di log (SSID dikecualikan). | `runtime/capture_attempts/`, `serial_boot.log`, `serial_runtime.log`, `runtime_status.json` |
| 7 | [`acquire_flash.py`](../scripts/acquire_flash.py) | Mendeteksi sintaks esptool dan kapasitas flash aktual, memvalidasi range, menjalankan `read-flash`, kemudian mengukur ukuran dan hash dump. | `acquisition/flash_dump.bin`, `flash_dump.sha256`, `acquisition.json`, command dan log |
| 8 | [`analyze_dump.py`](../scripts/analyze_dump.py) | Menganalisis byte dari dump menggunakan library analisis, termasuk marker, distribusi byte, entropi, tabel partisi dan kandidat app image. | `analysis/analysis.json`, `analysis.txt`, `analysis_events.jsonl` |
| 9 | [`compare_results.py`](../scripts/compare_results.py) | Membaca manifest dan `analysis.json` dari tiap run, menggabungkan metrik dalam CSV/JSON. Merekam event agregasi dan dapat menandai A `COMPLETE` jika syarat lengkap. | `results/experiment_summary.json`, `results/experiment_summary.csv` |

Saat membaca command dari dokumentasi, `$run` adalah variabel PowerShell berisi path folder hasil step 1. `COMx` perlu diganti port aktual. Mode ROM download dipakai untuk pembacaan hardware, upload dan akuisisi. Mode boot normal dipakai untuk observasi aplikasi.

Contoh alur A dari root repository tersedia di [README.md](../README.md#exact-a_baseline-sequence) dan [tutorial A_BASELINE](tutorial_a_baseline.md). Untuk mempelajari parameter sebuah script biasa tanpa memulai eksperimen, misalnya gunakan `python scripts/acquire_flash.py --help`.

### Apa yang terjadi jika akuisisi gagal?

```mermaid
flowchart TD
    A["acquire_flash.py<br/>Validasi flash ID dan range"] --> B{"Read flash dijalankan?"}
    B -->|Tidak| C["Manifest: gagal validasi / tool<br/>Catatan dan log dipertahankan"]
    B -->|Ya| D{"Exit code dan ukuran dump"}
    D -->|Exit 0 dan ukuran tepat| E["SUCCESS<br/>Dump + SHA-256"]
    D -->|Ada byte, syarat sukses gagal| F["PARTIAL<br/>Dump + SHA-256"]
    D -->|Tidak ada byte| G["Status error atau timeout<br/>Metadata dan log"]
    E --> H["analyze_dump.py"]
    F --> H
    C --> I["compare_results.py"]
    G --> I
    H --> I
    classDef ok fill:#e4f6ec,stroke:#38855d,color:#16442d
    classDef fail fill:#fff0d9,stroke:#b7791f,color:#512c00
    class E,H,I ok
    class C,F,G fail
```

Jika dump tidak tersedia, `analyze_dump.py` dapat mencatat `NO_DUMP`. Analisis parsial menggambarkan byte yang berhasil dibaca saja. `compare_results.py` mempertahankan metrik yang belum teramati sebagai `null` dan mencatat status akuisisi. Percobaan berikutnya menggunakan folder run baru agar bukti lama tetap tersedia.

## 3. Script build dan library yang bekerja di belakang layar

### Build firmware

```mermaid
flowchart TD
    A["build_evidence.py<br/>Memilih environment"] --> P["PlatformIO<br/>platformio.ini"]
    P --> H["platformio_security_config.py<br/>Pre-script otomatis"]
    C["config/&lt;env&gt;/sdkconfig.defaults"] --> H
    H --> B["ESP-IDF build bootloader"]
    H --> F["ESP-IDF build aplikasi"]
    S["src/main.c + include/research_markers.h"] --> F
    T["Partition CSV sesuai environment"] --> O["Hasil partition table"]
    B --> R["Arsip build + SHA-256"]
    F --> R
    O --> R
    R --> G["verify_build_security_config.py<br/>Pemeriksaan flag FE (manual)"]
    classDef tool fill:#e6f0ff,stroke:#4173b6,color:#102b4f
    classDef artifact fill:#e4f6ec,stroke:#38855d,color:#16442d
    class A,P,H,B,F,G tool
    class R,O artifact
```

| File | Fungsi dan hubungan |
| --- | --- |
| [`platformio_security_config.py`](../scripts/platformio_security_config.py) | Hook SCons yang dipanggil otomatis melalui `extra_scripts` di `platformio.ini`. Mengubah path sdkconfig/defaults menjadi absolut dan meneruskannya ke CMake serta environment sehingga aplikasi dan bootloader menerima defaults skenario yang sama. Dibaca saat build PlatformIO. |
| [`verify_build_security_config.py`](../scripts/verify_build_security_config.py) | Membaca `config/sdkconfig.h` aplikasi dan `bootloader/config/sdkconfig.h`, memeriksa apakah `CONFIG_SECURE_FLASH_ENC_ENABLED` sesuai dengan environment yang dipilih. Menghasilkan PASS/STOP dan JSON jika `--json` diberikan. Pemeriksaan ini khusus flag Flash Encryption. Kelengkapan header, Secure Boot, partisi dan state eFuse memerlukan bukti tambahan. |

File konfigurasi dan kode firmware yang berhubungan langsung dengan script ini:

| File | Peran |
| --- | --- |
| [`platformio.ini`](../platformio.ini) | Mendefinisikan platform Espressif32, board, flash 16 MB, environment A–D dan hook build. |
| [`config/`](../config/) | Defaults ESP-IDF per environment, serta layout partisi recovery khusus C. |
| [`partitions.csv`](../partitions.csv) | Layout partisi umum, misalnya NVS dan application. |
| [`src/main.c`](../src/main.c) | Aplikasi firmware bersama A–D. Menyimpan marker NVS, menginisialisasi Wi-Fi, menggunakan marker sintetis, menulis banner dan heartbeat. |
| [`include/research_markers.h`](../include/research_markers.h) | Nilai marker pada firmware, sesuai definisi dalam `seed.md`. |

### Library Python (`scripts/lib/`)

Library dipakai melalui `import` oleh script utama. Contohnya, ketika membaca `acquire_flash.py`, baris `from lib.tools import ...` menunjukkan bahwa fungsi pemanggilan esptool sebenarnya berada di `tools.py`.

| File | Peran | Fungsi penting dan contoh pemakai |
| --- | --- | --- |
| [`lib/research_logger.py`](../scripts/lib/research_logger.py) | Fondasi manajemen evidence dan identitas run. | `ResearchRun.create`, `get_run`, `command`, `event`, `audit`, `update`, `sha256_file`, `write_new`, `write_json_new`. Dipakai hampir semua script utama. |
| [`lib/tools.py`](../scripts/lib/tools.py) | Adapter tooling Espressif dan PlatformIO. | `platformio_command`, `platformio_environment`, `module_command`, `esptool_subcommand`, `flash_size_bytes`, `parse_json_after_banner`, `observed_efuse_state`. Dipakai preflight, eFuse, build, akuisisi dan beberapa script forensik. |
| [`lib/analysis.py`](../scripts/lib/analysis.py) | Fungsi Python untuk membaca dan menafsirkan byte. | `MARKERS` (salinan nilai marker untuk sisi host), `scan_markers`, `entropy`, `byte_summary`, `dominated_regions`, `parse_partition_table`, `identify_app_images`. Dipakai `analyze_dump.py`, `capture_serial.py`, serta script ekstraksi. |
| [`lib/__init__.py`](../scripts/lib/__init__.py) | Penanda package `lib` untuk import Python. | File kosong. |

```mermaid
flowchart LR
    A["Script utama<br/>argparse + main()"] --> L["research_logger.py<br/>Identitas, log, hash"]
    A --> T["tools.py<br/>Susun dan parse command"]
    A --> P["analysis.py<br/>Pengolahan byte"]
    T --> V["PlatformIO / esptool / espefuse / espsecure"]
    L --> E["Folder evidence run"]
    P --> A
    classDef lib fill:#e6f0ff,stroke:#4173b6,color:#102b4f
    class L,T,P lib
```

Diagram ini menunjukkan hubungan pemakaian library secara umum. Setiap script mengimpor library yang sesuai dengan tugasnya.

Contohnya pada `run.command()` di `research_logger.py`, command dijalankan melalui `subprocess.run` dan hasilnya disimpan di `host/commands/<label>/` dalam `command.json`, `stdout.log`, dan `stderr.log`. Label yang sudah digunakan ditolak. `write_new()` memakai mode exclusive-create untuk melindungi file bukti dari overwrite. `manifest.json` sendiri diperbarui oleh `run.update()` dan perubahan bidang dicatat pada `audit.jsonl`.

## 4. Provisioning dan recovery skenario B, C, D

Bagian ini merupakan peta pemakaian dan batas tanggung jawab script. Langkah yang menulis firmware aman atau memicu first boot menggunakan review dan tindakan operator pada board yang telah diidentifikasi. First boot security dapat memprogram eFuse secara permanen.

| Script | Kapan dipakai | Fungsi / keluaran |
| --- | --- | --- |
| [`provisioning_plan.py`](../scripts/provisioning_plan.py) | Perencanaan B, C, atau D sebelum provisioning. | Menulis `device/provisioning_plan.json` yang berisi security yang diharapkan, intended changes, dan prasyarat. Fungsi `destructive_gate()` selalu menghentikan burn, termasuk ketika flag konfirmasi diberikan. |
| [`prepare_secure_boot.py`](../scripts/prepare_secure_boot.py) | Persiapan Secure Boot V2, khususnya workflow B. | Memanggil `espsecure digest-sbv2-public-key` terhadap keyfile, menyimpan digest BIN, hash dan `build/secure_boot_digest.json`. Tidak ada proses burn. |
| [`flash_secure_no_reset.py`](../scripts/flash_secure_no_reset.py) | Penulisan tiga signed artifact Secure Boot yang sudah disiapkan operator. | Memeriksa keberadaan file `bootloader-signed.bin`, `partitions-signed.bin`, `firmware-signed.bin`; memanggil esptool `write-flash` tanpa reset akhir. Command dan event diarsipkan. Offset tetap sesuai script, sehingga harus direview terhadap build aktual. |
| [`capture_security_info.py`](../scripts/capture_security_info.py) | Observasi ROM/Secure Download Mode. | Membaca port dari manifest dan memanggil `esptool --no-stub get-security-info`. Output ada di `device/secure_download_security_info.txt`. |
| [`reparse_efuse.py`](../scripts/reparse_efuse.py) | Ketika output JSON eFuse lama memerlukan parsing ulang. | Membaca stdout command snapshot yang sudah ada, menghasilkan `device/efuse_<phase>_reparsed.json` dan memperbarui observed state. Tidak perlu akses board kembali. |
| [`recover_baseline_no_stub.py`](../scripts/recover_baseline_no_stub.py) | Recovery khusus setelah insiden Secure Download di B. | Mencoba menulis kembali tiga file baseline menggunakan esptool `--no-stub`, dengan offset tetap. Merekam command dan event. Perubahan eFuse permanen tetap berlaku. |
| [`assess_c_recovery.py`](../scripts/assess_c_recovery.py) | Preservasi kondisi board03 pasca-insiden first boot C. | Membuat run incident-preservation, memanggil `capture_versions.py`, memeriksa MAC dan flash port historis COM9, membaca eFuse, lalu mencoba menyimpan dump sebelum recovery beserta hash dan metadata. Identitas/perangkat sudah ditentukan dalam kode. |
| [`flash_c_recovery_no_reset.py`](../scripts/flash_c_recovery_no_reset.py) | Recovery board03 dari build yang telah lolos review. | Memeriksa identitas perangkat, role build, gate security/partisi, hash artefak, eFuse before dan live state. Dengan flag eksplisit `--confirm-destructive`, dapat erase seluruh flash dan menulis tiga BIN tanpa reset. Mencetak intended changes dan menyimpan `device/recovery_flash_plan.json`. First boot dilakukan terpisah oleh operator. |
| [`capture_recovery_serial.py`](../scripts/capture_recovery_serial.py) | Capture serial sederhana setelah recovery. | Membaca serial 115200 baud dan mencari banner serta heartbeat, menghasilkan `runtime/recovery_serial.log` dan `recovery_runtime_status.json`. Capture umum yang memiliki ID percobaan dan timing lebih lengkap tersedia di `capture_serial.py`. |

```mermaid
flowchart TD
    A["Identitas board + snapshot before"] --> B["build_evidence.py<br/>Arsip artefak"]
    B --> C["provisioning_plan.py<br/>Review perubahan security"]
    C --> D{"Skenario"}
    D -->|B| E["prepare_secure_boot.py<br/>Digest dan review image bertanda tangan"]
    D -->|C| F["verify_build_security_config.py<br/>Review flag FE dan partisi"]
    D -->|D| X["Review konfigurasi gabungan<br/>Workflow operator tersendiri"]
    E --> G["flash_secure_no_reset.py<br/>Jika sesuai rencana B"]
    F --> H["Penulisan flash C<br/>Sesudah review operator"]
    G --> I["Provisioning / first boot<br/>Tindakan operator"]
    H --> I
    I --> J["capture_serial.py + capture_efuse.py after<br/>capture_security_info.py bila diperlukan"]
    J --> K{"State dan boot sesuai?"}
    K -->|Ya| L["Akuisisi dan analisis" ]
    K -->|Gagal atau terputus| M["Preservasi insiden dan evaluasi recovery"]
    M -.-> N["Recovery C:<br/>assess_c_recovery.py<br/>flash_c_recovery_no_reset.py"]
    M -.-> O["Recovery B:<br/>recover_baseline_no_stub.py"]
    classDef review fill:#e6f0ff,stroke:#4173b6,color:#102b4f
    classDef risk fill:#ffe8e4,stroke:#b34e40,color:#66261c
    classDef result fill:#e4f6ec,stroke:#38855d,color:#16442d
    class A,B,C,E,F review
    class G,H,I,M,N,O risk
    class J,L result
```

Urutan snapshot dan observasi boot dapat berbeda sesuai mode perangkat. Bukti kegagalan tetap masuk ke agregasi. Jalur recovery pada diagram hanya berlaku jika kondisi insiden sesuai dengan pemeriksaan dan rencana masing-masing script. `assess_c_recovery.py` mengandung port, MAC, dan parent run historis, sedangkan `flash_c_recovery_no_reset.py` mengikat build dan board03 tertentu. `flash_baseline.py` hanya menerima A.

Untuk melihat alasan penambahan script tersebut, baca [SKENARIO_2.md](../SKENARIO_2.md), [C_BOOTLOADER_FIX.md](C_BOOTLOADER_FIX.md), [C22 incident](C22_FIRST_BOOT_EFUSE_INCIDENT_20261026.md) dan [hasil valid C](C27_VALID_FLASH_ENCRYPTION_RESULT_20261026.md).

## 5. Analisis forensik lanjutan

Setelah raw flash tersimpan, analisis berikut dapat dilakukan dengan file lokal. Masing-masing script menguji aspek berbeda dari bukti. Jika struktur partisi/image tidak dapat diparse, cabang yang membutuhkannya akan gagal dan harus dicatat sesuai observasi.

```mermaid
flowchart TD
    D["acquisition/flash_dump.bin<br/>+ acquisition.json + SHA-256"] --> A["analyze_dump.py<br/>Marker, entropi, partisi, kandidat image"]
    D --> B["extract_firmware_secrets.py<br/>Carve app memakai panjang build"]
    R["Arsip build firmware.bin"] --> B
    D --> C["verify_dump_independent.py<br/>Carve dan validasi app dari header"]
    D --> N["extract_wifi_credentials.py<br/>Carve NVS dan parse record aktif"]
    A --> E["analysis.json"]
    B --> F["firmware_from_dump.bin<br/>+ firmware_secret_extraction.json"]
    C --> G["firmware tag: BIN + JSON"]
    N --> H["wifi tag: NVS BIN + JSON"]
    G --> I["extract_credential_set.py<br/>Korelasi app dan NVS"]
    H --> I
    J["Kandidat nilai MQTT dari operator"] --> I
    I --> K["Laporan korelasi credential<br/>JSON + Markdown"]
    E --> L["compare_results.py"]
    classDef data fill:#e4f6ec,stroke:#38855d,color:#16442d
    classDef optional fill:#f1edfc,stroke:#8765bb,color:#38245d
    class D,R,E,F,G,H,K data
    class B,C,N,I optional
```

| Script | Input dan logika | Output penting |
| --- | --- | --- |
| [`extract_firmware_secrets.py`](../scripts/extract_firmware_secrets.py) | Dump lengkap yang hash-nya sesuai metadata, tabel partisi dengan `factory`, dan firmware dari arsip build. Memotong app sesuai panjang build, membandingkan byte/hash, mencari marker dan menyajikan ASCII/hex/Base64 dengan offset. | `analysis/firmware_from_dump.bin`, hash, `firmware_image_info.txt`, `firmware_secret_extraction.json` dan `.md`. |
| [`verify_dump_independent.py`](../scripts/verify_dump_independent.py) | Dump lengkap dengan hash dan ukuran yang valid. Memilih app partition yang valid (`factory`/OTA), menghitung batas image dari header, segment, padding, checksum dan appended hash jika ada. Memvalidasi dengan esptool `image-info`/`image_info`. | `analysis/<tag>.bin`, `<tag>.sha256`, `<tag>_image_info.txt`, `<tag>.json`. |
| [`extract_wifi_credentials.py`](../scripts/extract_wifi_credentials.py) | Dump lengkap yang hash-nya sesuai. Mengambil NVS berdasarkan tabel partisi raw dump, menjalankan `nvs_tool.py` resmi ESP-IDF dengan output minimal/full, memilih record aktif `sta.ssid` dan `sta.pswd`, mendekode payload dan menghitung alamat. | `analysis/<tag>_nvs.bin`, hash, dua laporan parser JSON, `<tag>.json` dan `.md`. |
| [`extract_credential_set.py`](../scripts/extract_credential_set.py) | JSON/BIN dari independent verifier, JSON Wi-Fi, dan kandidat MQTT username/password dari operator. Memeriksa hash image dan kesamaan hash dump, menghubungkan Wi-Fi dari NVS dengan literal dalam app, serta menghitung exact match MQTT dan alamat flash/virtual. | `analysis/<tag>.json`, `<tag>.md` dengan bukti byte dan confidence peran semantik. |

Pencarian marker inti berdasarkan lima nilai sintetis dari seed. Analisis `extract_credential_set.py` merupakan analisis tambahan yang memerlukan kandidat MQTT sebagai input. Hex dan Base64 pada laporan bisa merupakan representasi turunan byte, sehingga bukti literal harus dilihat pada exact match dan offset. Pemeriksaan checksum/appended hash dalam verifier adalah pemeriksaan struktur image, sedangkan autentisitas boot Secure Boot V2 memerlukan bukti tersendiri.

## 6. Script pengolahan laporan dan pengujian

| File | Input | Fungsi dan hasil |
| --- | --- | --- |
| [`compile_timing_metrics.py`](../scripts/compile_timing_metrics.py) | `manifest.json`, `events.jsonl`, `host/commands/*/command.json` dan `acquisition/acquisition.json` dari satu atau beberapa run. | Menghitung durasi fase, command, window waktu, throughput, overhead akuisisi dan percobaan analisis. Parameter `--run alias=path` dapat diulang, `--output-prefix` menentukan file `.json` dan `.csv` baru. Window antar-event dapat mengandung jeda operator. |
| [`document_scenario3_screenshots.py`](../scripts/document_scenario3_screenshots.py) | Screenshot operator dari path lokal yang tertanam di kode, daftar caption, dan run insiden C historis. | Menyalin/menamai gambar, memeriksa hash, membuat dossier `docs/screenshots/SKENARIO_3/review_20261026/` dengan README, timeline, screenshot manifest, inventaris evidence, dan timing command. Output bersifat retrospektif, event juga ditulis pada run sumber. |
| [`tests/test_host.py`](../tests/test_host.py) | Data sintetik dan direktori temporary. Mengimpor library dan fungsi dari beberapa script utama. | Unit test marker/entropy/hash, parse tabel partisi dan ESP image, decoding NVS, korelasi literal, timing, partial dump, agregasi unknown, overwrite, kegagalan capture serial, eFuse, serta gate destruktif. Jalankan dari root dengan `python -m unittest discover -s tests -v`. |

`compare_results.py` menggunakan manifest dan `analysis.json` sebagai sumber ringkasan utama. File laporan ekstraksi credential, dossier screenshot, dan timing adalah keluaran tambahan yang dapat dibaca untuk memperkaya pembahasan penelitian.

## 7. Cara menelusuri kode saat belajar

Mulai dari empat fungsi penting dalam jalur utama. Buka file berikut secara berurutan dan perhatikan input, pemanggilan library, output, serta nilai status yang dikembalikan.

1. [`research_logger.py`](../scripts/lib/research_logger.py) — pahami `ResearchRun.create()` dan `command()` untuk mengetahui bagaimana setiap run dan command dicatat.
2. [`acquire_flash.py`](../scripts/acquire_flash.py) — baca `main()` dan `classify_acquisition()`. Di sini terjadi perpindahan data dari board menjadi file biner pada komputer.
3. [`analyze_dump.py`](../scripts/analyze_dump.py) — baca `analyze()` dan buka [`analysis.py`](../scripts/lib/analysis.py) untuk melihat cara Python mencari marker secara exact, menghitung entropi, dan mencari tabel partisi. `identify_app_images()` memberikan kandidat image dari header. Untuk validasi lebih mendalam, baca `parse_esp_image()` dalam independent verifier.
4. [`compare_results.py`](../scripts/compare_results.py) — baca `summarize_run()` untuk melihat bagaimana manifest dan JSON analisis diterjemahkan menjadi satu baris dataset.

Hubungan datanya dapat diringkas sebagai berikut.

```text
ESP32-S3 -> esptool -> flash_dump.bin -> analysis.json -> experiment_summary.csv
              |             |                 |                 |
         command/log      SHA-256       count + offset       hasil per run
```

Untuk memahami bukti yang telah diperoleh, buka file dalam folder evidence sesuai kolom output pada tabel. Struktur dan makna metrik mengikuti [seed.md](../seed.md), sedangkan prosedur dan contoh hasil historis terdapat di [README.md](../README.md) dan laporan skenario [A](../SKENARIO_1.md), [B](../SKENARIO_2.md), serta [C](../SKENARIO_3.md).


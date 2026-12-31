# TurboINO - Official Public Releases

**TurboINO** adalah IDE Arduino alternatif berbasis **native Rust** untuk **Windows x64** yang jauh lebih cepat saat kompilasi **ESP32, ESP8266, dan Arduino AVR** dibanding Arduino IDE berbasis Electron.

> **[Download Versi Terbaru (Windows x64)](https://github.com/arisfebriyanto193/TurboINO-Releases/releases/latest)**

---

## Paket All-in-One Offline
Cukup download file ZIP rilis terbaru, ekstrak, dan jalankan **`TurboINO.exe`** (atau `ferrum-ide.exe` pada v0.2.0) - **tidak perlu install Arduino IDE, Python, atau dependensi tambahan**:
- **Arduino AVR Boards v1.8.8 (Offline)** sudah tertanam langsung di dalam `.exe` (UNO, Nano, Mega 2560, Leonardo, Pro Mini, dll.).
- **81 Built-in Examples resmi (`01.Basics` sampai `11.ArduinoISP`)** langsung tersedia offline.
- **URL ESP32 & ESP8266 sudah terisi otomatis** di Preferences - tinggal 1-klik **Install** di sidebar **Boards Manager** (dilengkapi *Auto-Retry* + *HTTP Range Resume* + fallback `curl.exe`).
- **4 Driver USB-Serial Offline** (CH340, CP210x, FTDI, Arduino USB) di menu **Driver**.
- **13 Diagram HD Board Pinout Offline** di menu **Board Pin** (ESP32, S3, C3, CAM, NodeMCU, D1 Mini, Uno, Nano, Mega, RP2040, STM32, dll.).

---

## Hasil Benchmark Nyata (Windows)

| Skenario Uji | `arduino-cli` Resmi (Cold) | TurboINO (Edit 1 Baris) | TurboINO (`Verify -> Upload`) |
| :--- | ---: | ---: | ---: |
| **ESP32-S3** (4.233 baris, 16 library) | ~90-120 dtk+ | **`14,12 dtk`** (`Compile 4,58s [PCH]`) | **`0,53 dtk`** |
| **ESP32 Dev Module** (`WiFi.h`, 77 TUs) | `120,33 dtk` | `7,66 dtk` | **`0,55 dtk`** |
| **ESP8266 NodeMCU 1.0** (`ESP8266WiFi.h`) | `31,16 dtk` | `3,50 dtk` | **`0,28 dtk`** |
| **Arduino UNO** (`01.Basics/Blink`) | *(cold: `2,67 dtk`)* | `2,16 dtk` | **`0,11 dtk`** |

*Output firmware `.bin` ESP32 & ESP32-S3 terverifikasi **100% identik bit-for-bit (SHA256 sama persis)** terhadap `esptool.exe` resmi.*

---

## Fitur Utama
- **Engine Build Native Rust**: Native `elf2image` (ESP32/S2/S3/C2/C3/C6/H2/P4), VFS SDK Header Pruner, Global `BLAKE3` Cache, Automatic Precompiled Header (`.gch`), Incremental Link Short-Circuit, Background Warm-up, dan toggle opsional **Fast Dev Mode (`-g0`)**.
- **4 Pilihan Tema**: **Arduino Dark (IDE 2.x)**, **Arduino Light (IDE 2.x)**, **Cobalt Dark**, dan **Cobalt Light** dengan tampilan responsif dari window kecil (`640x460`) hingga layar lebar.
- **Library Manager Lengkap**: Installed, Official Online Index, pencarian & installer **`arduinolibraries.info`** (10.400+ library), dan **Add `.ZIP` Library**.
- **Alat Bantu Developer**: Serial Monitor (`HH:MM:SS.mmm`) & Serial Plotter, **ESP Crash Backtrace Decoder**, **ELF Memory Breakdown**, **Per-Sketch Config Lock (`turboino.json`)**, `Ctrl+F`/`Ctrl+H`, `Ctrl+Shift+F`, `Ctrl+G`, **Code Outline**, **Notifikasi Update Otomatis**, dan **Menu `Feedback`** langsung dari dalam aplikasi.

---

## Cara Menggunakan
1. Buka halaman **[Releases](https://github.com/arisfebriyanto193/TurboINO-Releases/releases)** dan unduh arsip **`TurboINO-v*-windows-x64.zip`** terbaru.
2. Ekstrak folder ZIP ke lokasi pilihan Anda.
3. Jalankan **`TurboINO.exe`**.
   - *Catatan Windows SmartScreen:* Jika muncul peringatan *"Windows protected your PC"*, klik **`More info` -> `Run anyway`**.
4. Pada pembukaan pertama (~7 detik), Arduino AVR Boards & 81 Built-in Examples otomatis diekstrak dan langsung siap dipakai compile/upload.
5. Untuk memakai **ESP32** atau **ESP8266**, buka sidebar **Boards** -> cari `esp32` / `esp8266` -> klik **Install**.

---

## Lapor Bug & Masukan
Temukan bug atau punya ide fitur? Gunakan menu **`Feedback -> Laporkan Bug / Masukan & Saran`** langsung di dalam aplikasi **TurboINO**!

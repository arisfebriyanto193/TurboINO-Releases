# TurboINO - Official Public Releases

**TurboINO** adalah IDE Arduino alternatif berbasis **native Rust** untuk **Windows x64** dan **Linux x64** (ringan, tanpa Electron/WebView) yang dirancang agar kompilasi **ESP32, ESP8266, dan Arduino AVR** berjalan jauh lebih cepat.

> **[Download Versi Terbaru `v0.4.2` (Windows & Linux x64)](https://github.com/arisfebriyanto193/TurboINO-Releases/releases/latest)**

---

## Paket Rilis All-in-One Offline (`v0.4.2`)

Tersedia untuk **Windows 10/11 x64** dan **Linux x64** (tidak perlu install Arduino IDE, Python, atau dependensi tambahan):

| Platform | File Rilis | Keterangan |
| :--- | :--- | :--- |
| **Windows 10/11 x64** | `TurboINO-v0.4.2-windows-x64.zip` | Portable `.zip` berisi `TurboINO.exe` + `turboino-cli.exe` (tertanam Arduino AVR v1.8.8, 81 Built-in Examples, 4 Driver USB-Serial offline, dan 13 Board Pinout HD) |
| **Linux x64 (Ubuntu / Debian / Mint)** | `TurboINO-v0.4.2-linux-x64.deb` | Installer `.deb` lengkap (`/usr/bin/TurboINO`, `/usr/bin/turboino-cli`, shortcut Applications Menu, ikon resmi, dan offline Arduino AVR v1.8.8 Linux x64) |
| **Linux x64 (Portable / Distro Lain)** | `TurboINO-v0.4.2-linux-x64.tar.gz` | Arsip portable (ekstrak lalu jalankan `./TurboINO`, dilengkapi skrip `./install-desktop.sh`) |

- **Migrasi Tanpa Install Ulang dari Arduino IDE:** Jika komputer Anda sudah pernah menginstall Arduino IDE, seluruh board (`Arduino15` / `~/.arduino15`) dan library lama (`Documents\Arduino\libraries` / `~/Arduino/libraries`) langsung terdeteksi otomatis.
- **URL ESP32 & ESP8266 Sudah Terisi Otomatis:** Untuk PC baru, tinggal 1-klik **Install** di sidebar **Boards Manager** (dilengkapi *Auto-Retry*, *HTTP Range Resume*, dan fallback native `curl`).

---

## Hasil Benchmark Nyata

### Windows x64
| Skenario Uji | `arduino-cli` Resmi (Cold) | TurboINO (Edit 1 Baris + PCH) | TurboINO (`Verify -> Upload`) |
| :--- | ---: | ---: | ---: |
| **ESP32** (`5.738` baris, `12` lib termasuk `NimBLE-Arduino` + `ST7789` + `TJpg`) | ~2-4 menit | **`12,96 dtk`** (`Compile 3,78s [PCH]`) | **`1,81 dtk`** |
| **ESP32-S3** (`4.233` baris, `16` lib) | ~90-120 dtk+ | **`14,12 dtk`** (`Compile 4,58s [PCH]`) | **`0,53 dtk`** |
| **ESP32 Dev Module** (`WiFi.h`, `77` file) | `120,33 dtk` | `7,66 dtk` | **`0,55 dtk`** |
| **ESP8266 NodeMCU 1.0** (`ESP8266WiFi.h`) | `31,16 dtk` | `3,50 dtk` | **`0,28 dtk`** |
| **Arduino UNO** (`01.Basics/Blink`) | *(cold: `2,67 dtk`)* | `2,16 dtk` | **`0,11 dtk`** |

### Linux x64 (Ubuntu 22.04)
| Skenario Uji | Cold Compile (dari nol) | TurboINO (`Verify -> Upload`) |
| :--- | ---: | ---: |
| **Arduino UNO** (`01.Basics/Blink`) | **`0,97 dtk`** | — |
| **ESP32 Dev Module** (`WiFi.h`, Native Rust `elf2image`) | **`40,38 dtk`** | **`0,03 dtk`** (`34 ms`) |
| **ESP8266 NodeMCU 1.0** (`ESP8266WiFi.h`) | **`39,41 dtk`** | **`0,13 dtk`** (`132 ms`) |

*Output firmware `.bin` ESP32 & ESP32-S3 terverifikasi **100% identik bit-for-bit (SHA-256 sama persis)** terhadap `esptool.exe` resmi, serta 100% identik terhadap `arduino-cli` pada ESP8266.*

---

## Fitur Utama

### Mesin Build Native Rust Berkecepatan Tinggi
- **Native Rust `elf2image` & Partition Generator** (ESP32, S2, S3, C2, C3, C6, H2, P4) langsung di memori tanpa spawn PyInstaller `esptool.exe`.
- **Automatic Precompiled Header (`.gch`)**, **Global `BLAKE3` Object/Core/Bootloader Cache**, **Persistent LDF & VFS SDK Header Pruner**, **Incremental Link Short-Circuit**, **Background Warm-up**, validasi batas **Flash/RAM > 100%**, dan toggle opsional **Fast Dev Mode (`-g0`)**.
- **LDF Anti-Bentrok Library (v0.4.2):** Mendukung `#if(...)`/`#elif(...)`, `#define` lokal, dan evaluasi perbandingan (`==`, `!=`, `<`, `>`), memprioritaskan header SDK platform (`lwip/`, `freertos/`, `esp_*`), serta menyaring header standar C/POSIX dan library lintas arsitektur.
- **Deteksi Port Serial Bersih di Linux:** Otomatis menyaring port virtual kosong kernel `serial8250` (`/dev/ttyS0`-`/dev/ttyS31` `PORT_UNKNOWN`) sehingga hanya menampilkan perangkat USB-Serial/Bluetooth/UART nyata.

### Editor Modern & Nyaman Dipakai Sehari-hari
- **VS Code-Style Interactive Code Minimap:** Peta mini kode berwarna sesuai syntax di sisi kanan editor (klik/drag/scroll cepat, penanda hasil `Ctrl+F` dan error, aktif default dengan tombol toggle **`Minimap`**).
- **Live External File Auto-Reload:** File `.ino`/`.h`/`.cpp` yang sedang terbuka otomatis terbarui saat diedit dari luar (VS Code, Antigravity, dll.) tanpa perlu buka ulang, lengkap dengan sinkronisasi otomatis sebelum Verify/Upload dan proteksi konflik untuk edit yang belum disimpan.
- **4 Pilihan Tema & UI Responsif:** **Arduino Dark (IDE 2.x)**, **Arduino Light (IDE 2.x)**, **Cobalt Dark**, dan **Cobalt Light** dengan tampilan adaptif dari window kecil (`640x460`) hingga layar lebar + **Logo & Ikon Resmi TurboINO**.
- **Navigasi & Produktivitas Lengkap:** Multi-window sketch workflow, `File -> Save As...` (`Ctrl+Shift+S`), 4 bagian `File -> Examples` persis Arduino IDE, Auto Format (`Ctrl+T`), Find & Replace (`Ctrl+F`/`Ctrl+H`), Global Search (`Ctrl+Shift+F`), Go to Line (`Ctrl+G`), dan **Code Outline**.

### Ekstra Bawaan di Luar Arduino IDE Standar
- **Offline `Board Pin` Viewer:** 13 diagram pinout HD tertanam langsung (ESP32, S3, C3, CAM, NodeMCU, D1 Mini, Uno, Nano, Mega, Pro Mini, RP2040, STM32, Teensy) dengan zoom, pan, dan *Save Image*.
- **Menu `Driver` Pintar Lintas OS:**
  - *Windows:* 4 driver USB-Serial resmi offline tertanam (**CH340/CH341**, **CP210x/CP21xx**, **FTDI**, **Arduino USB CDC**).
  - *Linux:* Cek status driver kernel bawaan dan izin akses port serial (`dialout`/`uucp`).
- **Library Manager Lengkap:** Installed, Official Online Index, pencarian & installer **`arduinolibraries.info`** (10.400+ library), dan **Add `.ZIP` Library**.
- **Alat Bantu Developer:** Serial Monitor (`HH:MM:SS.mmm`) & Serial Plotter multi-channel, **ESP32/ESP8266 Crash Backtrace Decoder**, **ELF Memory Breakdown (`Inspect Memory`)**, **Per-Sketch Board Config Lock (`turboino.json`)**, **Notifikasi Update Otomatis (`Help -> Check for Updates...`)**, dan **Menu `Feedback`**.
- **Binary Hardening Level 1:** Full Fat LTO, penghapusan penuh simbol/debug/path lokal, dan compile-time string obfuscation (tetap aman dari false-positive antivirus).

---

## Cara Menggunakan

### Windows 10/11 x64
1. Buka halaman **[Releases](https://github.com/arisfebriyanto193/TurboINO-Releases/releases)** dan unduh **`TurboINO-v0.4.2-windows-x64.zip`**.
2. Ekstrak folder ZIP ke lokasi pilihan Anda lalu jalankan **`TurboINO.exe`**.
   - *Catatan Windows SmartScreen:* Jika muncul peringatan *"Windows protected your PC"*, klik **`More info` -> `Run anyway`**.
3. Pada pembukaan pertama (~7 detik di PC baru), Arduino AVR Boards & 81 Built-in Examples otomatis diekstrak offline.
4. Untuk **ESP32** atau **ESP8266** (jika belum ada di PC), buka sidebar **Boards** -> cari `esp32` / `esp8266` -> klik **Install**.

### Linux x64 (Ubuntu / Debian / Mint)
```bash
sudo apt install ./TurboINO-v0.4.2-linux-x64.deb
```
*(Agar bisa upload ke `/dev/ttyUSB*` atau `/dev/ttyACM*`, pastikan user masuk grup `dialout`: `sudo usermod -aG dialout $USER`, lalu logout & login kembali.)*

### Linux x64 (Portable `.tar.gz`)
```bash
tar -xzf TurboINO-v0.4.2-linux-x64.tar.gz
cd TurboINO-v0.4.2-linux-x64
./install-desktop.sh   # opsional: pasang shortcut & ikon di menu aplikasi
./TurboINO
```

---

## Lapor Bug & Masukan
Temukan bug atau punya ide fitur? Gunakan menu **`Feedback -> Laporkan Bug / Masukan & Saran`** langsung di dalam aplikasi **TurboINO**!

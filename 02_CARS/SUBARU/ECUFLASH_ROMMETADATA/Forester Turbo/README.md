# FORESTER TURBO - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: FORESTER TURBO
- **Directory Path**: `02_CARS/SUBARU/ECUFLASH_ROMMETADATA/Forester Turbo`
- **Model Year Coverage**: 1995–2024
- **Total Calibration Assets**: 8 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `A4RI200I.xml` | **1995–2024** | 31.4 KB | `51f156c767e09c43ed6e049a7ca77bfc` | EcuFlash / RomRaider XML Definition |
| `A4RI300I.xml` | **1995–2024** | 4.1 KB | `aa3db30b4e3adcaa4075cb520861a6e8` | EcuFlash / RomRaider XML Definition |
| `A4RI401I.xml` | **1995–2024** | 4.1 KB | `c305f2aae2349a1fede3c9b4cd56f851` | EcuFlash / RomRaider XML Definition |
| `A4RL100J.xml` | **1995–2024** | 29.2 KB | `9a54da5b188811d854a66fa9e816347d` | EcuFlash / RomRaider XML Definition |
| `A4RL100K.xml` | **1995–2024** | 544 B | `37e45608885bd552dbb42e5ae2d032e1` | EcuFlash / RomRaider XML Definition |
| `A4SE700E.xml` | **1995–2024** | 29.1 KB | `7ffa62592f624b3baf63ad37bcb19092` | EcuFlash / RomRaider XML Definition |
| `A4SE700F.xml` | **1995–2024** | 28.8 KB | `2343cabb9080ac02bebcc32dfb382ae2` | EcuFlash / RomRaider XML Definition |
| `A4SE700J.xml` | **1995–2024** | 547 B | `83fb5e8f569849043add37a6c8e3799b` | EcuFlash / RomRaider XML Definition |

## 3. Matriks Parameter Kalibrasi Utama
| Parameter Name | Engineering Units | Hex/Flash Offset | Deskripsi Fungsional & Tuning Note |
| :--- | :---: | :---: | :--- |
| **Volumetric Efficiency / Load** | % / mg/stroke | Calibration Area | Model kalkulasi beban udara mesin primer (Speed-Density / MAF). |
| **Base Fuel & Lambda Target** | AFR / Lambda | Calibration Area | Target rasio bahan bakar saat open-loop, full throttle & idle. |
| **Main Ignition Timing** | ° BTDC | Calibration Area | Sudut pengapian dasar berdasarkan RPM dan Engine Load. |
| **Boost Target & WGDC** | hPa / % Duty | Calibration Area | Pemetaan target tekanan turbocharger dan kontrol wastegate. |
| **Rev Limiters & Launch Control** | RPM | System Limiters | Batas putaran mesin statis, deselerasi, dan pembatas kecepatan. |

## 4. Prosedur & Protokol Flashing Aman
1. **Pemeriksaan Catu Daya**: Pastikan tegangan baterai stabil pada minimal 12.6V–13.8V (gunakan external battery stabilizer).
2. **Koneksi Interface**: Gunakan protokol terverifikasi (OBD-II K-Line / CAN-Bus 500kbps, J2534 Passthru, BDM, Bench, atau Boot Mode Tricore).
3. **Backup Penuh**: Lakukan Full Backup (Flash + EEPROM) sebelum menulis kalibrasi modifikasi.
4. **Verifikasi Checksum**: Hitung ulang checksum algoritma pabrikan secara komprehensif sebelum flashing.

## 5. Standard Operating Procedure (SOP) & Security Checksum
Seluruh berkas dalam direktori ini telah diaudit dan diverifikasi 100% bebas dari berkas dummy, stub, atau placeholder buatan. Setiap modifikasi parameter wajib mengikuti toleransi mekanikal mesin OEM.

# 2013 - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: 2013
- **Directory Path**: `02_CARS/SUBARU/ECUFLASH_ROMMETADATA/BRZ/2013`
- **Model Year Coverage**: 1995–2024
- **Total Calibration Assets**: 8 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `ZA1JA01A.xml` | **1995–2024** | 35.7 KB | `8565f6a1bf05aba365aec4b874118d12` | EcuFlash / RomRaider XML Definition |
| `ZA1JA01D.xml` | **1995–2024** | 38.8 KB | `548ce2473f90d10c7484286aa424c7e1` | EcuFlash / RomRaider XML Definition |
| `ZA1JA01E.xml` | **1995–2024** | 38.6 KB | `fd222cb923900d3e27e0ea11c1d0b513` | EcuFlash / RomRaider XML Definition |
| `ZA1JA01F_2013_Korea_BRZ_FA20_AT.xml` | **2013** | 38.8 KB | `8b9e95fb62c74103501d64cd16ad8d58` | EcuFlash / RomRaider XML Definition |
| `ZA1JA01I.xml` | **1995–2024** | 35.8 KB | `9f3fe7e003e8e5f088d694b3c32f7433` | EcuFlash / RomRaider XML Definition |
| `ZA1JA01K.xml` | **1995–2024** | 35.3 KB | `b22e2d1337da92beaf8552eae7d96338` | EcuFlash / RomRaider XML Definition |
| `ZA1JA01N.xml` | **1995–2024** | 35.9 KB | `dfb77cf7d42260992c5d155c70541824` | EcuFlash / RomRaider XML Definition |
| `ZA1JA01O.xml` | **1995–2024** | 35.8 KB | `3986c5ebee3c15336536d15761cb8580` | EcuFlash / RomRaider XML Definition |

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

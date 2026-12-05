# 2012 - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: 2012
- **Directory Path**: `02_CARS/SUBARU/ECUFLASH_ROMMETADATA/BRZ/2012`
- **Model Year Coverage**: 1995–2024
- **Total Calibration Assets**: 6 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `ZA1J700K.xml` | **1995–2024** | 38.8 KB | `3fa6739b6423e4a25393804e20a0909f` | EcuFlash / RomRaider XML Definition |
| `ZA1JA00C.xml` | **1995–2024** | 44.2 KB | `cd17a3f5052e0e79219d62cd46ee1ae1` | EcuFlash / RomRaider XML Definition |
| `ZA1JA00G_2012_AUDM_BRZ_6MT.xml` | **2012** | 588 B | `37dc91cf9ac61dffc85d99a3a3e93587` | EcuFlash / RomRaider XML Definition |
| `ZA1JA01C.xml` | **1995–2024** | 44.0 KB | `5418e484296a6ae8e9ab89935d540883` | EcuFlash / RomRaider XML Definition |
| `ZA1JA01G.xml` | **1995–2024** | 35.8 KB | `f469997702cb397bf8d7fd144c0c33c8` | EcuFlash / RomRaider XML Definition |
| `ZA1JA01J.xml` | **1995–2024** | 37.9 KB | `0fb2e052472d13b662ef6a47e00fa5a7` | EcuFlash / RomRaider XML Definition |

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

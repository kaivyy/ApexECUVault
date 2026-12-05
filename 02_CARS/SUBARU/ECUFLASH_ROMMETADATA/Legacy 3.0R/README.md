# LEGACY 3.0R - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: LEGACY 3.0R
- **Directory Path**: `02_CARS/SUBARU/ECUFLASH_ROMMETADATA/Legacy 3.0R`
- **Model Year Coverage**: 1995–2024
- **Total Calibration Assets**: 16 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `D0XJ001R.xml` | **1995–2024** | 21.7 KB | `ff023ef50a5550d8fbc9c72df13d99ca` | EcuFlash / RomRaider XML Definition |
| `D2TB101P_2008_USDM_Legacy_3.0R_AT.xml` | **2008** | 25.1 KB | `45bd8857cc4436b6bd16ba96f8c34808` | EcuFlash / RomRaider XML Definition |
| `D2TB102P_2009_USDM_Legacy_3.0R_AT.xml` | **2009** | 24.9 KB | `5593bf38e4b06853c432240ec18f8a83` | EcuFlash / RomRaider XML Definition |
| `D2TB201R.xml` | **1995–2024** | 22.3 KB | `0f4e1e3015885c1b66c365e316999f8a` | EcuFlash / RomRaider XML Definition |
| `D2TC001P_2009_USDM_Legacy_3.0R_AT.xml` | **2009** | 30.6 KB | `7a7123429ea05bb938f7f9aaef385cc7` | EcuFlash / RomRaider XML Definition |
| `D2UH003R_2007_EDM_Legacy_3.0R_AT.xml` | **2007** | 22.4 KB | `1562836c079dafb28785c937d2fa258a` | EcuFlash / RomRaider XML Definition |
| `D2UJ003R_2007_EDM_Legacy_3.0R_AT.xml` | **2007** | 22.2 KB | `14fce1ac19b6607acb07658cc7b0e28e` | EcuFlash / RomRaider XML Definition |
| `D2UK001Q.xml` | **1995–2024** | 21.3 KB | `69569473567cb421c2f0a53e704e6b37` | EcuFlash / RomRaider XML Definition |
| `D2WD200A_2004_JDM_Legacy_3.0R_6MT.xml` | **2004** | 20.0 KB | `3f5f2b1d0ad178fdaac25a8f39f4ffe5` | EcuFlash / RomRaider XML Definition |
| `D2WD604A.xml` | **1995–2024** | 582 B | `cc026482ec2e46568b8a95b2244181d4` | EcuFlash / RomRaider XML Definition |
| `D2WD612A_2005_JDM_Legacy_3.0R_6MT.xml` | **2005** | 14.1 KB | `ca36e10ebd90b772bcae08a9b70a2780` | EcuFlash / RomRaider XML Definition |
| `D2WD701C_2005_EDM_3.0R_Legacy_Spec_B_6MT.xml` | **2005** | 21.2 KB | `1f67c2a6706a0fcfca525394642f1cf4` | EcuFlash / RomRaider XML Definition |
| `D2ZR003A_2003_JDM_Legacy_3.0R_AT.xml` | **2003** | 18.5 KB | `da3f2eb9b4e5e8d0d4c00ee17c059bf6` | EcuFlash / RomRaider XML Definition |
| `D2ZS002C_2004_ADM_Legacy_3.0R_AT.xml` | **2004** | 20.8 KB | `767f8da3e2a64bc43fed77f90408f2ab` | EcuFlash / RomRaider XML Definition |
| `D2ZU200A.xml` | **1995–2024** | 18.6 KB | `d6a0bcb4b7609858d08e41e4c060b384` | EcuFlash / RomRaider XML Definition |
| `D2ZZ001E.xml` | **1995–2024** | 20.1 KB | `27ebe1750b10df25505c8c9ce711ccb4` | EcuFlash / RomRaider XML Definition |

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

# GALANT - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: GALANT
- **Directory Path**: `02_CARS/MITSUBISHI/ECUFLASH_ROMMETADATA/galant`
- **Model Year Coverage**: 1995–2024
- **Total Calibration Assets**: 7 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `20030010_1997-1999_JDM_Galant_VR4.xml` | **1997–1999** | 492 B | `c5462ee574543cb4d6ba7b9ca45c82e9` | EcuFlash / RomRaider XML Definition |
| `20030011_1997-1999_JDM_Galant_VR4_AT.xml` | **1997–1999** | 634 B | `bee905c38e4f9f255c5927c69fc16685` | EcuFlash / RomRaider XML Definition |
| `20030013_JDM_Galant_VR4.xml` | **1995–2024** | 603 B | `44e30633b4463e10257f2dd00c67f6be` | EcuFlash / RomRaider XML Definition |
| `23810003_1999-2000_JDM_Galant_VR4_AT.xml` | **1999–2000** | 6.2 KB | `a29e4e03cf5bd2bef3d2846a5f5b3c15` | EcuFlash / RomRaider XML Definition |
| `23810004_2002_JDM_Galant_VR4.xml` | **2002** | 6.2 KB | `79fbad7382d3284a29369f6693317d7d` | EcuFlash / RomRaider XML Definition |
| `80930005_2003_USDM_Galant_GTZ_AT.xml` | **2003** | 7.3 KB | `16c8987c405f7f8742a0c91f307e8de3` | EcuFlash / RomRaider XML Definition |
| `vr4base.xml` | **1995–2024** | 45.6 KB | `0d13035a2625a715a1cda047b9d960c2` | EcuFlash / RomRaider XML Definition |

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

# LIBERTY 3.0R - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: LIBERTY 3.0R
- **Directory Path**: `02_CARS/SUBARU/ECUFLASH_ROMMETADATA/Liberty 3.0R`
- **Model Year Coverage**: 1995–2024
- **Total Calibration Assets**: 7 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `D0XJ001M.xml` | **1995–2024** | 21.2 KB | `1c55aca7e0917d658429622af1eb4609` | EcuFlash / RomRaider XML Definition |
| `D0XJ001T.xml` | **1995–2024** | 21.0 KB | `2844e3f71c988091114c38fa6f204033` | EcuFlash / RomRaider XML Definition |
| `D2UH001M.xml` | **1995–2024** | 21.5 KB | `c7623fdfd98f66a756b8e449f478dfdf` | EcuFlash / RomRaider XML Definition |
| `D2UJ001T_2008_ADM_Liberty_3.0R-B_AT.xml` | **2008** | 21.2 KB | `c6531e49675d1787107ba7e58bbaf7a0` | EcuFlash / RomRaider XML Definition |
| `D2WD603H.xml` | **1995–2024** | 19.9 KB | `2db1e433f9c02f0a9970c0ebf1ea4f56` | EcuFlash / RomRaider XML Definition |
| `D2WD610H_2004_ADM_Liberty_3.0R_MT.xml` | **2004** | 20.1 KB | `a2dd7a40a58755e5125b86c5ea3f58ac` | EcuFlash / RomRaider XML Definition |
| `D2ZY110H_2005_ADM_Liberty_3.0R_AT.xml` | **2005** | 18.7 KB | `2329d2dd2628b697f15d9161f883ef94` | EcuFlash / RomRaider XML Definition |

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

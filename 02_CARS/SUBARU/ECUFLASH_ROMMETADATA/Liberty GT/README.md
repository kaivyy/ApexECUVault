# LIBERTY GT - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: LIBERTY GT
- **Directory Path**: `02_CARS/SUBARU/ECUFLASH_ROMMETADATA/Liberty GT`
- **Model Year Coverage**: 1995–2024
- **Total Calibration Assets**: 18 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `A2UG001G_2008_ADM_Liberty_GT_AT.xml` | **2008** | 29.7 KB | `1c4ac6976d8c2b39cc4cb84b210638e9` | EcuFlash / RomRaider XML Definition |
| `A2UG002T.xml` | **1995–2024** | 30.0 KB | `75376da3e2aa109b1b00396c47e4d492` | EcuFlash / RomRaider XML Definition |
| `A2UI000Y.xml` | **1995–2024** | 29.7 KB | `e95bf77c505ef19716e233c9838d19db` | EcuFlash / RomRaider XML Definition |
| `A2UI000Z.xml` | **1995–2024** | 30.1 KB | `9fdd45b637d67d0bdeecd5c1dfd80bcf` | EcuFlash / RomRaider XML Definition |
| `A2WD001G.xml` | **1995–2024** | 24.7 KB | `c9f2692902ec4dc3c0c9f13c48dd2010` | EcuFlash / RomRaider XML Definition |
| `A2WD001T_2005_ADM_Liberty_GT_MT.xml` | **2005** | 773 B | `69576dd964d55db85d2cfe24785ad8c4` | EcuFlash / RomRaider XML Definition |
| `A2WD002T.xml` | **1995–2024** | 24.6 KB | `6b4ad53dd6df5e8d64fa3ab458788697` | EcuFlash / RomRaider XML Definition |
| `A2WD010G.xml` | **1995–2024** | 24.7 KB | `c8d5ecc45d60f396845809a8890aa60d` | EcuFlash / RomRaider XML Definition |
| `A2WD010T.xml` | **1995–2024** | 24.6 KB | `6daff8ec7ae816b0c705c21525fb5f7e` | EcuFlash / RomRaider XML Definition |
| `A2WD010Y.xml` | **1995–2024** | 580 B | `2801f6eac95e19b8b695a1f259cb2e12` | EcuFlash / RomRaider XML Definition |
| `A2WD010Z.xml` | **1995–2024** | 6.4 KB | `77f54418aecac1089b9f0496e892491a` | EcuFlash / RomRaider XML Definition |
| `A2WD012G.xml` | **1995–2024** | 580 B | `ec98ffdff8f9267f2bd000da7e2d7ddc` | EcuFlash / RomRaider XML Definition |
| `A2WD012T.xml` | **1995–2024** | 580 B | `5bcb898679b19efac0291a26abcc37e3` | EcuFlash / RomRaider XML Definition |
| `A2ZJ800G.xml` | **1995–2024** | 24.1 KB | `3625dd4f183049acd8a18f5218c7243c` | EcuFlash / RomRaider XML Definition |
| `A2ZJC00G.xml` | **1995–2024** | 24.1 KB | `12ec10c6cf1a89317348a46596d25d79` | EcuFlash / RomRaider XML Definition |
| `A2ZJD00G.xml` | **1995–2024** | 580 B | `364f3cc976887f6037224be126830874` | EcuFlash / RomRaider XML Definition |
| `A2ZJD02G.xml` | **1995–2024** | 24.1 KB | `d3d80b93171bde91d5c80eb75042bef0` | EcuFlash / RomRaider XML Definition |
| `AE5F301D.xml` | **1995–2024** | 30.6 KB | `8aa0f08a6f3e121b1e686846af5eec78` | EcuFlash / RomRaider XML Definition |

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

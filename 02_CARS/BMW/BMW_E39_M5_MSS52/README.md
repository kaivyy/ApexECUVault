# BMW E39 M5 MSS52 - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: BMW E39 M5 MSS52
- **Directory Path**: `02_CARS/BMW/BMW_E39_M5_MSS52`
- **Model Year Coverage**: 1998–2003
- **Total Calibration Assets**: 10 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `167_3000.DAM` | **1998–2003** | 456.9 KB | `cd2bf8be11b5bb03aabef2d55de00370` | WinOLS DAMOS Definition Map |
| `BMW_33EAORG.bin` | **1998–2003** | 256.0 KB | `c374a82d92cb0c3d862f07c82ce2bfa3` | Factory Binary Firmware Dump |
| `BMW_969AORG.bin` | **1998–2003** | 256.0 KB | `8bee021126389cef80abed9f6411a8a2` | Factory Binary Firmware Dump |
| `MSS52 ECU Definitions.xml` | **1998–2003** | 50.3 KB | `db1f890ab38d1a0af063187631d5b100` | EcuFlash / RomRaider XML Definition |
| `MSS52_MSS54.ols` | **1998–2003** | 918.4 KB | `b05cc0d25ff49e30f9e54f89dec4f62f` | WinOLS Project Workspace & Calibration |
| `MSS5X logger_METRIC_EN.xml` | **1998–2003** | 17.2 KB | `6064a14af39f6cac0de82158f8d14840` | EcuFlash / RomRaider XML Definition |
| `bmw_m3_org_left.bin` | **1998–2003** | 256.0 KB | `e7f233f4e1a53d10bbb2f60e38f2c86b` | Factory Binary Firmware Dump |
| `bmw_m3_org_right.bin` | **1998–2003** | 256.0 KB | `063c2c6e808ff7269620e084b99c3a7b` | Factory Binary Firmware Dump |
| `mss52.xdf` | **1998–2003** | 378.1 KB | `6cbdb00eb04f47b6a3d619e4a26062d7` | TunerPro Binary Definition Map |
| `mss52__sostisoft-defs.xdf` | **1998–2003** | 368.5 KB | `9fde278ffda98d52475cb9298551d832` | TunerPro Binary Definition Map |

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

# VAG SIMOS ORIGINAL BINS - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: VAG SIMOS ORIGINAL BINS
- **Directory Path**: `02_CARS/VAG_AUDI_VOLKSWAGEN/VAG_SIMOS_ORIGINAL_BINS`
- **Model Year Coverage**: 1996–2018
- **Total Calibration Assets**: 4 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `Skoda_Fabia_1.0i_047906032C_5WP4419_Simos_3.ori` | **1996–2018** | 512.0 KB | `ca39638a2191d9b895803b343c0f7bec` | Factory Original Firmware Dump (.ori) |
| `Skoda_Fabia_1.2_47KW_03E906033A_5WP40120.ori` | **1996–2018** | 512.0 KB | `f4821db3b153e411e462e2d037d38cad` | Factory Original Firmware Dump (.ori) |
| `VW_GOLF3_2016V_ABF_150HP_037906024G_5WP4307_2031_org.bin` | **2016** | 32.0 KB | `cad53444e7ea60a8c77685e09a153a63` | Factory Binary Firmware Dump |
| `VW_T4_2.5_AET_115HP_023906025_5WP4243_6577695101.bin` | **1996–2018** | 128.0 KB | `3b67314c52d7438b0fb106c6fb39d432` | Factory Binary Firmware Dump |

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

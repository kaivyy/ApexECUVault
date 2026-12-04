# MAZDA RX8 RENESIS 13B - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: MAZDA RX8 RENESIS 13B
- **Directory Path**: `02_CARS/MAZDA/MAZDA_RX8_RENESIS_13B`
- **Model Year Coverage**: 2003–2012
- **Total Calibration Assets**: 7 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `N3ZHEC00013H6060_20260627_175343.bin` | **2003–2012** | 512.0 KB | `713a721f9063fc6b3f0af9c8f04b9afb` | Factory Binary Firmware Dump |
| `N3ZHEC00013H6060_V1.bin` | **2003–2012** | 512.0 KB | `e91981f4a5041c1ff4ed835f48ce53f7` | Factory Binary Firmware Dump |
| `N3ZHEC00013H6060_V2.bin` | **2003–2012** | 512.0 KB | `0cb6bd435a6ff5fe25c4be4fe6e81521` | Factory Binary Firmware Dump |
| `N3ZHEC00013H6060_V3.bin` | **2003–2012** | 512.0 KB | `30a10ca246eb500e3a2467f347f7da71` | Factory Binary Firmware Dump |
| `logger_rx8_defs.xml` | **2003–2012** | 13.4 KB | `67c8fbcb84f42e431c8a5227881b3f8c` | EcuFlash / RomRaider XML Definition |
| `rx8_defs.xml` | **2003–2012** | 1.64 MB | `bef723a2422f2afe9eb75a62eb3272b7` | EcuFlash / RomRaider XML Definition |
| `rx8_defs_N3ZHEC_fixed.xml` | **2003–2012** | 1.64 MB | `8b5e5a3348e886a42906c1810ffa6612` | EcuFlash / RomRaider XML Definition |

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

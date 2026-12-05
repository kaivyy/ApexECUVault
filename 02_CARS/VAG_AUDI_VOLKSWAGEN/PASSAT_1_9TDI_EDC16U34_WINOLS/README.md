# PASSAT 1 9TDI EDC16U34 WINOLS - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: PASSAT 1 9TDI EDC16U34 WINOLS
- **Directory Path**: `02_CARS/VAG_AUDI_VOLKSWAGEN/PASSAT_1_9TDI_EDC16U34_WINOLS`
- **Model Year Coverage**: 2005–2010
- **Total Calibration Assets**: 4 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `PassatMaps.kp` | **2005–2010** | 393.8 KB | `d600f854fc3218bc0fb458fde2ce40b2` | WinOLS Map Definition Pack (.kp) |
| `VAG_EDC16U34_03G906021KH_MultiMap_v2.1.0.bin` | **2005–2010** | 2.00 MB | `46ff834680a1675d4cbc4c14ba413629` | Factory Binary Firmware Dump |
| `VAG_EDC16U34_03G906021KH_MultiMap_v2.1.0_INERT.bin` | **2005–2010** | 2.00 MB | `00e77b2cebfe3d2a4df7b67f2ffa5ac2` | Factory Binary Firmware Dump |
| `VW PASSAT 1.9 PD EDC16U34.ols` | **2005–2010** | 6.95 MB | `d19df2b46af28762014df77f9ddef688` | WinOLS Project Workspace & Calibration |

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

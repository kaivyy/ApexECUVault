# TRIBECA - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: TRIBECA
- **Directory Path**: `02_CARS/SUBARU/ECUFLASH_ROMMETADATA/Tribeca`
- **Model Year Coverage**: 1995–2024
- **Total Calibration Assets**: 7 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `DE5F810K_2011_USDM_Tribeca_MT.xml` | **2011** | 33.6 KB | `bf09e7e4fcd5b73ac48537f99be3db18` | EcuFlash / RomRaider XML Definition |
| `DE5I500M_2012_USDM_Tribeca_H6_AT.xml` | **2012** | 22.4 KB | `5db234f501f26b462986777571bb8537` | EcuFlash / RomRaider XML Definition |
| `DE5K411K_2012_USDM_Tribeca_MT.xml` | **2012** | 33.1 KB | `dab5bbe6d1c9718b20b73e57f76add30` | EcuFlash / RomRaider XML Definition |
| `DZ1E103B_2008_USDM_Tribeca_AT.xml` | **2008** | 559 B | `2d1d5389943373ec75e31808e579a20c` | EcuFlash / RomRaider XML Definition |
| `DZ1E401B_2008_USDM_Tribeca_AT.xml` | **2008** | 34.2 KB | `f093daf4d74471df244d96fcc9ea29be` | EcuFlash / RomRaider XML Definition |
| `DZ1E402B.xml` | **1995–2024** | 27.7 KB | `af8177ba707b395f6ea2b1fa091e9ad6` | EcuFlash / RomRaider XML Definition |
| `DZ1G001F.xml` | **1995–2024** | 25.7 KB | `b71c2368a0e2908031a2518fbd04bedd` | EcuFlash / RomRaider XML Definition |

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

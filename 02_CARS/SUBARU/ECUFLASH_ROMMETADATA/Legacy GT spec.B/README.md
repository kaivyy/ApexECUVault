# LEGACY GT SPEC.B - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: LEGACY GT SPEC.B
- **Directory Path**: `02_CARS/SUBARU/ECUFLASH_ROMMETADATA/Legacy GT spec.B`
- **Model Year Coverage**: 1995–2024
- **Total Calibration Assets**: 9 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `A2TB000L.xml` | **1995–2024** | 7.6 KB | `865f7f25c3868e3ab434a6edebf826f9` | EcuFlash / RomRaider XML Definition |
| `A2TB001L.xml` | **1995–2024** | 33.4 KB | `93eef39ed5b3da3c29dbdcb525c34735` | EcuFlash / RomRaider XML Definition |
| `A2TB002C_2009_USDM_Legacy_GT_spec.B_AT.xml` | **2009** | 33.3 KB | `72da645f6ebfb26493d18c397832ef34` | EcuFlash / RomRaider XML Definition |
| `A2TB100K.xml` | **1995–2024** | 30.4 KB | `664d7e0b2e6adcc8e2861cdb75c337d4` | EcuFlash / RomRaider XML Definition |
| `A2UG000K_2006_JDM_Legacy_GT_spec.B_MT.xml` | **2006** | 30.2 KB | `d9f242375f1b0a8c03a41af3f07d3273` | EcuFlash / RomRaider XML Definition |
| `A2UG000L.xml` | **1995–2024** | 32.9 KB | `27500e10f3d1ef940f5a56fc553d6218` | EcuFlash / RomRaider XML Definition |
| `A2UI000K.xml` | **1995–2024** | 29.5 KB | `8c01e6fd41ffbcfc9f1f12a94e05305a` | EcuFlash / RomRaider XML Definition |
| `A2UI001L.xml` | **1995–2024** | 22.4 KB | `2229e4c44ac52ba49951251868d10213` | EcuFlash / RomRaider XML Definition |
| `A2UI001N.xml` | **1995–2024** | 34.5 KB | `78fd4649af1b84b540edec3246e178b9` | EcuFlash / RomRaider XML Definition |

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

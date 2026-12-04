# VAG SIEMENS PPD1 TDI - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: VAG SIEMENS PPD1 TDI
- **Directory Path**: `02_CARS/VAG_AUDI_VOLKSWAGEN/VAG_SIEMENS_PPD1_TDI`
- **Model Year Coverage**: 2005–2010
- **Total Calibration Assets**: 6 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `03g906018a-flash_bdmbin.bin` | **2005–2010** | 2.00 MB | `7631d8801260a15f2899a7eba3e04b22` | Factory Binary Firmware Dump |
| `29BDD160_ORI.bin` | **2005–2010** | 2.00 MB | `15e29253012040f91462937a0e53f345` | Factory Binary Firmware Dump |
| `Audi_20TDI170_A3_PPD12_03G906018DH_1185_ORI1.bin` | **2005–2010** | 244.0 KB | `4a84d998644f74c066d19d6d86b0f849` | Factory Binary Firmware Dump |
| `Passat140-B023.ori` | **2005–2010** | 256.0 KB | `0fcf3032f745b84d9869195c0960d207` | Factory Original Firmware Dump (.ori) |
| `Passat_EF84.ori` | **2005–2010** | 256.0 KB | `6e694fccbfcd15d43f3cf530ce1ea92a` | Factory Original Firmware Dump (.ori) |
| `Skoda_octavia_RS_2.0TDI_170HP_03G906018EB_PPD1_2.ori` | **2005–2010** | 2.00 MB | `d27447f75440417916813f48f7f74490` | Factory Original Firmware Dump (.ori) |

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

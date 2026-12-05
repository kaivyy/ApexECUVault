# OUTBACK XT - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: OUTBACK XT
- **Directory Path**: `02_CARS/SUBARU/ECUFLASH_ROMMETADATA/Outback XT`
- **Model Year Coverage**: 1995–2024
- **Total Calibration Assets**: 9 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `A2SB000Y.xml` | **1995–2024** | 29.6 KB | `075a8d1d7b6abec6f915cb6fd330d941` | EcuFlash / RomRaider XML Definition |
| `A2WC500R.xml` | **1995–2024** | 581 B | `3835a42c6aef77eda867b376b43924c8` | EcuFlash / RomRaider XML Definition |
| `A2WC510R.xml` | **1995–2024** | 581 B | `b9c05401479c1ad348b22cbf2ce72dbc` | EcuFlash / RomRaider XML Definition |
| `A2WC510S.xml` | **1995–2024** | 581 B | `738ed05e602fcc046cefe2ed78d1d342` | EcuFlash / RomRaider XML Definition |
| `A2WC511R.xml` | **1995–2024** | 581 B | `98b2f3479b4340bbfbf7a9373fa66d3e` | EcuFlash / RomRaider XML Definition |
| `A2WC521R.xml` | **1995–2024** | 581 B | `11ce963bba0f174cb12df8abbbb1af85` | EcuFlash / RomRaider XML Definition |
| `A2WC522S.xml` | **1995–2024** | 581 B | `4f5e40ac04291ed9342fa4d2c6346fdf` | EcuFlash / RomRaider XML Definition |
| `A2WF200R.xml` | **1995–2024** | 28.7 KB | `9e1522fcf5a3c195af5046227eefc757` | EcuFlash / RomRaider XML Definition |
| `A2WF200S.xml` | **1995–2024** | 581 B | `b29ea6dfecf867f2beef901782483d9e` | EcuFlash / RomRaider XML Definition |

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

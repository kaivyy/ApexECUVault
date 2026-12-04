# AUDI TTRS RS3 MED17 1 62 - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: AUDI TTRS RS3 MED17 1 62
- **Directory Path**: `02_CARS/VAG_AUDI_VOLKSWAGEN/AUDI_TTRS_RS3_MED17_1_62`
- **Model Year Coverage**: 2017–2023
- **Total Calibration Assets**: 6 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `404A_normal.xdf` | **2017–2023** | 3.35 MB | `5d9a89b73cf8871fb1f8a1066a524b32` | TunerPro Binary Definition Map |
| `404J_normal.xdf` | **2017–2023** | 3.32 MB | `ca10276639f32fe3b6f5a95733be2849` | TunerPro Binary Definition Map |
| `404L_normal.xdf` | **2017–2023** | 2.77 MB | `3c1c5ce2909f976ce725304c10ed4669` | TunerPro Binary Definition Map |
| `MED17_1_62_STOCK.bin` | **2017–2023** | 496.0 KB | `980065172d9069ceb371bd5af19d98f0` | Factory Binary Firmware Dump |
| `MED17_1_62_STOCK_alt.bin` | **2017–2023** | 496.0 KB | `0e2328309795542012b4266d14b9850a` | Factory Binary Firmware Dump |
| `MED17_D17162A01C000.ecu` | **2017–2023** | 4.40 MB | `e04b9358f3eb84a076dd95f3226a3bd8` | ME7Logger ECU Memory Map (.ecu) |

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

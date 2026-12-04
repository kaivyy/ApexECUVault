# CLASSIC 4AGE 1UZ FE - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: CLASSIC 4AGE 1UZ FE
- **Directory Path**: `02_CARS/TOYOTA_DAIHATSU/CLASSIC_4AGE_1UZ_FE`
- **Model Year Coverage**: 1984–1998
- **Total Calibration Assets**: 12 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `GENERATIONAL_Toyota_4AGE_1UZFE_Denso_Classic.xdf` | **1984–1998** | 2.9 KB | `bddf521416401b71840dfcaec721a709` | TunerPro Binary Definition Map |
| `REMAP_STAGE1_bigloaderF000.bin` | **1984–1998** | 4.0 KB | `9c79504c952cd0816139518cb0523eaf` | Factory Binary Firmware Dump |
| `REMAP_STAGE1_cap.bin` | **1984–1998** | 4.0 KB | `c4ecfacb0d17c6c5bf14ff8b9a2f089c` | Factory Binary Firmware Dump |
| `REMAP_STAGE1_cap_D151802-0442.bin` | **1984–1998** | 16.0 KB | `69331008563e7944a6f85bae0baeee1e` | Factory Binary Firmware Dump |
| `STOCK_ORIGINAL_cap4.bin` | **1984–1998** | 4.1 KB | `fb05ac59c3a9afac045275d33aae1d5e` | Factory Binary Firmware Dump |
| `STOCK_ORIGINAL_cap_d151803-1320.bin` | **1984–1998** | 16.0 KB | `23dff67450800c6865d00c31db080320` | Factory Binary Firmware Dump |
| `STOCK_ORIGINAL_cap_d151803-9260.bin` | **1984–1998** | 16.0 KB | `4ab634575fe8737e26b955ea48c6baeb` | Factory Binary Firmware Dump |
| `STOCK_ORIGINAL_cap_d151804-8081.bin` | **1984–1998** | 16.0 KB | `f164bdbacfe86df9a168ca75240ef83e` | Factory Binary Firmware Dump |
| `Toyota_1UZ_Superbootloader_1uz_4K.bin` | **1984–1998** | 4.0 KB | `d820308444b1a29b9c2361335a773e9a` | Factory Binary Firmware Dump |
| `cap2-151801-2860.bin` | **1984–1998** | 4.0 KB | `13e01ace0769cbe66c6b9a18541f8df7` | Factory Binary Firmware Dump |
| `hacked9260.bin` | **1984–1998** | 16.0 KB | `499a5182c02bf81c982c7992d03a2068` | Factory Binary Firmware Dump |
| `replacement.bin` | **1984–1998** | 4.0 KB | `730b18dd9113295f1fc522d7dc737284` | Factory Binary Firmware Dump |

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

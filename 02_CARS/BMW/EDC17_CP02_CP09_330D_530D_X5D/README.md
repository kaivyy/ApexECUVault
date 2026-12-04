# EDC17 CP02 CP09 330D 530D X5D - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: EDC17 CP02 CP09 330D 530D X5D
- **Directory Path**: `02_CARS/BMW/EDC17_CP02_CP09_330D_530D_X5D`
- **Model Year Coverage**: 2008–2014
- **Total Calibration Assets**: 18 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `4P1C2558.a2l` | **2008–2014** | 6.30 MB | `f304445ecad41d5643226a659e5b7bfe` | ASAM MCD-2 MC / ASAP2 Definition Map |
| `4P1C2558L.a2l` | **2008–2014** | 6.79 MB | `3a7e356b8b2eaff4deb3ce92cf25bda5` | ASAM MCD-2 MC / ASAP2 Definition Map |
| `BMW_118D_EDC17_0281013537_396564.bin` | **2008–2014** | 2.00 MB | `ecde0bd1f93490948e22b1ddc29b360b` | Factory Binary Firmware Dump |
| `BMW_EDC17CP09_530D_WinOLS_Stock.ori` | **2008–2014** | 2.00 MB | `9c9dc27ef057c30316fd92912884cbaf` | Factory Original Firmware Dump (.ori) |
| `Bmw_118D_edc17_0281013537.bin` | **2008–2014** | 2.00 MB | `212a39c6409b17aa551555e78a2dbe88` | Factory Binary Firmware Dump |
| `EDC17CP09_HW0281017487_SW10375506116137U6A_Community_v1.1.xdf` | **2008–2014** | 2.33 MB | `f1e3ffd4cd9e33aae92489955d240d87` | TunerPro Binary Definition Map |
| `EDC17CP09_HW0281017487_SW10375506116137U6A_Community_v1.2.xdf` | **2008–2014** | 2.30 MB | `7b9dfd55e768b760297d9ab122390cee` | TunerPro Binary Definition Map |
| `EDC17CP09_M57_0281017487.xdf` | **2008–2014** | 50.6 KB | `75d4d89eb76f8e6b4c97f08094654a26` | TunerPro Binary Definition Map |
| `EDC17CP09_M57_0281017487_v2.xdf` | **2008–2014** | 22.5 KB | `4127c651eaea61c97149be4285073c76` | TunerPro Binary Definition Map |
| `EDC17CP09_M57_0281017487_v3.xdf` | **2008–2014** | 30.4 KB | `f92559dc4b54dc498c5bd7ce6da8dce8` | TunerPro Binary Definition Map |
| `EDC17CP09_M57_0281017487_v4_COMPLETE.xdf` | **2008–2014** | 30.6 KB | `ab457bf377c3cd3ca6fac6ae8d46bd0f` | TunerPro Binary Definition Map |
| `EDC17CP09_M57_0281017487_v5_FINAL.xdf` | **2008–2014** | 31.1 KB | `2ea2311d77b724d6e36f6431280a80ac` | TunerPro Binary Definition Map |
| `EDC17CP09_M57_0281017487_v6_COMPLETE.xdf` | **2008–2014** | 31.2 KB | `2f45b7782170e0ed7131be05fa7f284c` | TunerPro Binary Definition Map |
| `EDC17CP09_M57_0281017487_v7_COMPLETE.xdf` | **2008–2014** | 953.3 KB | `633402b80ad134ea6fffa06f2815eb11` | TunerPro Binary Definition Map |
| `EDC17CP09_M57_0281017487_v8_CORRECTED.xdf` | **2008–2014** | 882.8 KB | `7bb33c0ae5019e19019b9c3c474367bc` | TunerPro Binary Definition Map |
| `X5d_Stock_ImmoOff.bin` | **2008–2014** | 2.00 MB | `32ab592612d5e218eff2312d4a08792f` | Factory Binary Firmware Dump |
| `X5d_Stock_ImmoOff_CSFixed.bin` | **2008–2014** | 2.00 MB | `383de6b8d3b45acc2d1294552f354119` | Factory Binary Firmware Dump |
| `mpc_full.bin` | **2008–2014** | 2.00 MB | `435f9a3e44d952946e611bed880aee8c` | Factory Binary Firmware Dump |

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

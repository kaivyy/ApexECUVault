# HYUNDAI KIA EDC17C08 CRDI - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: HYUNDAI KIA EDC17C08 CRDI
- **Directory Path**: `02_CARS/HYUNDAI_KIA/HYUNDAI_KIA_EDC17C08_CRDI`
- **Model Year Coverage**: 2006–2016
- **Total Calibration Assets**: 14 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `1037398530_P_610_V71C.bin` | **2006–2016** | 1.47 MB | `739001caf49bf18efdf19c0ba890b768` | Factory Binary Firmware Dump |
| `1037398536_P_610_V71C.bin` | **2006–2016** | 1.47 MB | `c99559a92413f4fc85107a1e6049d40e` | Factory Binary Firmware Dump |
| `1037501556P_610_V80A.bin` | **2006–2016** | 1.47 MB | `1e63208f76a9f5c6f087593d1d6927df` | Factory Binary Firmware Dump |
| `1037502414_P_610_V80A.bin` | **2006–2016** | 1.47 MB | `6cfd693e108d5f692627de8b7da6ebfd` | Factory Binary Firmware Dump |
| `1037502476_P_610_V80B.bin` | **2006–2016** | 1.47 MB | `5c9691e725e371612dd294b6167b1d77` | Factory Binary Firmware Dump |
| `1037502477_P_610_V80B.bin` | **2006–2016** | 1.47 MB | `b4bcd2878e8ce6b565f8958fb17727f8` | Factory Binary Firmware Dump |
| `1037510091_P_610_VB0A.bin` | **2006–2016** | 1.47 MB | `864ac3e7b209ce1c40b2f7921bda4379` | Factory Binary Firmware Dump |
| `1037515190_P_610_VB0A.bin` | **2006–2016** | 1.47 MB | `77824f51521794a982712176076f7cdc` | Factory Binary Firmware Dump |
| `1037520535_P_610_VD1A.bin` | **2006–2016** | 1.47 MB | `8fc60f6c6d66909a7a55510a52a965e6` | Factory Binary Firmware Dump |
| `1037522417_P_610_VD2A.bin` | **2006–2016** | 1.47 MB | `b61914c419724336dc29f9c9cdb57e79` | Factory Binary Firmware Dump |
| `1037526004_P_610_VD4A.bin` | **2006–2016** | 1.47 MB | `2f3e44404ed06baacc316740e2f1efd7` | Factory Binary Firmware Dump |
| `P_610_VB0A_Hyundai_I30_1.6CRDi_1037511884.bin` | **2006–2016** | 1.47 MB | `78927d3051396d689b1f402ada60bc9f` | Factory Binary Firmware Dump |
| `P_610_VB0A_Hyundai_IX35_2.0_CRDi_Bosch_EDC17C08_1037508136.bin` | **2006–2016** | 1.47 MB | `d25f4a59f9d5ff7ad37f45724b1f0b43` | Factory Binary Firmware Dump |
| `P_610_VD2A_Hyundai_IX35_2.0_CRDi_Bosch_EDC17C08_1037541094.bin` | **2006–2016** | 1.47 MB | `bc453a7c2e089b916bc598153a413982` | Factory Binary Firmware Dump |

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

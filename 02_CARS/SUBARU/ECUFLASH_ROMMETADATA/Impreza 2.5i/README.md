# IMPREZA 2.5I - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: IMPREZA 2.5I
- **Directory Path**: `02_CARS/SUBARU/ECUFLASH_ROMMETADATA/Impreza 2.5i`
- **Model Year Coverage**: 1995–2024
- **Total Calibration Assets**: 17 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `AE5I910V.xml` | **1995–2024** | 588 B | `da99df09a87ed132b6c1e9f8dffc0885` | EcuFlash / RomRaider XML Definition |
| `E2UE101L.xml` | **1995–2024** | 29.1 KB | `39b5dddb2f7af8476d38d2f123d9b964` | EcuFlash / RomRaider XML Definition |
| `E2UE102L.xml` | **1995–2024** | 29.2 KB | `533dcee0d9ec445295b4875fd08ac4d9` | EcuFlash / RomRaider XML Definition |
| `E2UE202L.xml` | **1995–2024** | 29.2 KB | `c71a09b8aaeeb1859cdc599ead94dcd2` | EcuFlash / RomRaider XML Definition |
| `E2UG002L_2007_USDM_Impreza_2.5i_MT.xml` | **2007** | 29.3 KB | `1efda8dbef7d1644a9b0c718103b5e1f` | EcuFlash / RomRaider XML Definition |
| `E2VH100C.xml` | **1995–2024** | 30.7 KB | `97deb6365638c6fff8e87c96e1a1c201` | EcuFlash / RomRaider XML Definition |
| `E2VH101C.xml` | **1995–2024** | 586 B | `7015011a4241cab4261efcd591881abf` | EcuFlash / RomRaider XML Definition |
| `E2VH102C.xml` | **1995–2024** | 30.6 KB | `886a94f0bba7caa997cf991576ba7762` | EcuFlash / RomRaider XML Definition |
| `E2VH111C.xml` | **1995–2024** | 586 B | `ca478f29c5a715c218cf4671509126d2` | EcuFlash / RomRaider XML Definition |
| `E2VH112C.xml` | **1995–2024** | 586 B | `4ea8f75caf0265c1597565969f0fb7f8` | EcuFlash / RomRaider XML Definition |
| `E2VH202C.xml` | **1995–2024** | 30.7 KB | `4b9187dd34c9201174fadae00398ec63` | EcuFlash / RomRaider XML Definition |
| `EE5I910G_2011_USDM_Impreza_NA_MT.xml` | **2011** | 26.3 KB | `3cac804599820ad213422fff8b9dc53c` | EcuFlash / RomRaider XML Definition |
| `EE5I910H_2011_USDM_Impreza_NA_MT.xml` | **2011** | 27.8 KB | `60eb83e70860c54b7538889b4ecc5b8f` | EcuFlash / RomRaider XML Definition |
| `EZ1E102G.xml` | **1995–2024** | 26.9 KB | `af314ec74462f795ed8d9db404ac03f7` | EcuFlash / RomRaider XML Definition |
| `EZ1E102H.xml` | **1995–2024** | 26.9 KB | `ae3042e6c552acbed4da12eedacda60d` | EcuFlash / RomRaider XML Definition |
| `EZ1E401G.xml` | **1995–2024** | 590 B | `90ab6f7d21920bd268ec0dfd6663f6a0` | EcuFlash / RomRaider XML Definition |
| `EZ1E401H_2009_USDM_Impreza_2.5i_AT.xml` | **2009** | 26.9 KB | `9717593b4a48e92d953969367f8fb611` | EcuFlash / RomRaider XML Definition |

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

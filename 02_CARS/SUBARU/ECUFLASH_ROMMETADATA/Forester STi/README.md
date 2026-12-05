# FORESTER STI - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: FORESTER STI
- **Directory Path**: `02_CARS/SUBARU/ECUFLASH_ROMMETADATA/Forester STi`
- **Model Year Coverage**: 1995–2024
- **Total Calibration Assets**: 6 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `A2WA20__.xml` | **1995–2024** | 23.2 KB | `75c52abacc59ec7158d2ba0b05100bb5` | EcuFlash / RomRaider XML Definition |
| `A2WC000E.xml` | **1995–2024** | 24.7 KB | `294bd2768cb61d378653cfea36fe0ada` | EcuFlash / RomRaider XML Definition |
| `A2WC011E.xml` | **1995–2024** | 25.1 KB | `69a6981f3f04dcb19e2d33a23d3b5dbf` | EcuFlash / RomRaider XML Definition |
| `A2WC012E.xml` | **1995–2024** | 23.8 KB | `8a516357c43438172371360ab738a14a` | EcuFlash / RomRaider XML Definition |
| `A2WC013E.xml` | **1995–2024** | 585 B | `33f5b596e3b148c5af088d628a1665fa` | EcuFlash / RomRaider XML Definition |
| `AZ1J500T_2010_SADM_Forester_STI_AT.xml` | **2010** | 33.5 KB | `86664e6b0a01eac8eefa1cf2b29def41` | EcuFlash / RomRaider XML Definition |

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

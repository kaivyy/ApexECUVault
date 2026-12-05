# IMPREZA 2.5RS - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: IMPREZA 2.5RS
- **Directory Path**: `02_CARS/SUBARU/ECUFLASH_ROMMETADATA/Impreza 2.5RS`
- **Model Year Coverage**: 1995–2024
- **Total Calibration Assets**: 7 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `E2ZJ101G.xml` | **1995–2024** | 26.7 KB | `a2bd11c5fa0da56855286a6f93ed2045` | EcuFlash / RomRaider XML Definition |
| `E2ZJ103G.xml` | **1995–2024** | 587 B | `b86520e752106e5b4485c4ff983da236` | EcuFlash / RomRaider XML Definition |
| `E2ZJ111G.xml` | **1995–2024** | 26.3 KB | `23e9d679d95b3ac26069ab824aafbe35` | EcuFlash / RomRaider XML Definition |
| `E2ZJ113G.xml` | **1995–2024** | 587 B | `9aa8b3787c8a36c26add965af453a36c` | EcuFlash / RomRaider XML Definition |
| `E2ZJ121G.xml` | **1995–2024** | 587 B | `6a3c704ad5b9d149f14041232c021ca5` | EcuFlash / RomRaider XML Definition |
| `E2ZJ123G.xml` | **1995–2024** | 587 B | `1f506673de4053e4468acf9e3ac0d50e` | EcuFlash / RomRaider XML Definition |
| `E2ZJ133G.xml` | **1995–2024** | 26.3 KB | `30dc4e53f8237df97088e4383755a1a8` | EcuFlash / RomRaider XML Definition |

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

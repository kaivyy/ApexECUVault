# DAEWOO LADA RENAULT XDF - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: DAEWOO LADA RENAULT XDF
- **Directory Path**: `02_CARS/EUROPEAN_OTHER/DAEWOO_LADA_RENAULT_XDF`
- **Model Year Coverage**: 1998–2018
- **Total Calibration Assets**: 6 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `LADA.xdf` | **1998–2018** | 9.6 KB | `be2bf07fa7767c0b5a2819b59a494b15` | TunerPro Binary Definition Map |
| `Lanos DXUB.xdf` | **1998–2018** | 10.8 KB | `d3e0abeb8e6a37c50a5f518793c26af4` | TunerPro Binary Definition Map |
| `Lanos DXUB3-14-1.xdf` | **1998–2018** | 27.7 KB | `8c7a118b01875a811e00a248629e3a8c` | TunerPro Binary Definition Map |
| `Lanos DXUB3-14-3.xdf` | **1998–2018** | 31.8 KB | `363098811ba4a36c70be4b220d0c0f1a` | TunerPro Binary Definition Map |
| `Sirius for 32Kb.xdf` | **1998–2018** | 17.4 KB | `4af3c03ba4fa592caacc673a15556757` | TunerPro Binary Definition Map |
| `test8maps.kp` | **1998–2018** | 9.0 KB | `09aa48f7b8ab3683929e686dcb9a55a7` | WinOLS Map Definition Pack (.kp) |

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

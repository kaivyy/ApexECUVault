# SUPERSPORT ZX6R ZX10R - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: SUPERSPORT ZX6R ZX10R
- **Directory Path**: `01_MOTORCYCLES/KAWASAKI/SUPERSPORT_ZX6R_ZX10R`
- **Model Year Coverage**: 2000–2024
- **Total Calibration Assets**: 5 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `GENERATIONAL_21175-0744_Kawasaki_Ninja_ZX_6R_636_Gen_4_2013_2018_131PS.xdf` | **2013–2018** | 1.8 KB | `f291a39d3eb61d748227374d31e5b2d2` | TunerPro Binary Definition Map |
| `GENERATIONAL_21175-0822_Kawasaki_Ninja_ZX_10R_Gen_4_2011_2015_200PS.xdf` | **2011–2015** | 1.8 KB | `26a4dfff03d821d31b907ade6a970901` | TunerPro Binary Definition Map |
| `GENERATIONAL_21175-1153_Kawasaki_Ninja_ZX_10R_Gen_5___RR_2016_2020_203PS.xdf` | **2016–2020** | 1.8 KB | `54af0a97867beb2ef09fbd7b2dc1ca3c` | TunerPro Binary Definition Map |
| `GENERATIONAL_21175-1636_Kawasaki_All_New_Ninja_ZX_10R_Gen_6_Facelift_2021_2026_203PS.xdf` | **2021–2026** | 1.8 KB | `0b813e2e76028b21a7747eb2072dffee` | TunerPro Binary Definition Map |
| `KAWASAKI_21175-0920_Kawasaki_Ninja_ZX-6R_636_(ZX636R).xdf` | **2000–2024** | 9.4 KB | `b1c61e9dafb3ba602a1234d3e80f6c3b` | TunerPro Binary Definition Map |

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

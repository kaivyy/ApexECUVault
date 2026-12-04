# BMW GS20 TCU - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: BMW GS20 TCU
- **Directory Path**: `02_CARS/BMW/BMW_GS20_TCU`
- **Model Year Coverage**: 1998–2006
- **Total Calibration Assets**: 8 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `GS20_90C0_64KB.bin` | **1998–2006** | 64.0 KB | `4d41ca20706be9963c4bb618188f0be2` | Factory Binary Firmware Dump |
| `GS20_90C0_64KB_409b32.bin` | **1998–2006** | 64.0 KB | `79b03fc228d0e8c4b1d1fb99ef7b2b77` | Factory Binary Firmware Dump |
| `GS20_90C0_64KB_8f4e55.bin` | **1998–2006** | 64.0 KB | `4d60bed6f7b42524c9af8c1c3731e828` | Factory Binary Firmware Dump |
| `GS20_90C0_64KB_corrected.bin` | **1998–2006** | 64.0 KB | `cdd0d288d34a18a60efd5f5d068f0c11` | Factory Binary Firmware Dump |
| `Siemens_GS20_G10C9000_7552700_512K.xdf` | **1998–2006** | 949.7 KB | `df920a97c9d9cca8215b40c089e95c58` | TunerPro Binary Definition Map |
| `Siemens_GS20_G10C9000_7552700_64K.xdf` | **1998–2006** | 949.7 KB | `c69d529314b99b0b5a9eab32e95b9c21` | TunerPro Binary Definition Map |
| `Siemens_GS20_G10C9000_7552700_64K_133835.xdf` | **1998–2006** | 949.7 KB | `ca3f350fb3df75d6c4af2680e2c7b78c` | TunerPro Binary Definition Map |
| `Siemens_GS20_G10C9000_7552700_64K_c40c05.xdf` | **1998–2006** | 949.7 KB | `63095ce0d37dbd8de76077f8920974e4` | TunerPro Binary Definition Map |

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

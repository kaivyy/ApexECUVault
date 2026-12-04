# BMW ME9 VALVETRONIC - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: BMW ME9 VALVETRONIC
- **Directory Path**: `02_CARS/BMW/BMW_ME9_VALVETRONIC`
- **Model Year Coverage**: 2001–2010
- **Total Calibration Assets**: 22 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `6m661411.A2L` | **2001–2010** | 11.24 MB | `eb4ccf01310c0c984f85fa5ae683f2d1` | ASAM MCD-2 MC / ASAP2 Definition Map |
| `715C360B.hex` | **2001–2010** | 360.1 KB | `d1077ce406203d1fecec63227b291e12` | Intel HEX Calibration Firmware |
| `715C4000_R2.hex` | **2001–2010** | 360.1 KB | `8bcd558793c24cbcb57f2fd610f9c024` | Intel HEX Calibration Firmware |
| `715c360b.a2l` | **2001–2010** | 5.83 MB | `7abf783e062afc75d876576259a9f716` | ASAM MCD-2 MC / ASAP2 Definition Map |
| `715c4000_r2.a2l` | **2001–2010** | 5.83 MB | `593380f375e0506d566032e185c9edf0` | ASAM MCD-2 MC / ASAP2 Definition Map |
| `715c4500.a2l` | **2001–2010** | 5.84 MB | `a4a9151a25f65232f63808504bd59fa1` | ASAM MCD-2 MC / ASAP2 Definition Map |
| `725D601B.a2l` | **2001–2010** | 8.84 MB | `a0d357ffa984ef52d42b6e57b6a23ebb` | ASAM MCD-2 MC / ASAP2 Definition Map |
| `770115XE.BIN` | **2001–2010** | 1.00 MB | `fa99f575833b2b32b5a66220668ae2cd` | Factory Binary Firmware Dump |
| `770115XE.a2l` | **2001–2010** | 4.18 MB | `d8dba884908075609874440ca9ed60c4` | ASAM MCD-2 MC / ASAP2 Definition Map |
| `770115XE.s19` | **2001–2010** | 3.33 MB | `c534c89935cbb5c0d331b3ab6bad69f4` | Motorola S-Record Firmware (.s19) |
| `770115XE_2.s19` | **2001–2010** | 3.26 MB | `dc3449ea728cad3ca7aca0cadcbe49d0` | Motorola S-Record Firmware (.s19) |
| `770115XE_BOSCH.s19` | **2001–2010** | 2.51 MB | `c8618ccaf5fb422e03e1b4a3700c969a` | Motorola S-Record Firmware (.s19) |
| `770115XE_BOSCH_2.s19` | **2001–2010** | 2.46 MB | `07ca047f015744b6d1da2b1a7b335060` | Motorola S-Record Firmware (.s19) |
| `770115XE_alt.a2l` | **2001–2010** | 3.98 MB | `7155ad8562bc86f2060463d2ae7665cb` | ASAM MCD-2 MC / ASAP2 Definition Map |
| `BMW ME9.ols` | **2001–2010** | 3.30 MB | `a04df59f33e78768e967327be72f7b52` | WinOLS Project Workspace & Calibration |
| `E63.xdf` | **2001–2010** | 108.6 KB | `8a82897f7673b18201ba8b40f9bb9fa0` | TunerPro Binary Definition Map |
| `WinOLS (545i   7180A560B BMW E60-E61 (Original) ).ols` | **2001–2010** | 2.72 MB | `d68aa26df0bb069a5918bd327a87291d` | WinOLS Project Workspace & Calibration |
| `WinOLS (BMW E60-E61 (Original) - 7180A560B).kp` | **2001–2010** | 250.9 KB | `772b92c7f38dcb0f5221dddae6af0be6` | WinOLS Map Definition Pack (.kp) |
| `WinOLS (BMW E60-E61 (Original) - 7180A560B).xdf` | **2001–2010** | 4.18 MB | `37c6dbf0d0ef9de4299af0631d3f0aa9` | TunerPro Binary Definition Map |
| `WinOLS_BMW_E60-E61_Original_-_7180A560B.bin` | **2001–2010** | 128.0 KB | `a0ac9d2de8f9a472ff45120791fe72a7` | Factory Binary Firmware Dump |
| `c45amqv1.hex` | **2001–2010** | 360.1 KB | `ee3ead0cbb8ab8d84ccac40446789fa6` | Intel HEX Calibration Firmware |
| `e46me9.xdf` | **2001–2010** | 1.96 MB | `6809d0da30e1aea292dafb765c8c1168` | TunerPro Binary Definition Map |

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

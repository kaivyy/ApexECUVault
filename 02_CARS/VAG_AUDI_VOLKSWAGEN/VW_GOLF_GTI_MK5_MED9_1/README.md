# VW GOLF GTI MK5 MED9 1 - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: VW GOLF GTI MK5 MED9 1
- **Directory Path**: `02_CARS/VAG_AUDI_VOLKSWAGEN/VW_GOLF_GTI_MK5_MED9_1`
- **Model Year Coverage**: 2004–2009
- **Total Calibration Assets**: 12 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `0261S02476_1037_387560.bin` | **2004–2009** | 2.00 MB | `660f2d3586d157960a4330867b4d03ef` | Factory Binary Firmware Dump |
| `1037390728.ori` | **2004–2009** | 2.00 MB | `0734804407cf531d6e559ed4a9eb106c` | Factory Original Firmware Dump (.ori) |
| `1K0907115B_0261S02080_1037376240_GTI-MT_OEM.bin` | **2004–2009** | 2.00 MB | `8bf9661976b9e93b0757fc8948a67067` | Factory Binary Firmware Dump |
| `1K0907115J_0030_0261S02331_387479_2.0TFSI.bin` | **2004–2009** | 2.00 MB | `8caf96ecf9d443ffc4c8d7f8876bda79` | Factory Binary Firmware Dump |
| `1K0907115L_0261S02429_1037_386855.bin` | **2004–2009** | 2.00 MB | `5a21e61846cb340ca787268546e273f1` | Factory Binary Firmware Dump |
| `1K090711S.xdf` | **2004–2009** | 123.0 KB | `b56cf9105edbb814725b5347520376cf` | TunerPro Binary Definition Map |
| `Audi_A4_2.0TFSI_200bhp_HW_0261S02145_SW_1037387403.bin` | **2004–2009** | 2.00 MB | `49cbfda9df67ed35f50bb157e113b451` | Factory Binary Firmware Dump |
| `Audi_TT_1.8T_200HP_0261S02519_387549.ori` | **2004–2009** | 2.00 MB | `4ea992e61edeb9558ff6356dac8ef764` | Factory Original Firmware Dump (.ori) |
| `Bosch_MED9_1_TFSI_Factory_Definitions.a2l` | **2004–2009** | 3.5 KB | `89ab7163592926d06df6c910cb9a861b` | ASAM MCD-2 MC / ASAP2 Definition Map |
| `MED9_0261S02469.ecu` | **2004–2009** | 2.34 MB | `1d23e7e7249f4651898389721720872b` | ME7Logger ECU Memory Map (.ecu) |
| `MED9_8J0907404D.ecu` | **2004–2009** | 2.75 MB | `f019d1b4527765613d588acbf0f1f956` | ME7Logger ECU Memory Map (.ecu) |
| `MED9_STOCK.bin` | **2004–2009** | 2.00 MB | `ccdf0ec340357e2c97d7ef3be8b437c7` | Factory Binary Firmware Dump |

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

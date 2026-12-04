# BOSCH EDC17CP14 2 0TDI - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: BOSCH EDC17CP14 2 0TDI
- **Directory Path**: `02_CARS/VAG_AUDI_VOLKSWAGEN/BOSCH_EDC17CP14_2_0TDI`
- **Model Year Coverage**: 2008–2012
- **Total Calibration Assets**: 11 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `AUDI_Q5_03L906022P_396010_2.0_TDI_170CV_EDC17.ori` | **2008–2012** | 2.00 MB | `3911cecb44afd85c19a346689a392e83` | Factory Original Firmware Dump (.ori) |
| `Audi_A4_2.0_TDI_140HP_03L906022B_396484.bin` | **2008–2012** | 2.00 MB | `c348921e2a54a67f4e79952bf9d9ae3e` | Factory Binary Firmware Dump |
| `Audi_A4_B8_8K_3_0l_TDI_CR_176_kW_Bosch_EDC_17CP14_UDS.bin` | **2008–2012** | 512.0 KB | `3d159e8987c677279831bd6ff56b9386` | Factory Binary Firmware Dump |
| `Audi_Q5_2.0TDI_170HP_03L906022NH_03L906022B_500120.ori` | **2008–2012** | 2.00 MB | `6cc612e4d8b79165b671e4aa1a52a4b8` | Factory Original Firmware Dump (.ori) |
| `Seat_Exeo_2.0_CR_150HP_EDC17CP14_03L906022GE_1037500117.ori` | **2008–2012** | 512.0 KB | `dc13b69f2710a6c4874f4508f12f3c86` | Factory Original Firmware Dump (.ori) |
| `VW_Scirocco_2009_2.0_tdi_ct_edc17_03L906022G_78_03L906022R_3887H_R4_2.0_EDC_G000SG_BPG_81010_03_09113H01_13341149.ori` | **2009** | 2.00 MB | `fa8aede9c5a89dff757c53a679d29e59` | Factory Original Firmware Dump (.ori) |
| `edc17cp14-new.EPR` | **2008–2012** | 128.0 KB | `8180454546be7dfb91b590695b4147d3` | TriCore EEPROM Memory Dump (.epr) |
| `edc17cp14-new.FLS` | **2008–2012** | 2.00 MB | `eba89469dabaf0244da3678cc792152a` | TriCore Full Flash Read (.fls) |
| `edc17cp14-new.MPC` | **2008–2012** | 2.00 MB | `4805671e79e3575fbb8d8dede3d5b528` | Microcontroller MPC Flash Dump (.mpc) |
| `edc17cp14-old.EPR` | **2008–2012** | 128.0 KB | `301e7ad940f8e6da565f9ef26a2386cc` | TriCore EEPROM Memory Dump (.epr) |
| `edc17cp14-old.MPC` | **2008–2012** | 2.00 MB | `f0430b05d3f74898167d5dbe83be893e` | Microcontroller MPC Flash Dump (.mpc) |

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

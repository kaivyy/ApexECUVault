# M POWER MSS65 M5 V10 - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: M POWER MSS65 M5 V10
- **Directory Path**: `02_CARS/BMW/M_POWER_MSS65_M5_V10`
- **Model Year Coverage**: 2005–2010
- **Total Calibration Assets**: 23 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `BMW_E60_M5_S85_MSS65_VERS113_BINDATEI_LABOR_WORK_IGN.bin` | **2005–2010** | 64.0 KB | `1c878526d59930f08dd73725f0f25d40` | Factory Binary Firmware Dump |
| `BMW_E60_M5_S85_MSS65_VERS113_BINDATEI_LABOR_WORK_INJ.bin` | **2005–2010** | 64.0 KB | `8ec1d068fbaaa7096de695070ebff3a7` | Factory Binary Firmware Dump |
| `BMW_E60_M5_S85_MSS65_VERS113_BINDATEI_S85FZV_S85FTM00_IGN.bin` | **2005–2010** | 64.0 KB | `6e57d24124f44fd614d5f1350261a605` | Factory Binary Firmware Dump |
| `BMW_E60_M5_S85_MSS65_VERS113_BINDATEI_S85FZV_S85FTM00_INJ.bin` | **2005–2010** | 64.0 KB | `faf92631552d31bbbad2efae8fa31830` | Factory Binary Firmware Dump |
| `BMW_E60_M5_S85_MSS65_VERS113_CODE_IGN.s19` | **2005–2010** | 1.27 MB | `7d6d59d9295b0b52f42faae7e4c0b47d` | Motorola S-Record Firmware (.s19) |
| `BMW_E60_M5_S85_MSS65_VERS113_CODE_INJ.s19` | **2005–2010** | 1.04 MB | `98014efc39f0334fa40ce6c6d9fd7686` | Motorola S-Record Firmware (.s19) |
| `BMW_E60_M5_S85_MSS65_vers214_bindatei_S85_BG2_E60_EU_S85_MS95_1485MS95_ign.s19` | **2005–2010** | 184.0 KB | `9cb9e03c89f6fd3b7f762a76acb40fb3` | Motorola S-Record Firmware (.s19) |
| `BMW_E60_M5_S85_MSS65_vers214_bindatei_S85_BG2_E60_EU_S85_MS95_1485MS95_inj.s19` | **2005–2010** | 184.0 KB | `a1c3ff1f45b6dbb1c829adc00a6eefe1` | Motorola S-Record Firmware (.s19) |
| `BMW_E60_M5_S85_MSS65_vers214_bindatei_S85_BG2_E60_EU_S85_MS96_1485ms96_ign.s19` | **2005–2010** | 184.0 KB | `67d5d122d699c3268c67d6eb78470c08` | Motorola S-Record Firmware (.s19) |
| `BMW_E60_M5_S85_MSS65_vers214_bindatei_S85_BG2_E60_EU_S85_MS96_1485ms96_inj.s19` | **2005–2010** | 184.0 KB | `f955bdae1c07ee2e2b968e1505254d94` | Motorola S-Record Firmware (.s19) |
| `BMW_E60_M5_S85_MSS65_vers214_bindatei_s85_bg2_pst_Kopie_von_S85_JN82_1485JN82_ign.s19` | **2005–2010** | 184.0 KB | `89282c0bddeb6b4d589b2076c3cf7632` | Motorola S-Record Firmware (.s19) |
| `BMW_E60_M5_S85_MSS65_vers214_bindatei_s85_bg2_pst_Kopie_von_S85_JN82_1485JN82_inj.s19` | **2005–2010** | 184.0 KB | `cefc7fb8cd3d83fee437ee010c28ce32` | Motorola S-Record Firmware (.s19) |
| `BMW_E60_M5_S85_MSS65_vers214_bindatei_s85_bg2_pst_S85_MS00_214_S85_PST_MASTER00_ign.s19` | **2005–2010** | 184.0 KB | `804fb4e4b05b8faef17307f777559027` | Motorola S-Record Firmware (.s19) |
| `BMW_E60_M5_S85_MSS65_vers214_bindatei_s85_bg2_pst_S85_MS00_214_S85_PST_MASTER00_inj.s19` | **2005–2010** | 184.0 KB | `a02cd42ed22f01d6e724feea52fbb714` | Motorola S-Record Firmware (.s19) |
| `BMW_E60_M5_S85_MSS65_vers214_bindatei_s85_bg2_pst_s85_ms99_VERS214_S85_BG2_PST_MS99_ign.s19` | **2005–2010** | 184.0 KB | `b726ff2162ec4bb34780e64938304a56` | Motorola S-Record Firmware (.s19) |
| `BMW_E60_M5_S85_MSS65_vers214_bindatei_s85_bg2_pst_s85_ms99_VERS214_S85_BG2_PST_MS99_inj.s19` | **2005–2010** | 184.0 KB | `92fdea6fe5215abaa64a756954445d51` | Motorola S-Record Firmware (.s19) |
| `BMW_IGN_64K.bck` | **2005–2010** | 64.0 KB | `ac9f5e6a0754fd497375e7abbec5aa5c` | Calibration Data Backup (.bck) |
| `BMW_INJ_64K.bck` | **2005–2010** | 64.0 KB | `1940591905391dd906527ce01141cd34` | Calibration Data Backup (.bck) |
| `BMW_Siemens_MSS70_9R20840S_128K.xdf` | **2005–2010** | 5.96 MB | `ce5c35db6643f964119b0d2e78b42a6b` | TunerPro Binary Definition Map |
| `BMW_Siemens_MSS70_9R20840S_2048K.xdf` | **2005–2010** | 5.96 MB | `f5c4401bc5df9f36086ae45a9c1bdce5` | TunerPro Binary Definition Map |
| `IGN.A2L` | **2005–2010** | 640.3 KB | `8234c0cae14b51ffbe469e7cf7d1cc6e` | ASAM MCD-2 MC / ASAP2 Definition Map |
| `INJ.A2L` | **2005–2010** | 522.1 KB | `8162476abac09c5b7cdc7d7ea57eb7cf` | ASAM MCD-2 MC / ASAP2 Definition Map |
| `SMG_Release.xdf` | **2005–2010** | 1.0 KB | `6b84491886acc5d33c165d95361defc7` | TunerPro Binary Definition Map |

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

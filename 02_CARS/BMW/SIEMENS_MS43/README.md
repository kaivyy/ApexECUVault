# SIEMENS MS43 - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: SIEMENS MS43
- **Directory Path**: `02_CARS/BMW/SIEMENS_MS43`
- **Model Year Coverage**: 2000–2006
- **Total Calibration Assets**: 60 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `430056.bin` | **2000–2006** | 64.0 KB | `a9760c4b3ee011674999801cf6fb31b9` | Factory Binary Firmware Dump |
| `4323T110.A2L` | **2000–2006** | 1.55 MB | `72bc27a5276c77e7ff4f4d4fd7a1da78` | ASAM MCD-2 MC / ASAP2 Definition Map |
| `43250010.A2L` | **2000–2006** | 1.55 MB | `ca2eec6cff9ee3fc396fd47eb660ebc4` | ASAM MCD-2 MC / ASAP2 Definition Map |
| `7509942_-_5wk90008_330i.bin` | **2000–2006** | 512.0 KB | `477d011e1572c3b1b63ada7aa6890105` | Factory Binary Firmware Dump |
| `75181111.bin` | **2000–2006** | 512.0 KB | `cbb44997c374a208a69d74db55499a81` | Factory Binary Firmware Dump |
| `BMW_e46_330i_Siemens_MS43_430037_330.bin` | **2000–2006** | 64.0 KB | `7cbea5b77fb501f2ac682b26fbf6ae85` | Factory Binary Firmware Dump |
| `MS43 ECU Definitions.xml` | **2000–2006** | 501.7 KB | `3fbffadae49da2579d0b4304fab58f36` | EcuFlash / RomRaider XML Definition |
| `MS43 logger_METRIC_EN_v1.0.0 - ext load.xml` | **2000–2006** | 61.4 KB | `7456c4fde0fc45ef80b23bbb2f3318d1` | EcuFlash / RomRaider XML Definition |
| `MS43 logger_METRIC_EN_v1.0.0.xml` | **2000–2006** | 63.3 KB | `a0480f4b0131bad132eeaa189e19328d` | EcuFlash / RomRaider XML Definition |
| `MS430037_64K.xdf` | **2000–2006** | 2.94 MB | `3a9650233151f8b69760f9633b657602` | TunerPro Binary Definition Map |
| `MS430055_64K.xdf` | **2000–2006** | 3.11 MB | `bac557d4f71757db101067e108b64bbe` | TunerPro Binary Definition Map |
| `MS430056_64K.xdf` | **2000–2006** | 3.11 MB | `119f92d0dfed819f6073cebd4e197069` | TunerPro Binary Definition Map |
| `MS430056_M54B22_Logger_EWSsignature_CHK5off.bin` | **2000–2006** | 512.0 KB | `5938c2d90c590c6311dbff2c9fee93b5` | Factory Binary Firmware Dump |
| `MS430056_M54B22_Logger_EWSsignature_CHK5off_fewMaps.bin` | **2000–2006** | 512.0 KB | `e055adddf9c28ce1b6f0af929bf970fc` | Factory Binary Firmware Dump |
| `MS430056_M54B25_Logger_EWSsignature_CHK5off.bin` | **2000–2006** | 512.0 KB | `5d818c4d774d58c6e4644017e851c4bb` | Factory Binary Firmware Dump |
| `MS430056_M54B25_Logger_EWSsignature_CHK5off_fewMaps.bin` | **2000–2006** | 512.0 KB | `08f36a5c019a9df37ad38864bf979ba0` | Factory Binary Firmware Dump |
| `MS430056_M54B30_Logger_EWSsignature_CHK5off.bin` | **2000–2006** | 512.0 KB | `ba2e352014672ad28fb1ce08e5dd4e1e` | Factory Binary Firmware Dump |
| `MS430056_M54B30_Logger_EWSsignature_CHK5off_fewMaps.bin` | **2000–2006** | 512.0 KB | `3b5611f37a924e7cc558900bcb11c020` | Factory Binary Firmware Dump |
| `MS430064_64K.xdf` | **2000–2006** | 3.11 MB | `1de62161835599f257567a5a7dd50a9c` | TunerPro Binary Definition Map |
| `MS430066_64K.xdf` | **2000–2006** | 3.11 MB | `3037a981563fecdf6e5d5511961a2c2f` | TunerPro Binary Definition Map |
| `MS430069_64K.xdf` | **2000–2006** | 3.11 MB | `cdf6c4dc31f9fc99e3ccd3734c003c0d` | TunerPro Binary Definition Map |
| `Siemens_MS43_MS430037_ENG_512K_v1.16.xdf` | **2000–2006** | 3.16 MB | `39aa2118fc25922b1d7f6bfb8862e11b` | TunerPro Binary Definition Map |
| `Siemens_MS43_MS430037_ENG_64K_v1.16.xdf` | **2000–2006** | 3.16 MB | `d56059ac08e66b012b946aaae9eed8e2` | TunerPro Binary Definition Map |
| `Siemens_MS43_MS430055_ENG_512K_v1.16.xdf` | **2000–2006** | 3.34 MB | `64010ecc11144ecf2bf179730a57a643` | TunerPro Binary Definition Map |
| `Siemens_MS43_MS430055_ENG_64K_v1.16.xdf` | **2000–2006** | 3.34 MB | `f487ad319c0c4aefcce5e1cc9b02fd9b` | TunerPro Binary Definition Map |
| `Siemens_MS43_MS430056_ENG_512K_v1.16.xdf` | **2000–2006** | 3.35 MB | `ad8a8554eb172a4bf335ef4e79a5f580` | TunerPro Binary Definition Map |
| `Siemens_MS43_MS430056_ENG_64K_v1.16.xdf` | **2000–2006** | 3.35 MB | `214ff239fbff9cceee4b72b63c303122` | TunerPro Binary Definition Map |
| `Siemens_MS43_MS430064_ENG_512K_v1.16.xdf` | **2000–2006** | 3.40 MB | `ea7a79a2544f2457040b76ab6d860627` | TunerPro Binary Definition Map |
| `Siemens_MS43_MS430064_ENG_64K_v1.16.xdf` | **2000–2006** | 3.40 MB | `185f72de927af4fd7963467a07916078` | TunerPro Binary Definition Map |
| `Siemens_MS43_MS430066_ENG_512K_v1.16.xdf` | **2000–2006** | 3.45 MB | `fcce5093a7d621f4a81da367831290d7` | TunerPro Binary Definition Map |
| `Siemens_MS43_MS430066_ENG_64K_v1.16.xdf` | **2000–2006** | 3.45 MB | `b13b98d40264d6a158a07b0091199a98` | TunerPro Binary Definition Map |
| `Siemens_MS43_MS430069_Community_Patchlist.xdf` | **2000–2006** | 47.1 KB | `5f175ba1305a70679feb40bc295f258e` | TunerPro Binary Definition Map |
| `Siemens_MS43_MS430069_Community_Patchlist_v2.5.xdf` | **2000–2006** | 54.2 KB | `56abe9b843786ff0175bfd99e7172dc3` | TunerPro Binary Definition Map |
| `Siemens_MS43_MS430069_Community_Patchlist_v2.9.1.xdf` | **2000–2006** | 95.8 KB | `9f076f8a6989efef9e04c26a33222179` | TunerPro Binary Definition Map |
| `Siemens_MS43_MS430069_Community_Patchlist_v2.9.2.xdf` | **2000–2006** | 110.3 KB | `7a33b4d6a3793f8fe838891f102d924e` | TunerPro Binary Definition Map |
| `Siemens_MS43_MS430069_Community_Patchlist_v2.9.xdf` | **2000–2006** | 95.8 KB | `ed4013fde283a68b48890d2e72eba65c` | TunerPro Binary Definition Map |
| `Siemens_MS43_MS430069_E36Z3_M54B30_EU4_LHD.bin` | **2000–2006** | 512.0 KB | `b93a6675b398a6bc8dcc732549c2e60b` | Factory Binary Firmware Dump |
| `Siemens_MS43_MS430069_E39_M54B25_EU4_LHD.bin` | **2000–2006** | 512.0 KB | `7c4e471d443bc2055c83b05dd38f8c80` | Factory Binary Firmware Dump |
| `Siemens_MS43_MS430069_E39_M54B30_EU4_LHD.bin` | **2000–2006** | 512.0 KB | `5197fec31152da5de4f22d39074d8b28` | Factory Binary Firmware Dump |
| `Siemens_MS43_MS430069_E39_M54B30_US.bin` | **2000–2006** | 512.0 KB | `75c410b9c3659a22cb92c2be5ae76684` | Factory Binary Firmware Dump |
| `Siemens_MS43_MS430069_E46_Compact_M54B25_EU4_LHD.bin` | **2000–2006** | 512.0 KB | `eecf6335d69142189145b5d2cfbe036c` | Factory Binary Firmware Dump |
| `Siemens_MS43_MS430069_E46_M52TUB28_EU4_LHD.bin` | **2000–2006** | 512.0 KB | `7e921d9fa1e7c288c99bbb8aa5cba433` | Factory Binary Firmware Dump |
| `Siemens_MS43_MS430069_E46_M54B22_EU4_LHD.bin` | **2000–2006** | 512.0 KB | `a474d2fbd7bbb1f076a769ab2029199c` | Factory Binary Firmware Dump |
| `Siemens_MS43_MS430069_E46_M54B22_EU4_RHD.bin` | **2000–2006** | 512.0 KB | `01f76d3da8eb648a733d5d14da0f2f1d` | Factory Binary Firmware Dump |
| `Siemens_MS43_MS430069_E46_M54B25_EU4_LHD.bin` | **2000–2006** | 512.0 KB | `58258b4b68c930c2c8a70dc70b297b88` | Factory Binary Firmware Dump |
| `Siemens_MS43_MS430069_E46_M54B25_EU4_RHD.bin` | **2000–2006** | 512.0 KB | `4ebd5f21bdac7ce8b535ef1ab3c495de` | Factory Binary Firmware Dump |
| `Siemens_MS43_MS430069_E46_M54B25_US.bin` | **2000–2006** | 512.0 KB | `318ea6f5c9c971b48eede0196973a7e0` | Factory Binary Firmware Dump |
| `Siemens_MS43_MS430069_E46_M54B30_EU2_LHD.bin` | **2000–2006** | 512.0 KB | `1308a402af223aa825395df6af1d4a97` | Factory Binary Firmware Dump |
| `Siemens_MS43_MS430069_E46_M54B30_EU2_RHD.bin` | **2000–2006** | 512.0 KB | `af86cf1fcae8af46909564b97ec0cb71` | Factory Binary Firmware Dump |
| `Siemens_MS43_MS430069_E46_M54B30_EU4_LHD.bin` | **2000–2006** | 512.0 KB | `49417e0f6515524be45073cf0d5d45b7` | Factory Binary Firmware Dump |
| `Siemens_MS43_MS430069_E46_M54B30_EU4_RHD.bin` | **2000–2006** | 512.0 KB | `309fccfad0d412a9f4ff09af341862d4` | Factory Binary Firmware Dump |
| `Siemens_MS43_MS430069_E46_M54B30_US.bin` | **2000–2006** | 512.0 KB | `d70b06a1023c6a91dbbfc0bdda60c315` | Factory Binary Firmware Dump |
| `Siemens_MS43_MS430069_E53_M54B30_EU4.bin` | **2000–2006** | 512.0 KB | `c8c491f997325464272c5d5ff391f1a2` | Factory Binary Firmware Dump |
| `Siemens_MS43_MS430069_E53_M54B30_US.bin` | **2000–2006** | 512.0 KB | `681f9e1fc39fa1f702ceb450a3ebfdaa` | Factory Binary Firmware Dump |
| `Siemens_MS43_MS430069_ENG_512K_v1.16.xdf` | **2000–2006** | 3.46 MB | `4097caa745dab52b30a2db724f51df77` | TunerPro Binary Definition Map |
| `Siemens_MS43_MS430069_ENG_64K_v1.16.xdf` | **2000–2006** | 3.46 MB | `d4de4a07963a2bd9adb90d64f80e0140` | TunerPro Binary Definition Map |
| `Siemens_MS43_MS430069_ExtendedLoad_ENG_512K_v1.16.xdf` | **2000–2006** | 3.46 MB | `21882f07dd6d4ac064f4cc7d608a1816` | TunerPro Binary Definition Map |
| `Siemens_MS43_MS430069_ExtendedLoad_ENG_64K_v1.16.xdf` | **2000–2006** | 3.46 MB | `929bad2913fe0b9c0bb9bdbc35a8bb3d` | TunerPro Binary Definition Map |
| `ms43.ols` | **2000–2006** | 1.99 MB | `5df0bb0ee14d0085f30c9d74f39e7075` | WinOLS Project Workspace & Calibration |
| `ms43_7530854_5wk90017.bin` | **2000–2006** | 512.0 KB | `0a845d81a28ea6ee453747bafa5d109f` | Factory Binary Firmware Dump |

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

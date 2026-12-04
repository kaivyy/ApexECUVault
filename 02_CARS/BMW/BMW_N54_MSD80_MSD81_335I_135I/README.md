# BMW N54 MSD80 MSD81 335I 135I - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: BMW N54 MSD80 MSD81 335I 135I
- **Directory Path**: `02_CARS/BMW/BMW_N54_MSD80_MSD81_335I_135I`
- **Model Year Coverage**: 2006–2013
- **Total Calibration Assets**: 78 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `37EIRD05.hex` | **2006–2013** | 616.1 KB | `124467ff87d4d379433fa8be66c2f884` | Intel HEX Calibration Firmware |
| `37EIRD05.s19` | **2006–2013** | 640.0 KB | `24165d390313c95ebc13228f0b3bd242` | Motorola S-Record Firmware (.s19) |
| `37IIAFAA.s19` | **2006–2013** | 716.8 KB | `0623f7e7e514ded1157d6cec18665c27` | Motorola S-Record Firmware (.s19) |
| `37IIAGAA.s19` | **2006–2013** | 716.8 KB | `8f0036a12460c8683bdf18f67b88b0bd` | Motorola S-Record Firmware (.s19) |
| `37IIAKAA.s19` | **2006–2013** | 716.8 KB | `3e78fcb7a39ff78e763f6a0d9ac82e94` | Motorola S-Record Firmware (.s19) |
| `37IIALAA.s19` | **2006–2013** | 716.8 KB | `cb4e50c1ace0471d8dfa76562a4dad85` | Motorola S-Record Firmware (.s19) |
| `37IIAMAA.s19` | **2006–2013** | 716.8 KB | `3d07d77daa02d2464f2349abd828b351` | Motorola S-Record Firmware (.s19) |
| `37IIANAA.s19` | **2006–2013** | 716.8 KB | `66e52d14afe81b454da1cc68802b6f69` | Motorola S-Record Firmware (.s19) |
| `568313_D.org.bin` | **2006–2013** | 249.8 KB | `1247ec230b65acc7afa396af3b3f7253` | Factory Binary Firmware Dump |
| `568317_D.org.bin` | **2006–2013** | 249.8 KB | `c53dc9ded4094ca6e0cc230803d02230` | Factory Binary Firmware Dump |
| `568319_D.org.bin` | **2006–2013** | 249.8 KB | `6c871dc5f94e586f7b018b2c6fe06e21` | Factory Binary Firmware Dump |
| `568863_D.org.bin` | **2006–2013** | 249.8 KB | `1e6625d504c43d1caf405653ed272c21` | Factory Binary Firmware Dump |
| `568865_D.org.bin` | **2006–2013** | 249.8 KB | `3655bd621a48a8b03fcab6989ac30771` | Factory Binary Firmware Dump |
| `568867_D.org.bin` | **2006–2013** | 249.8 KB | `d8764ed4cf1dd92a2c117eec99ccd608` | Factory Binary Firmware Dump |
| `568869_D.org.bin` | **2006–2013** | 249.8 KB | `6298a624636ef707e13254c0e077e45f` | Factory Binary Firmware Dump |
| `571553_D.org.bin` | **2006–2013** | 249.8 KB | `e957f09f5cfd3f81a4259381337ecc2f` | Factory Binary Firmware Dump |
| `571555_D.org.bin` | **2006–2013** | 249.8 KB | `886ce63033d2b0d25877ed11e8e8daf0` | Factory Binary Firmware Dump |
| `571557_D.org.bin` | **2006–2013** | 249.8 KB | `0de7c18372b1743e217037516ce10ad2` | Factory Binary Firmware Dump |
| `571559_D.org.bin` | **2006–2013** | 249.8 KB | `bad5db5f7fbdf82022d389fd4bc6d6ae` | Factory Binary Firmware Dump |
| `571561_D.org.bin` | **2006–2013** | 249.8 KB | `f018b92abb57eac79f69e0878def4b6e` | Factory Binary Firmware Dump |
| `571563_D.org.bin` | **2006–2013** | 249.8 KB | `39c1aa6e387d7fb854c94aca12eba0be` | Factory Binary Firmware Dump |
| `571565_D.org.bin` | **2006–2013** | 249.8 KB | `f172be97c32b536710bdec0e049d63b2` | Factory Binary Firmware Dump |
| `571567_D.org.bin` | **2006–2013** | 249.8 KB | `b70742d272ca49e6728504bf80fc0e71` | Factory Binary Firmware Dump |
| `571569_D.org.bin` | **2006–2013** | 249.8 KB | `15a3640a638d485c4e2d0c41d835ab18` | Factory Binary Firmware Dump |
| `571571_D.org.bin` | **2006–2013** | 249.8 KB | `948f65873edb407884fa8ba45dc2f6b8` | Factory Binary Firmware Dump |
| `571573_D.org.bin` | **2006–2013** | 249.8 KB | `b5612084cd41a6746476ec7042284f52` | Factory Binary Firmware Dump |
| `571575_D.org.bin` | **2006–2013** | 249.8 KB | `b5d830256e06a8c47e6b473b964f003d` | Factory Binary Firmware Dump |
| `571577_D.org.bin` | **2006–2013** | 249.8 KB | `cc21f3e93066a54e884b46b48ff0ec3e` | Factory Binary Firmware Dump |
| `571579_D.org.bin` | **2006–2013** | 249.8 KB | `2d2af3fdb9d489f038d3c9445e734498` | Factory Binary Firmware Dump |
| `571581_D.org.bin` | **2006–2013** | 249.8 KB | `6ed8e8ca26b3a157585149faf6ed69aa` | Factory Binary Firmware Dump |
| `791I200S.a2l` | **2006–2013** | 25.42 MB | `d06c55a3280e269ae8734fc8aed004fc` | ASAM MCD-2 MC / ASAP2 Definition Map |
| `80B37E0E.a2l` | **2006–2013** | 18.51 MB | `55ee25fd2841ba389f9bae9983b0e18f` | ASAM MCD-2 MC / ASAP2 Definition Map |
| `80B37E0E.s19` | **2006–2013** | 5.60 MB | `2e2d4702125bf259eb8a9af66d5b857f` | Motorola S-Record Firmware (.s19) |
| `80B37I0E.a2l` | **2006–2013** | 18.50 MB | `be4c6f3c3c8568f26967526f4cf03d7c` | ASAM MCD-2 MC / ASAP2 Definition Map |
| `98G0B.xdf` | **2006–2013** | 550.7 KB | `6d934a28507cc5e06caea7629122c978` | TunerPro Binary Definition Map |
| `9E60B.xdf` | **2006–2013** | 508.6 KB | `32acaf5a1702393dfc55015cafdb301a` | TunerPro Binary Definition Map |
| `BMW_E90-E91, DAM_335i Turbo___5E62_.ols` | **2006–2013** | 6.02 MB | `51c13a93c68bc18cc8b47a5e668aab3e` | WinOLS Project Workspace & Calibration |
| `BMW_E93_325i_MSD80_07595235_07565856.ori` | **2006–2013** | 2.00 MB | `6d82c08dbac72d49780635e1f93afab0` | Factory Original Firmware Dump (.ori) |
| `BMW_X6_225KW_HW07593493_41080.ori` | **2006–2013** | 2.00 MB | `46b04d5edf353564bae15667f2275068` | Factory Original Firmware Dump (.ori) |
| `I200S5X0_791I200S.s19` | **2006–2013** | 716.8 KB | `e815104038e38b83766a21341430f675` | Motorola S-Record Firmware (.s19) |
| `I8A0S (Standard Units) - Flex Fuel.xdf` | **2006–2013** | 706.0 KB | `e8372b81e9868c700b7b8afd607c5647` | TunerPro Binary Definition Map |
| `I8A0S (Standard Units).xdf` | **2006–2013** | 676.3 KB | `6aee9c6ad364d8d6d4f3ca6af0d86ae6` | TunerPro Binary Definition Map |
| `I8A0S Custom.xdf` | **2006–2013** | 1.04 MB | `b94b48a76da0171f0337a481a922f57f` | TunerPro Binary Definition Map |
| `I8A0S Legacy Custom.xdf` | **2006–2013** | 785.8 KB | `0dbab1e26ac52e94396559beb22c8441` | TunerPro Binary Definition Map |
| `I8A0S.xdf` | **2006–2013** | 1.06 MB | `fe61acf4f2f17fc29c0a6958ed7bba38` | TunerPro Binary Definition Map |
| `I8A0S_Legacy.xdf` | **2006–2013** | 674.8 KB | `824388ff095dbd1a4175a5a138605327` | TunerPro Binary Definition Map |
| `I8A0S_Legacy__sostisoft-defs.xdf` | **2006–2013** | 656.6 KB | `d25feb017180e475353aa888ce1c9ac5` | TunerPro Binary Definition Map |
| `I8A0S_MapSwitchBase.bin` | **2006–2013** | 2.00 MB | `8a86b378007d508f7e6aef99199c0787` | Factory Binary Firmware Dump |
| `I8A0S__sostisoft-defs.xdf` | **2006–2013** | 1.03 MB | `d94627914279e0b1ec3a5aae6e4f84ff` | TunerPro Binary Definition Map |
| `I8A0S_original.bin` | **2006–2013** | 2.00 MB | `b13d862b98e7ab3a9db9630287ca8f89` | Factory Binary Firmware Dump |
| `IJE0S (Standard Units) - Flex Fuel.xdf` | **2006–2013** | 718.8 KB | `ce1514a807ec11cbc8f99e07c9b2ecc0` | TunerPro Binary Definition Map |
| `IJE0S (Standard Units).xdf` | **2006–2013** | 338.0 KB | `c150df04ad078ae63aaf22bec30e1565` | TunerPro Binary Definition Map |
| `IJE0S.xdf` | **2006–2013** | 1.07 MB | `b60c3320fb71f2cdbcc799254f147c9c` | TunerPro Binary Definition Map |
| `IJE0S_Legacy.xdf` | **2006–2013** | 732.7 KB | `313401cf2e1166f02ff32ff6b75efe63` | TunerPro Binary Definition Map |
| `IJE0S_Legacy__sostisoft-defs.xdf` | **2006–2013** | 712.9 KB | `bbba0a8c422d167bad92f4d70ace4c73` | TunerPro Binary Definition Map |
| `IJE0S_MapSwitchBase.bin` | **2006–2013** | 2.00 MB | `814231afd91ba2f09881d63be02d42f8` | Factory Binary Firmware Dump |
| `IJE0S__sostisoft-defs.xdf` | **2006–2013** | 1.04 MB | `3aed17e268c99d86d186cd45c447e396` | TunerPro Binary Definition Map |
| `IJE0S_original.bin` | **2006–2013** | 2.00 MB | `0ece9d8f4e611dfea47c74862e5ce273` | Factory Binary Firmware Dump |
| `IKM0S (Standard Units) - Flex Fuel.xdf` | **2006–2013** | 712.9 KB | `ea4380a5f36551ec8f01a9cfb29b43b9` | TunerPro Binary Definition Map |
| `IKM0S (Standard Units).xdf` | **2006–2013** | 691.6 KB | `72fb5319f29d57a3b2493dfb8a1ab4eb` | TunerPro Binary Definition Map |
| `IKM0S.xdf` | **2006–2013** | 1.04 MB | `cc4f9f2c99c35d1e30f7b2235ec7c539` | TunerPro Binary Definition Map |
| `IKM0S_Legacy.xdf` | **2006–2013** | 695.1 KB | `a5442dd4d1093777fa5751417bc8ac75` | TunerPro Binary Definition Map |
| `IKM0S_Legacy__sostisoft-defs.xdf` | **2006–2013** | 676.2 KB | `2ad7dde65aee1b4ac14d4f152c9d908f` | TunerPro Binary Definition Map |
| `IKM0S_MapSwitchBase.bin` | **2006–2013** | 2.00 MB | `dcea457d33a487d7ca4c20abbd4bf8b3` | Factory Binary Firmware Dump |
| `IKM0S__sostisoft-defs.xdf` | **2006–2013** | 1.01 MB | `dc283f749751dc293a3e11630554f603` | TunerPro Binary Definition Map |
| `IKM0S_original.bin` | **2006–2013** | 2.00 MB | `83e0137005894071e935178d5cca44c0` | Factory Binary Firmware Dump |
| `INA0S (Standard Units) - Flex Fuel.xdf` | **2006–2013** | 706.8 KB | `348dec20f0486855cf060c23eed9e2a9` | TunerPro Binary Definition Map |
| `INA0S (Standard Units).xdf` | **2006–2013** | 685.3 KB | `03995ca83fa1b71c6d706d8b0ee013e3` | TunerPro Binary Definition Map |
| `INA0S.xdf` | **2006–2013** | 1.05 MB | `7d38bd739c8fac807d960708afaee9b6` | TunerPro Binary Definition Map |
| `INA0S_Legacy.xdf` | **2006–2013** | 718.1 KB | `ee528627452b0fd78dc4d31ed283ee90` | TunerPro Binary Definition Map |
| `INA0S_Legacy__sostisoft-defs.xdf` | **2006–2013** | 698.6 KB | `a8c0b2572ad06adeea0d9e88a2d13b6e` | TunerPro Binary Definition Map |
| `INA0S_MapSwitchBase.bin` | **2006–2013** | 2.00 MB | `c2ffb0415b9d01a3d0c321db5bb9738c` | Factory Binary Firmware Dump |
| `INA0S__sostisoft-defs.xdf` | **2006–2013** | 1.02 MB | `aa502092498ea3bbd42f75a99f544055` | TunerPro Binary Definition Map |
| `INA0S_original.bin` | **2006–2013** | 2.00 MB | `09c7e7fad5ac497358ba1a85a24141c7` | Factory Binary Firmware Dump |
| `MHD_ECA_v1.0.1.hex` | **2006–2013** | 14.3 KB | `4f0c7882ad549044e5ae74a2677da6d1` | Intel HEX Calibration Firmware |
| `MSD 85 335I DAMOS.ols` | **2006–2013** | 6.20 MB | `a878f64c9f70701f83ee39fe37a396de` | WinOLS Project Workspace & Calibration |
| `MSD80.bin` | **2006–2013** | 2.00 MB | `f8bfb226f4df5994808fe1d548762b08` | Factory Binary Firmware Dump |
| `WinOLS_1008.bin` | **2006–2013** | 512.0 KB | `c0ee9869a128e7be13eb60bd770429f5` | Factory Binary Firmware Dump |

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

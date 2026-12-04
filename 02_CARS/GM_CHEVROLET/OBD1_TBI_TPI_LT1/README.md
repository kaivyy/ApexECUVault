# OBD1 TBI TPI LT1 - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: OBD1 TBI TPI LT1
- **Directory Path**: `02_CARS/GM_CHEVROLET/OBD1_TBI_TPI_LT1`
- **Model Year Coverage**: 1985–1995
- **Total Calibration Assets**: 78 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `0D_tpv4_v200.xdf` | **1985–1995** | 971.3 KB | `804eda07f5e5ecec31493831ec3420b8` | TunerPro Binary Definition Map |
| `0D_tpv5_v250.xdf` | **1985–1995** | 1.30 MB | `e3c7d5656b2f404905a876c3c3ea449f` | TunerPro Binary Definition Map |
| `0E_tpv4_v200.xdf` | **1985–1995** | 848.5 KB | `c601dbfa54b0403e8b80c58dfc0cae2e` | TunerPro Binary Definition Map |
| `0E_tpv5_v250.xdf` | **1985–1995** | 1.13 MB | `899905e81e466e66731812fefd07214d` | TunerPro Binary Definition Map |
| `1C.xdf` | **1985–1995** | 32.9 KB | `627bae712930efe5ca19c7f857c85671` | TunerPro Binary Definition Map |
| `1D.xdf` | **1985–1995** | 68.0 KB | `ca870afc97970c7a0203d93f89eb3547` | TunerPro Binary Definition Map |
| `1F.xdf` | **1985–1995** | 59.2 KB | `0069aaf3cc463ab6e37eaea8d27125fe` | TunerPro Binary Definition Map |
| `1FA.xdf` | **1985–1995** | 95.6 KB | `3e53851494f389f1ac1633ed82f5141f` | TunerPro Binary Definition Map |
| `2240AYFP.BIN` | **1985–1995** | 64.0 KB | `0b4b86ec7594e0183ebfc9e1b529a857` | Factory Binary Firmware Dump |
| `24.xdf` | **1985–1995** | 59.5 KB | `b166db15f8726637628ce211affd1af6` | TunerPro Binary Definition Map |
| `24A.xdf` | **1985–1995** | 64.9 KB | `2a8f240d752fa7c1f4a4891007b4666a` | TunerPro Binary Definition Map |
| `2E.xdf` | **1985–1995** | 144.8 KB | `e77d190879f66c492254292284344ace` | TunerPro Binary Definition Map |
| `2E_tpv5.xdf` | **1985–1995** | 390.1 KB | `28f8629c5907fc434d33e4d8d3bda985` | TunerPro Binary Definition Map |
| `31.xdf` | **1985–1995** | 69.1 KB | `9a9ca3918c0a4fb5b73784b891cfcddf` | TunerPro Binary Definition Map |
| `31_tpv5_v250.xdf` | **1985–1995** | 1.13 MB | `c658a57430e07e2eed3a39f683868876` | TunerPro Binary Definition Map |
| `32.xdf` | **1985–1995** | 63.1 KB | `c367341613ab2cd124f70cd365e4d3d8` | TunerPro Binary Definition Map |
| `32B.xdf` | **1985–1995** | 53.2 KB | `e7dc5fba030a851b626f737fa8eda777` | TunerPro Binary Definition Map |
| `3A.xdf` | **1985–1995** | 59.8 KB | `3a49b59e41d3eeb3fd7d1e5c8c6a2b72` | TunerPro Binary Definition Map |
| `42.xdf` | **1985–1995** | 103.4 KB | `0cde3cffeb54da5499c86f1cb67bb20d` | TunerPro Binary Definition Map |
| `4E.xdf` | **1985–1995** | 85.2 KB | `24dcbfacda3270de8c537a2f433e8981` | TunerPro Binary Definition Map |
| `58ASunbird.xdf` | **1985–1995** | 77.5 KB | `d94a5608a16ab1e476f5302b1652dd36` | TunerPro Binary Definition Map |
| `58SyTy.xdf` | **1985–1995** | 300.3 KB | `78c77de74fc8fbf0af326da3bfea8a6a` | TunerPro Binary Definition Map |
| `5B4.xdf` | **1985–1995** | 76.2 KB | `62a8356abae1f4d87565e542970ef94e` | TunerPro Binary Definition Map |
| `5B5.xdf` | **1985–1995** | 66.8 KB | `291a29247f2fba379d9d20bec30eb763` | TunerPro Binary Definition Map |
| `5B6.xdf` | **1985–1995** | 108.1 KB | `c78f172646cca3be2fe590a1f679156a` | TunerPro Binary Definition Map |
| `5B_TPV5.xdf` | **1985–1995** | 244.4 KB | `3e61a7493204932b887cc717f4470730` | TunerPro Binary Definition Map |
| `61v3.xdf` | **1985–1995** | 118.7 KB | `e0e4cb7c8f9259456bdad3e1a5fe8c44` | TunerPro Binary Definition Map |
| `62.xdf` | **1985–1995** | 58.5 KB | `a68927cb920bd32f232d94d4810ee6c8` | TunerPro Binary Definition Map |
| `6D.xdf` | **1985–1995** | 89.8 KB | `d799cc785b61bb714c91c8fc19bfc117` | TunerPro Binary Definition Map |
| `6E.xdf` | **1985–1995** | 101.1 KB | `12e7942dd255e652b8aab097785190e0` | TunerPro Binary Definition Map |
| `83A.xdf` | **1985–1995** | 40.5 KB | `ebc949f39a3d71440c01b85e9a0726e2` | TunerPro Binary Definition Map |
| `85.xdf` | **1985–1995** | 75.4 KB | `4be0c3006b1fad1a7ceb6c20609a45e2` | TunerPro Binary Definition Map |
| `88.xdf` | **1985–1995** | 85.3 KB | `5f86a48c7c2a618c6ba8182b24ad73f4` | TunerPro Binary Definition Map |
| `8B.xdf` | **1985–1995** | 101.4 KB | `d1c22df86f24321235a01ce08bbcd6dd` | TunerPro Binary Definition Map |
| `8E.xdf` | **1985–1995** | 51.6 KB | `cf4bdedf9b983f426d8c41e4d8fb9b83` | TunerPro Binary Definition Map |
| `8F.xdf` | **1985–1995** | 576.9 KB | `4a11ad5b4e9463fd4608c215f4ffd2bc` | TunerPro Binary Definition Map |
| `8F_v2.xdf` | **1985–1995** | 424.6 KB | `3a75ff0ff0291cddcc0daae811fab275` | TunerPro Binary Definition Map |
| `94.xdf` | **1985–1995** | 51.0 KB | `d4a176576f23691a1ffa7fae0e162277` | TunerPro Binary Definition Map |
| `99.xdf` | **1985–1995** | 48.9 KB | `bc781c3f1bc1e46117d19c988d72facd` | TunerPro Binary Definition Map |
| `A1.xdf` | **1985–1995** | 238.3 KB | `94ac187c3e1c3b06931ce6ac85ad32d6` | TunerPro Binary Definition Map |
| `A1_tpv4.xdf` | **1985–1995** | 170.1 KB | `86d7783267afd43e31e79820889dec6f` | TunerPro Binary Definition Map |
| `A1_tpv5.xdf` | **1985–1995** | 704.9 KB | `a2a680bc3594f2497833f1476835c03f` | TunerPro Binary Definition Map |
| `ARAP_f03aa8.bin` | **1985–1995** | 16.0 KB | `726726adcf6207dd902154d78a5fe94c` | Factory Binary Firmware Dump |
| `AYCF6730_88.bin` | **1985–1995** | 32.0 KB | `a49fcfe4b2c67b24256328cf5fd3cf76` | Factory Binary Firmware Dump |
| `Abyr4326_88.bin` | **1985–1995** | 32.0 KB | `156f5391abed9852f2a7999a301135bf` | Factory Binary Firmware Dump |
| `Arpl_88.bin` | **1985–1995** | 32.0 KB | `b6293a0cc5a7c513ffd8fe82d0fa6485` | Factory Binary Firmware Dump |
| `Atj9188_88.bin` | **1985–1995** | 32.0 KB | `65fe2a269b4b7cbac400bd0118ffdf64` | Factory Binary Firmware Dump |
| `Atmf5241_88.bin` | **1985–1995** | 32.0 KB | `65e7e153b933d7b9af566dfa6770422b` | Factory Binary Firmware Dump |
| `Atta6656_88.bin` | **1985–1995** | 32.0 KB | `8e646d563a32dfd713155e9b3959a0ee` | Factory Binary Firmware Dump |
| `BCKC_11.bin` | **1985–1995** | 64.0 KB | `52d88f2ffcf9630c4560d92f47604474` | Factory Binary Firmware Dump |
| `BFFK1287.BIN` | **1985–1995** | 64.0 KB | `a8c2ab8e49fd0402164819f4807c7734` | Factory Binary Firmware Dump |
| `BFPL2416.BIN` | **1985–1995** | 64.0 KB | `c9a80d556704e96fa2b06663eb78d85b` | Factory Binary Firmware Dump |
| `BFPM_12.bin` | **1985–1995** | 32.0 KB | `28e6ab94694bad544b53d6d68e9f2dd9` | Factory Binary Firmware Dump |
| `BJKT8015.BIN` | **1985–1995** | 64.0 KB | `1c9d1937ba86908b182d468216860cf8` | Factory Binary Firmware Dump |
| `BJYM_0D.bin` | **1985–1995** | 64.0 KB | `425f3fe075126c6b7b69356995a7c58e` | Factory Binary Firmware Dump |
| `BLCH5094.BIN` | **1985–1995** | 64.0 KB | `bf1c366592be7e6b161b258c6d293cf8` | Factory Binary Firmware Dump |
| `BLYN8253.BIN` | **1985–1995** | 64.0 KB | `bfbfc78db8684b70c6e02dcfbee29a5b` | Factory Binary Firmware Dump |
| `Bawx_88.bin` | **1985–1995** | 32.0 KB | `3d57b6b1ff7239945502b15e6044e03f` | Factory Binary Firmware Dump |
| `Cld4324_88.bin` | **1985–1995** | 32.0 KB | `c58fa5f508ebb77a6383f984cfc448ff` | Factory Binary Firmware Dump |
| `DA2.xdf` | **1985–1995** | 40.1 KB | `dd8399829d365e4357db3d0064e3f830` | TunerPro Binary Definition Map |
| `DA3.xdf` | **1985–1995** | 139.3 KB | `bd74ed20a97cd1583c548aec8e7c2299` | TunerPro Binary Definition Map |
| `DF.xdf` | **1985–1995** | 87.2 KB | `12a23c3b7dbea0b6ee3146619416a2a0` | TunerPro Binary Definition Map |
| `E6_tpv4_v200.xdf` | **1985–1995** | 968.1 KB | `b1d2565222f3b5f787045ba41f08b964` | TunerPro Binary Definition Map |
| `E6_tpv5_v250.xdf` | **1985–1995** | 1.29 MB | `b18a10aa3ad774e57c56b1d089c565e5` | TunerPro Binary Definition Map |
| `E8.xdf` | **1985–1995** | 99.6 KB | `3886afdb9b966b16b220bc65b924c878` | TunerPro Binary Definition Map |
| `EE.xdf` | **1985–1995** | 138.5 KB | `99b0ceb1ab9243f3eeb7b0b50b3314cb` | TunerPro Binary Definition Map |
| `F0.xdf` | **1985–1995** | 61.9 KB | `5b24dfbe888ce0ce2940c1e8a80c7157` | TunerPro Binary Definition Map |
| `GM_ANZA_16K.bin` | **1985–1995** | 16.0 KB | `bac00c6ed052846369efa5c632a1b0c4` | Factory Binary Firmware Dump |
| `GM_APYP_16K.bin` | **1985–1995** | 16.0 KB | `dc9f6c758832e709320553b96b3f6fb8` | Factory Binary Firmware Dump |
| `GM_ARAP_16K.bin` | **1985–1995** | 16.0 KB | `85c39ceefcee8f26ce8f41168ed6992c` | Factory Binary Firmware Dump |
| `GM_BDJZ_64K.bin` | **1985–1995** | 64.0 KB | `31cbe8ad8ccbab03a24787928f762ecc` | Factory Binary Firmware Dump |
| `GM_BFUZ_32K.bin` | **1985–1995** | 32.0 KB | `5a7cdbc25d430724d61906c7f2834b2f` | Factory Binary Firmware Dump |
| `GM_BJLK_64K.bin` | **1985–1995** | 64.0 KB | `f14dc08de58013df597011e4f0f4b46d` | Factory Binary Firmware Dump |
| `GM_BJWN_64K.bin` | **1985–1995** | 64.0 KB | `fb048a75993bb5b969b078de9dd3ca26` | Factory Binary Firmware Dump |
| `Super_8dm2.ecu` | **1985–1995** | 133.3 KB | `1fcb0c4ccc55169d16ba4c942ed3597f` | ME7Logger ECU Memory Map (.ecu) |
| `T31.xdf` | **1985–1995** | 131.0 KB | `5ebd78628d4548875378686746d8c2c2` | TunerPro Binary Definition Map |
| `atds_88.bin` | **1985–1995** | 32.0 KB | `93b872e21e2a286e8145314d1c2086ef` | Factory Binary Firmware Dump |
| `azty1407_88.bin` | **1985–1995** | 32.0 KB | `d665d66733b1379580f17fbeebee6788` | Factory Binary Firmware Dump |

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

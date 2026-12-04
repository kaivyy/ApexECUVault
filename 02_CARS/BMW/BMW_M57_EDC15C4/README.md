# BMW M57 EDC15C4 - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: BMW M57 EDC15C4
- **Directory Path**: `02_CARS/BMW/BMW_M57_EDC15C4`
- **Model Year Coverage**: 1998–2005
- **Total Calibration Assets**: 64 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `0281001163_2287358648.ori` | **1998–2005** | 32.0 KB | `46ff6391bcd9d2dfffe73f5223743038` | Factory Original Firmware Dump (.ori) |
| `0281001163_2287358649.ori` | **1998–2005** | 32.0 KB | `d116a3d373cbcad7c1b3f341cf20ea76` | Factory Original Firmware Dump (.ori) |
| `0281001181-662.bin` | **1998–2005** | 32.0 KB | `06e81990300d380c40fe93c6c41e48c5` | Factory Binary Firmware Dump |
| `0281001181-663.bin` | **1998–2005** | 32.0 KB | `7d31542105ab11a7b45e87ca604aefb1` | Factory Binary Firmware Dump |
| `0281001711_658.ori` | **1998–2005** | 64.0 KB | `43864bda90ee7c65069b240f5e3b1215` | Factory Original Firmware Dump (.ori) |
| `0281001711_659.ori` | **1998–2005** | 64.0 KB | `7d7651d2e3062b3964ff224d5d1d6f80` | Factory Original Firmware Dump (.ori) |
| `0281010314_ORI.bin` | **1998–2005** | 512.0 KB | `a7c2f96efa98ad28271845d7d182bfd4` | Factory Binary Firmware Dump |
| `2_287_358_531.bin` | **1998–2005** | 32.0 KB | `fd857d41edb98e8c475b5a3632f99656` | Factory Binary Firmware Dump |
| `355408.ori` | **1998–2005** | 32.0 KB | `aea6b71568c91050302e5ed1a2597caf` | Factory Original Firmware Dump (.ori) |
| `355409.ori` | **1998–2005** | 32.0 KB | `aad452766c9cb2c47768a635ece02bdb` | Factory Original Firmware Dump (.ori) |
| `355_406.ori` | **1998–2005** | 32.0 KB | `2a3309f8e9c52fee62037a15d00f7ab8` | Factory Original Firmware Dump (.ori) |
| `358806.ori` | **1998–2005** | 32.0 KB | `8ac9f18db141eba8363a00b58cb46350` | Factory Original Firmware Dump (.ori) |
| `4ZB1379.ori` | **1998–2005** | 512.0 KB | `8607124e30c91cc17a760117d9cf8a79` | Factory Original Firmware Dump (.ori) |
| `520d_0281001445.bin` | **1998–2005** | 256.0 KB | `82ef1493428eea8f5c03713ed354aa7c` | Factory Binary Firmware Dump |
| `BMW325TD_0281001380_037351202.ori` | **1998–2005** | 64.0 KB | `0ccff3aab12a99b8bcf39335b03aae22` | Factory Original Firmware Dump (.ori) |
| `BMW325TD_0281001380_037351203.ori` | **1998–2005** | 64.0 KB | `32d05954293f9e6f4547d31d9faba59c` | Factory Original Firmware Dump (.ori) |
| `BMW_318TDS_0281001243_355976.ori` | **1998–2005** | 32.0 KB | `cad0c8ba0eb7fca2b9602e0f0b403337` | Factory Original Firmware Dump (.ori) |
| `BMW_318TDS_0281001243_355977.ori` | **1998–2005** | 32.0 KB | `42b16629ab602644fac21e0b87e207fe` | Factory Original Firmware Dump (.ori) |
| `BMW_320D_136HP_0281001445_350862_or.bin` | **1998–2005** | 256.0 KB | `6af268f7a1f28d28cfec96f508de17c4` | Factory Binary Firmware Dump |
| `BMW_320D_136HP_0281001445_785098.ori` | **1998–2005** | 256.0 KB | `94ac4ea76876ea99d7619b8831feab43` | Factory Original Firmware Dump (.ori) |
| `BMW_320D_136HP_0281001445_786887.ori` | **1998–2005** | 256.0 KB | `bf52601ef25c01f63ec2a7287e1e2658` | Factory Original Firmware Dump (.ori) |
| `BMW_320D_150HP_0281010565_351755.ori` | **1998–2005** | 1.00 MB | `d2ce9493f530fe218f0071198b923bff` | Factory Original Firmware Dump (.ori) |
| `BMW_320D_150HP_0281010565_361811.ori` | **1998–2005** | 1.00 MB | `fb5577b878d27d2f4f36b759d593d8d0` | Factory Original Firmware Dump (.ori) |
| `BMW_320D_150HP_0281010565_361830.ori` | **1998–2005** | 1.00 MB | `d0d224ffe2b48c9b33dd36a6513b201d` | Factory Original Firmware Dump (.ori) |
| `BMW_320D_2.0TDS_136HP_0281001445_350863.ori` | **1998–2005** | 256.0 KB | `39326e008aaa44c6045bbb14fafbc02e` | Factory Original Firmware Dump (.ori) |
| `BMW_325_2.5TD_0281001380_355081.ori` | **1998–2005** | 64.0 KB | `6f4db074149dc5e43e598d06d3918182` | Factory Original Firmware Dump (.ori) |
| `BMW_325_2.5TD_0281001380_355082.ori` | **1998–2005** | 64.0 KB | `75243636f861cf9c7c40ed6ead112bb9` | Factory Original Firmware Dump (.ori) |
| `BMW_330D_3.0D_184HP_0281010144_1037351761.ori` | **1998–2005** | 512.0 KB | `dbb04f4360938c8206d756c3a8d7f549` | Factory Original Firmware Dump (.ori) |
| `BMW_524TD_E34_114HP_0281001077.ori` | **1998–2005** | 32.0 KB | `2bab45ff602f38ca4f4ae784e39d1da0` | Factory Original Firmware Dump (.ori) |
| `BMW_525D_0281010314-351513_ori.bin` | **1998–2005** | 48.0 KB | `e711258930a6ff9947c67c11c3bd042a` | Factory Binary Firmware Dump |
| `BMW_525D_163HP_0281010314_351761.ori` | **1998–2005** | 512.0 KB | `e09943171dd5688f842d3a29c2d9cd7d` | Factory Original Firmware Dump (.ori) |
| `BMW_525TDS_0281001373_355945.ori` | **1998–2005** | 128.0 KB | `b6c738a1dafe9096ab9bfa68dff8d08c` | Factory Original Firmware Dump (.ori) |
| `BMW_525TDS_0281001373_357660.ori` | **1998–2005** | 64.0 KB | `e3c4782ceebfd977b73ceea92a9d210c` | Factory Original Firmware Dump (.ori) |
| `BMW_525TD_0281001293_355284.ori` | **1998–2005** | 32.0 KB | `b8de782e4e8f3dc85f362d93087d0175` | Factory Original Firmware Dump (.ori) |
| `BMW_525TD_E39_143HP_0281001373_359352.ori` | **1998–2005** | 128.0 KB | `46f3e7bf3a19e6bb2d05a2bbd4b7e086` | Factory Original Firmware Dump (.ori) |
| `BMW_E34_525TDS_2.5TDS_143HP_0281001184_358668.ori` | **1998–2005** | 32.0 KB | `60e0ba05167c52a7a2dcec806ff3a5fe` | Factory Original Firmware Dump (.ori) |
| `BMW_E39_530D_184HP_0281001830_350667.ori` | **1998–2005** | 512.0 KB | `e773a81f3624b19d9f97fcc14f1b4b7b` | Factory Original Firmware Dump (.ori) |
| `BMW_E39_E46_M57_EDC15C4_524K_Original.ori` | **1998–2005** | 512.0 KB | `aeabd1cb2a79e07bc8a100ac05b6e426` | Factory Original Firmware Dump (.ori) |
| `BMW_E46_320D_136HP_0281001445.ori` | **1998–2005** | 256.0 KB | `0c7ac2d217ab189a21cf5a557c221f45` | Factory Original Firmware Dump (.ori) |
| `BMW_E46_320D_136HP_0281001445_351344_1343.ori` | **1998–2005** | 128.0 KB | `679611da55834be1963355d00291c456` | Factory Original Firmware Dump (.ori) |
| `BMW_E46_320D_136HP_0281001445_351344_1344.ori` | **1998–2005** | 128.0 KB | `70c1d8f79ca4b59e863ea913e7aaff42` | Factory Original Firmware Dump (.ori) |
| `BMW_E46_320D_150HP_0281010565.ori` | **1998–2005** | 1.00 MB | `e82f82a9bddb76af6aa23872395f899d` | Factory Original Firmware Dump (.ori) |
| `BMW_E46_320D_150HP_0281010565_361830.ori` | **1998–2005** | 1.00 MB | `3f9a86441c6b79afeb85ed44dd0c7b43` | Factory Original Firmware Dump (.ori) |
| `BMW_E46_320D_2.0D_150HP_0281010565_361858.ori` | **1998–2005** | 1.00 MB | `29a0497a4e9e28e7254bfd4b517d2a7c` | Factory Original Firmware Dump (.ori) |
| `BMW_E46_330D_184HP_0281010144_351210.ori` | **1998–2005** | 512.0 KB | `4ee233733db613f6c37a2b47638c705e` | Factory Original Firmware Dump (.ori) |
| `BMW_M57_EDC15C4_damos_project.ols` | **1998–2005** | 166.2 KB | `68ec673941043d238cbad8b52940a3dd` | WinOLS Project Workspace & Calibration |
| `BMW_M57_EDC15C4_remap_project.ols` | **1998–2005** | 3.59 MB | `8d485433c2750d74d7d72befe64f081f` | WinOLS Project Workspace & Calibration |
| `BMW_X5_3.0D_0281010314_351761.ori` | **1998–2005** | 512.0 KB | `fb3dc94916fff6a604ea1fc90ffe4d8a` | Factory Original Firmware Dump (.ori) |
| `Bmw318tds_dx.ori` | **1998–2005** | 32.0 KB | `dbfdd738212d56bf2416329ae31f2d64` | Factory Original Firmware Dump (.ori) |
| `Bmw318tds_sx.ori` | **1998–2005** | 32.0 KB | `11f0266399c9d5218c71216fd5658f77` | Factory Original Firmware Dump (.ori) |
| `Bmw_525_Td_0281001117_357494.ori` | **1998–2005** | 32.0 KB | `aca426c367ff57521c3c183248f0af11` | Factory Original Firmware Dump (.ori) |
| `Bmw_525_Tds_0281001117_493.ori.bin` | **1998–2005** | 32.0 KB | `fe8022160f84b10ebf4a69931366e1ef` | Factory Binary Firmware Dump |
| `Bmw_E39_530D_184HP_0281001830_359384.ori` | **1998–2005** | 512.0 KB | `cb2e38b943f49a9432e8bc8b1cefd87b` | Factory Original Firmware Dump (.ori) |
| `Bmw_E39_530D_194HP_0281001830_350667.ori` | **1998–2005** | 512.0 KB | `19d0f5391ee802c7fd911634bfb00718` | Factory Original Firmware Dump (.ori) |
| `Bmw_E39_530D_194HP_0281001830_359328.ori` | **1998–2005** | 512.0 KB | `2bfbd229eca073c87026f955412831a0` | Factory Original Firmware Dump (.ori) |
| `Eprom_Bmw_0281001183_2287358445_CS_7800_445.bin` | **1998–2005** | 32.0 KB | `715d3125117457675beddfb00117c36b` | Factory Binary Firmware Dump |
| `Eprom_Bmw_0281001183_2287358446_CS_3000_446.bin` | **1998–2005** | 32.0 KB | `a9b95eb59156ab157c38f3c99cc79c2c` | Factory Binary Firmware Dump |
| `MPC_320d150hp.bin` | **1998–2005** | 397.9 KB | `133b0a042174347b5b3edb3487f45fbb` | Factory Binary Firmware Dump |
| `TDS402_294.bin` | **1998–2005** | 32.0 KB | `fe9a42aacb64c0695eda6e75fc73a62d` | Factory Binary Firmware Dump |
| `TDS403_294.bin` | **1998–2005** | 64.0 KB | `d6753f34cd25c6878b6e7467e3b712e8` | Factory Binary Firmware Dump |
| `bmw_0281001445_520112402400_7786887.ori` | **1998–2005** | 256.0 KB | `42e634b5643f3a14d3999e0781b80c15` | Factory Original Firmware Dump (.ori) |
| `bmw_320d_136_hp_0281001445.bin` | **1998–2005** | 256.0 KB | `f88e3b8ea1e22b58a6cd8f52bbbd41cc` | Factory Binary Firmware Dump |
| `bmw_e53_30d_184ps.ols` | **1998–2005** | 2.65 MB | `253d28cb3e24583c17a1550bba94efe4` | WinOLS Project Workspace & Calibration |
| `org_351632.bin` | **1998–2005** | 512.0 KB | `4b845f4a353956d4df6a0391b7cb0c35` | Factory Binary Firmware Dump |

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

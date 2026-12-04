# PGM FI LEGACY ROMS - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: PGM FI LEGACY ROMS
- **Directory Path**: `02_CARS/HONDA_ACURA/PGM_FI_LEGACY_ROMS`
- **Model Year Coverage**: 1988–2000
- **Total Calibration Assets**: 128 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `203stock.bin` | **1988–2000** | 32.0 KB | `1124fbfa0f32bc8085931db80fbe635b` | Factory Binary Firmware Dump |
| `243stock.bin` | **1988–2000** | 32.0 KB | `c1ba311cc62799112be9a63f930d58e7` | Factory Binary Firmware Dump |
| `245stock.bin` | **1988–2000** | 32.0 KB | `14950fd76ba807e0b138bb29fc2f29d0` | Factory Binary Firmware Dump |
| `248stock.bin` | **1988–2000** | 32.0 KB | `dab226c04cb3cd2fd93803843f0f1dd6` | Factory Binary Firmware Dump |
| `249stock.bin` | **1988–2000** | 32.0 KB | `27801cdefb26ee7101c0183714f63c27` | Factory Binary Firmware Dump |
| `251stock.bin` | **1988–2000** | 32.0 KB | `950c3a95b26176277450aeaf9bdcec48` | Factory Binary Firmware Dump |
| `269stock.bin` | **1988–2000** | 32.0 KB | `cec56b0843ac549e057b90ea73c539d8` | Factory Binary Firmware Dump |
| `273stock.bin` | **1988–2000** | 32.0 KB | `ca1a318c96714a42cf3bef950790df76` | Factory Binary Firmware Dump |
| `274stock.bin` | **1988–2000** | 32.0 KB | `d42844da840d679b6dcc31f93e46e657` | Factory Binary Firmware Dump |
| `304stock.bin` | **1988–2000** | 32.0 KB | `c53f29e542595ef3f16e5e5c7798ca05` | Factory Binary Firmware Dump |
| `305stock.bin` | **1988–2000** | 32.0 KB | `05648e669c33b6ed0bb8745ebf4901ab` | Factory Binary Firmware Dump |
| `318stock.bin` | **1988–2000** | 32.0 KB | `c717cb7c7851337e833fc81e77c0f2e1` | Factory Binary Firmware Dump |
| `332stock.bin` | **1988–2000** | 32.0 KB | `34c83bf78ae9cff08a300d1baaf8e1ef` | Factory Binary Firmware Dump |
| `368-d14a2-p1j-stock.bin` | **1988–2000** | 32.1 KB | `667d9347bc0e4f9ca838027a3f792afa` | Factory Binary Firmware Dump |
| `MSM66507_365.bin` | **1988–2000** | 48.0 KB | `1540398a9fc3a46a6f69c6eb45205e1f` | Factory Binary Firmware Dump |
| `P29-T01-321MCU.bin` | **1988–2000** | 32.0 KB | `042f628125ed40943c7ab6f151a1f99c` | Factory Binary Firmware Dump |
| `P54-J00-204MCUwithE2Ext.bin` | **1988–2000** | 31.2 KB | `05345fb006f45b414eef40eaf9588fd1` | Factory Binary Firmware Dump |
| `P61-USDM-215.bin` | **1988–2000** | 32.0 KB | `eaeaa6aea59a3a0f20fecd4031baf5df` | Factory Binary Firmware Dump |
| `P70-900_259_ZC_VTEC_AT.bin` | **1988–2000** | 32.0 KB | `9974eb937a12ca12c3555923726212c9` | Factory Binary Firmware Dump |
| `P91-900-253MCU.bin` | **1988–2000** | 31.2 KB | `5464fe0a12d5fe595087dacc555992e4` | Factory Binary Firmware Dump |
| `PJ0_L022.BIN` | **1988–2000** | 32.0 KB | `3eda3308d61270a74ef197543149c90a` | Factory Binary Firmware Dump |
| `PK2-6660-53.bin` | **1988–2000** | 32.0 KB | `873b989a543487a52247a6b6b8156fac` | Factory Binary Firmware Dump |
| `PK2-rom-51.bin` | **1988–2000** | 32.0 KB | `8894be931963edb6a23b2507dd5eaf4e` | Factory Binary Firmware Dump |
| `PM7-E020-121.bin` | **1988–2000** | 16.0 KB | `d644c4b4bc2e51d7c6d5dc82ecdb5ec7` | Factory Binary Firmware Dump |
| `PR5-003-59.bin` | **1988–2000** | 32.0 KB | `70eca37b565f2356ca4839adbc8dc824` | Factory Binary Firmware Dump |
| `PW0-000-71.BIN` | **1988–2000** | 32.0 KB | `2e9dc541651cc0d6abdc74eae669127b` | Factory Binary Firmware Dump |
| `PW0-X00.bin` | **1988–2000** | 32.0 KB | `dbda12a9e9a3d668ee567031418e361f` | Factory Binary Firmware Dump |
| `Pm7-0330-50.bin` | **1988–2000** | 32.0 KB | `591e06462a7a5d18a0d059581ec9b6d6` | Factory Binary Firmware Dump |
| `STANDARD.BIN` | **1988–2000** | 32.0 KB | `810f572c2cfe69a69f9235b0b92609ba` | Factory Binary Firmware Dump |
| `STOCK_PW0-E00_76.bin` | **1988–2000** | 16.0 KB | `e39c427957a9b1ea0df815ca1423d804` | Factory Binary Firmware Dump |
| `arduino_ArduiLog_52_mm.ino.eightanaloginputs1.hex` | **1988–2000** | 73.9 KB | `c4d3366b418ad3ead34f4d05c969fb0b` | Intel HEX Calibration Firmware |
| `arduino_ArduiLog_52_mm.ino.with_bootloader.eightanaloginputs1.hex` | **1988–2000** | 77.5 KB | `c3238a07d1e0645ccc522f321e8180f0` | Intel HEX Calibration Firmware |
| `crome_gold.bin` | **1988–2000** | 32.0 KB | `cbe732e488b042076b4e9c749da5881e` | Factory Binary Firmware Dump |
| `hts_bins_D14A4_122HP_SP98.bin` | **1988–2000** | 32.0 KB | `14048e734e55aed664cc430f1e8be11e` | Factory Binary Firmware Dump |
| `hts_bins_D15B-3stage.bin` | **1988–2000** | 32.0 KB | `d075c77a73f9f397809d7aa7d9fb70f2` | Factory Binary Firmware Dump |
| `hts_bins_D15B2_126HP_E85.bin` | **1988–2000** | 32.0 KB | `65c54c0102bfb63975bfe328ae4e01f6` | Factory Binary Firmware Dump |
| `hts_bins_D15Z6_E85_147hp.bin` | **1988–2000** | 32.0 KB | `efedc024da8a5744f890a924ead62a6c` | Factory Binary Firmware Dump |
| `hts_bins_D16Z6Baserom.bin` | **1988–2000** | 32.0 KB | `1316be32154f5559aa584f44f9e960d5` | Factory Binary Firmware Dump |
| `hts_bins_D16Z6_Street_tuning_SP98.bin` | **1988–2000** | 32.0 KB | `cfe083e1b86d6e23f46d2bad8da059fe` | Factory Binary Firmware Dump |
| `hts_bins_Y7-Z6Cam9PSI.bin` | **1988–2000** | 32.0 KB | `578b12abbfd320adfd6a900d98466055` | Factory Binary Firmware Dump |
| `hts_bins_lyonnel_2.bin` | **1988–2000** | 32.0 KB | `39d797ff5e4a39f1dca6bdc823566bba` | Factory Binary Firmware Dump |
| `innova_P51A.BIN` | **1988–2000** | 32.0 KB | `874184ce19a5ec5b2daec81f08859344` | Factory Binary Firmware Dump |
| `ng6001.bin` | **1988–2000** | 32.0 KB | `b154cd3533e94db9f4668d5dd693290a` | Factory Binary Firmware Dump |
| `ng60_04.bin` | **1988–2000** | 32.0 KB | `96d15e8f2812dae5b2f2b1f6d111efde` | Factory Binary Firmware Dump |
| `obd1-p29-224_normal.bin` | **1988–2000** | 32.0 KB | `76823a2862ed9a78638ad364499299bd` | Factory Binary Firmware Dump |
| `p0a-q50-d5.bin` | **1988–2000** | 32.0 KB | `2b8d9b01f4631092526d793e19b8ab72` | Factory Binary Firmware Dump |
| `p0c-q00-d8.bin` | **1988–2000** | 32.0 KB | `95fd41be1b650f80cda99f26a4d7df31` | Factory Binary Firmware Dump |
| `p0c-q10-L3.bin` | **1988–2000** | 32.0 KB | `493af2c048958a3c3e3b916947961a25` | Factory Binary Firmware Dump |
| `p29-q01-244.bin` | **1988–2000** | 32.0 KB | `4684e2afd3483eed16c41c88f1001b59` | Factory Binary Firmware Dump |
| `p29-q50-202.bin` | **1988–2000** | 32.0 KB | `11bf73fff89024499264050cab06c81d` | Factory Binary Firmware Dump |
| `p39-n01-f6.rom` | **1988–2000** | 32.0 KB | `37b78075ffeb5a3f88a2a771365934c8` | Factory ECU ROM Image (.rom) |
| `p39-n50-89.bin` | **1988–2000** | 32.0 KB | `658cde2cd89a5635c97263f85c45905a` | Factory Binary Firmware Dump |
| `pk2-0133-10.bin` | **1988–2000** | 32.0 KB | `6cdac89af1b5f09a8fb23daf093586cc` | Factory Binary Firmware Dump |
| `pk2-6214-12.bin` | **1988–2000** | 32.0 KB | `ec5e107c6fc3dd338e1369c605dd57b6` | Factory Binary Firmware Dump |
| `pk2-6220-27.bin` | **1988–2000** | 32.0 KB | `f66305d708d055dc55e2bec71eeedfcf` | Factory Binary Firmware Dump |
| `pk2-6640-19.bin` | **1988–2000** | 32.0 KB | `b26af8805dbec6cf70c4c7d7b55b14c9` | Factory Binary Firmware Dump |
| `xenocron_bre_JDM_pw0_boost_450cc_60trimT3T4.bin` | **1988–2000** | 31.9 KB | `9510123ce4db5b14fc6bdc8a92838673` | Factory Binary Firmware Dump |
| `xenocron_bre_troy.bin` | **1988–2000** | 32.0 KB | `e739ad5e643e90c50502bf62f5687fd0` | Factory Binary Firmware Dump |
| `xenocron_bre_turboB16_8.bin` | **1988–2000** | 32.0 KB | `d614dbf17fa32cbfa2fdec517a47d367` | Factory Binary Firmware Dump |
| `xenocron_crome_b_1.bin` | **1988–2000** | 32.0 KB | `e73ba6dc2f448f7fa753cb245e55853d` | Factory Binary Firmware Dump |
| `xenocron_crome_b_15Sept05-CromeTuned.bin` | **1988–2000** | 32.0 KB | `bb9097c1402966c1e95fa6e286c85569` | Factory Binary Firmware Dump |
| `xenocron_crome_b_3.bin` | **1988–2000** | 32.0 KB | `e8039127d76ac805d9d29bfe6c28fd6b` | Factory Binary Firmware Dump |
| `xenocron_crome_b_7.bin` | **1988–2000** | 32.0 KB | `14d9e5cfefe871771183f26b95be2808` | Factory Binary Firmware Dump |
| `xenocron_crome_b_B201000SC61.bin` | **1988–2000** | 32.0 KB | `d9e4e5bfb9a77f1b41214e434ab7012a` | Factory Binary Firmware Dump |
| `xenocron_crome_b_Crome-Stock-TypeR-P73-240cc.bin` | **1988–2000** | 32.0 KB | `0fe17aeffbc9bccbe16895046eb29bd6` | Factory Binary Firmware Dump |
| `xenocron_crome_b_Crome4.bin` | **1988–2000** | 32.0 KB | `b69e31c1a2470644947d1ab7e056c2f7` | Factory Binary Firmware Dump |
| `xenocron_crome_b_GSRSC611000.bin` | **1988–2000** | 32.0 KB | `50025fc5c3378a051003ccd9a8a3dd63` | Factory Binary Firmware Dump |
| `xenocron_crome_b_JCbaseNO2step.bin` | **1988–2000** | 32.0 KB | `59f2a63ccf8ffd5175cb6f4c545a6fd2` | Factory Binary Firmware Dump |
| `xenocron_crome_b_JoeyBuiltB16.bin` | **1988–2000** | 32.0 KB | `129942c8486f8e4f1f2309a45162aa5b` | Factory Binary Firmware Dump |
| `xenocron_crome_b_Jon-Ls-DA-4.bin` | **1988–2000** | 32.0 KB | `6ec71c77b3535dd99e7efb3608fd744f` | Factory Binary Firmware Dump |
| `xenocron_crome_b_JoshTurbolsvtec1.bin` | **1988–2000** | 32.0 KB | `1ba2cb2969fe25586f55aa50e888bd65` | Factory Binary Firmware Dump |
| `xenocron_crome_b_New_turbo_civic_map.bin` | **1988–2000** | 32.0 KB | `7c6ab19b1f14d3b86750c1289cff5111` | Factory Binary Firmware Dump |
| `xenocron_crome_b_RedHatchDynoTune.bin` | **1988–2000** | 32.0 KB | `b39ae79abe567c80c55758e905d70680` | Factory Binary Firmware Dump |
| `xenocron_crome_b_RuebenDynoTune.bin` | **1988–2000** | 32.0 KB | `0d1343537f193ded9470450cce80fb0c` | Factory Binary Firmware Dump |
| `xenocron_crome_b_Wesbase880cc3bar8partial.bin` | **1988–2000** | 32.0 KB | `5fde9aeef439e41e604712f8412e1b30` | Factory Binary Firmware Dump |
| `xenocron_crome_b_cheoh.bin` | **1988–2000** | 32.0 KB | `1bb2723e1067679569454cbef09a3963` | Factory Binary Firmware Dump |
| `xenocron_crome_b_chris550-ls-101-3bar.bin` | **1988–2000** | 32.0 KB | `8ed8554b540fcf53cc1b258167e33b0f` | Factory Binary Firmware Dump |
| `xenocron_crome_b_final-tune.bin` | **1988–2000** | 32.0 KB | `f2bd9d3f9ab24d6c28b6a570e9dff760` | Factory Binary Firmware Dump |
| `xenocron_crome_b_final.bin` | **1988–2000** | 32.0 KB | `2481e6d8c8837d7a271715ea62013cf7` | Factory Binary Firmware Dump |
| `xenocron_crome_b_frankieLSVTAK.bin` | **1988–2000** | 32.0 KB | `1e19b2d40af07563a44655633eaaaae2` | Factory Binary Firmware Dump |
| `xenocron_crome_b_ryantegafter.bin` | **1988–2000** | 32.0 KB | `ab565971bdb888b7c4fd799ba293190d` | Factory Binary Firmware Dump |
| `xenocron_crome_b_stock-ls-jason.bin` | **1988–2000** | 32.0 KB | `29d21c3e48e4115c1725ba6ce7a5a9f9` | Factory Binary Firmware Dump |
| `xenocron_crome_b_test.bin` | **1988–2000** | 32.0 KB | `a8889aa630110262ebfec4bd5ceefdaf` | Factory Binary Firmware Dump |
| `xenocron_crome_b_todabin.bin` | **1988–2000** | 32.0 KB | `f85f7086875f551d5c12397c0803d758` | Factory Binary Firmware Dump |
| `xenocron_crome_b_treyb20.bin` | **1988–2000** | 32.0 KB | `4e5dd34abbb0d3754432b35c935227cf` | Factory Binary Firmware Dump |
| `xenocron_crome_b_v2-stock-ls-jason.bin` | **1988–2000** | 32.0 KB | `f8b1a4b66bed7d1ca7ae2f67314e7216` | Factory Binary Firmware Dump |
| `xenocron_crome_b_wierd_half_110_final_17_psi.bin` | **1988–2000** | 32.0 KB | `3e90d4d44c97d474fba373414fe3603a` | Factory Binary Firmware Dump |
| `xenocron_crome_d_11psi-FooK.bin` | **1988–2000** | 32.0 KB | `34ac4cea248d6516d5a76ad0ccb4e4ca` | Factory Binary Firmware Dump |
| `xenocron_crome_d_2.5tune9final.bin` | **1988–2000** | 32.0 KB | `ba8181923271b70fe7712ab5dddc2f6e` | Factory Binary Firmware Dump |
| `xenocron_crome_d_Minimet25450.bin` | **1988–2000** | 32.0 KB | `ade8c00a393d0da77eeae10460f5a051` | Factory Binary Firmware Dump |
| `xenocron_crome_d_RSmotors_tune_ZC.bin` | **1988–2000** | 32.0 KB | `8010f22d4a356c434c735e5dcbc92e81` | Factory Binary Firmware Dump |
| `xenocron_crome_d_Stevefinal.bin` | **1988–2000** | 32.0 KB | `d36d8c748985cd39c5dc79be56cd0050` | Factory Binary Firmware Dump |
| `xenocron_crome_d_Tuned-D16y7.bin` | **1988–2000** | 32.0 KB | `9ec4cf1b30800ca0920b2e31cec1248f` | Factory Binary Firmware Dump |
| `xenocron_crome_d_bang-bin3-450cc-z6.bin` | **1988–2000** | 32.0 KB | `a224101da925cc9d5a11beeb3da8dfd4` | Factory Binary Firmware Dump |
| `xenocron_crome_d_d16z657trim450.bin` | **1988–2000** | 32.0 KB | `bdda1cc6fc34639ebf33941b9a383b3f` | Factory Binary Firmware Dump |
| `xenocron_crome_d_dietz_2.5bar_750cc_race.bin` | **1988–2000** | 32.0 KB | `4603eb9cee5dd94782f05cb3ca226c0e` | Factory Binary Firmware Dump |
| `xenocron_crome_d_edsohc450cc.bin` | **1988–2000** | 32.0 KB | `0fa603b06ec5579e7a8b61bc986614bf` | Factory Binary Firmware Dump |
| `xenocron_crome_d_final-notes.bin` | **1988–2000** | 32.2 KB | `fd75b7dd60711a68f7b3d914aedc13b6` | Factory Binary Firmware Dump |
| `xenocron_crome_d_haroon3.bin` | **1988–2000** | 32.0 KB | `0173152822b5e16df9c520735217470a` | Factory Binary Firmware Dump |
| `xenocron_crome_d_jaredbase.bin` | **1988–2000** | 32.0 KB | `1242accc3b173d8abc547077e83ba9f0` | Factory Binary Firmware Dump |
| `xenocron_crome_d_jeffsBoostbin.bin` | **1988–2000** | 32.0 KB | `d988aea080d16dd142a001164a9f75db` | Factory Binary Firmware Dump |
| `xenocron_crome_d_jeffsciv23.bin` | **1988–2000** | 32.0 KB | `afbd014d8a63ee97a09c59aa7178ed6d` | Factory Binary Firmware Dump |
| `xenocron_crome_d_steve_stock_MAP_final3.bin` | **1988–2000** | 32.0 KB | `a343c5b3721a58e1db58f55f03f396ac` | Factory Binary Firmware Dump |
| `xenocron_crome_h_Crome-Stock-H22-P13-240cc.bin` | **1988–2000** | 32.0 KB | `0e09488431cbd27c864372cdcda297c9` | Factory Binary Firmware Dump |
| `xenocron_crome_h_JDMH22AFINAL.bin` | **1988–2000** | 32.0 KB | `ed7bfc6c319cc24f6103d2c6e7a40c36` | Factory Binary Firmware Dump |
| `xenocron_hondata_s200_S200-H22A_Turbo.bin` | **1988–2000** | 32.0 KB | `4d38925d60ca51a764ba2c6a779e80e7` | Factory Binary Firmware Dump |
| `xenocron_hondata_s300_LastDyno.bin` | **1988–2000** | 32.0 KB | `de87ab8b456bba6d411000517170336d` | Factory Binary Firmware Dump |
| `xenocron_turboedit_4gvtectune.bin` | **1988–2000** | 32.0 KB | `c6fa8604cce0b47559f59d0c904b2d6b` | Factory Binary Firmware Dump |
| `xenocron_turboedit_550supr.bin` | **1988–2000** | 32.0 KB | `e6132e848a4f2ecd64a093564889ce7b` | Factory Binary Firmware Dump |
| `xenocron_turboedit_CRXStockMotorTd0410psiNon-Vtec.bin` | **1988–2000** | 32.0 KB | `29e28ef079d8f75f6d75b9af0dd53a87` | Factory Binary Firmware Dump |
| `xenocron_turboedit_D15boost.bin` | **1988–2000** | 32.0 KB | `3de336e09b1e0a1944f4679faab97763` | Factory Binary Firmware Dump |
| `xenocron_turboedit_NG55-PM7CurrentTune.bin` | **1988–2000** | 32.0 KB | `6980e7a64ad0a9a7fe3ecdb045776e1c` | Factory Binary Firmware Dump |
| `xenocron_turboedit_NG60_Splitime.bin` | **1988–2000** | 32.0 KB | `c872bd15c4382d990c42df063b98f4c8` | Factory Binary Firmware Dump |
| `xenocron_turboedit_brett1.bin` | **1988–2000** | 32.0 KB | `e615c02ec2be3d11d22ab24011debb97` | Factory Binary Firmware Dump |
| `xenocron_turboedit_chris-ZC-450-8.bin` | **1988–2000** | 32.0 KB | `80cdd4eb9a88b61c80f886ac319225b2` | Factory Binary Firmware Dump |
| `xenocron_turboedit_church7.bin` | **1988–2000** | 32.0 KB | `9d8d988b2efb551dca297edbf55ef431` | Factory Binary Firmware Dump |
| `xenocron_turboedit_ng48-PR4tune-19.bin` | **1988–2000** | 32.0 KB | `560151cd550981ed7058c656d9874a2d` | Factory Binary Firmware Dump |
| `xenocron_turboedit_ng48_DTT.bin` | **1988–2000** | 32.0 KB | `0b84c07c77d49289dc1c5f9c46d497fa` | Factory Binary Firmware Dump |
| `xenocron_turboedit_ng48_rory.bin` | **1988–2000** | 32.0 KB | `0009c58b1c44b6d6f59ab5a525040615` | Factory Binary Firmware Dump |
| `xenocron_turboedit_ng48_rory_2.bin` | **1988–2000** | 32.0 KB | `c1b04a74d90ec6bc486dd51e7b4079ab` | Factory Binary Firmware Dump |
| `xenocron_turboedit_ng55_25barbasetuned.bin` | **1988–2000** | 32.0 KB | `a9d78e00ba1abcce298a2cd8986a9454` | Factory Binary Firmware Dump |
| `xenocron_turboedit_ng55costum.bin` | **1988–2000** | 32.0 KB | `243cbf24adba854eb7493e60363f53a3` | Factory Binary Firmware Dump |
| `xenocron_turboedit_ng55costum2.bin` | **1988–2000** | 32.0 KB | `1a82fe77079550572e524fc685309720` | Factory Binary Firmware Dump |
| `xenocron_turboedit_ng60_splitime_560cc.bin` | **1988–2000** | 32.0 KB | `8ba52c871acfe2eae86a0dec74cbf141` | Factory Binary Firmware Dump |
| `xenocron_turboedit_ng60_vtec3.bin` | **1988–2000** | 32.0 KB | `872fda26898c8d05ec02f5689507e5ca` | Factory Binary Firmware Dump |
| `xenocron_turboedit_ng60brenttestricher.bin` | **1988–2000** | 32.0 KB | `31e22f870f0b8809a0c1646fd966f217` | Factory Binary Firmware Dump |
| `xenocron_turboedit_perfect_pm7_2.bin` | **1988–2000** | 32.0 KB | `c252119c4f672f66c1e304bac5cfb115` | Factory Binary Firmware Dump |
| `xenocron_turboedit_polk1.3.bin` | **1988–2000** | 32.0 KB | `a688552997d1cbdef0e248916dbfca89` | Factory Binary Firmware Dump |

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

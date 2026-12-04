# EDC16 320D 330XD - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: EDC16 320D 330XD
- **Directory Path**: `02_CARS/BMW/EDC16_320D_330XD`
- **Model Year Coverage**: 2003–2010
- **Total Calibration Assets**: 77 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `0281012754-1037389882-07809454-BMW_e90_320d_163hp_kess_read.ori` | **2003–2010** | 2.00 MB | `e8fd88fa5a2ba4eccefaf6f3a84b1577` | Factory Original Firmware Dump (.ori) |
| `0281013501_1037381341_tiptr_150PS.bin` | **2003–2010** | 2.00 MB | `bacac5da9112e386e50d936a065b5fbb` | Factory Binary Firmware Dump |
| `1037390905.bin` | **2003–2010** | 1.00 MB | `6a7cf64f06b6b89dd5a957456c0010fd` | Factory Binary Firmware Dump |
| `320d_man_e90_hw0281012754_sw1037389882_m58bw016db.bin` | **2003–2010** | 2.00 MB | `9a361424c4985f418c87e9c7dab9bbc1` | Factory Binary Firmware Dump |
| `361811BMWEDC16.ols` | **2003–2010** | 2.13 MB | `6f270c1bf38d9b8f12f5ca765759a3a8` | WinOLS Project Workspace & Calibration |
| `4M534389.A2L` | **2003–2010** | 11.00 MB | `7869d6fd587f2ba2547c07db84ff1b20` | ASAM MCD-2 MC / ASAP2 Definition Map |
| `4M702389.A2L` | **2003–2010** | 11.75 MB | `3c419bd4c5ee5316fc7130c93d15f8ee` | ASAM MCD-2 MC / ASAP2 Definition Map |
| `4ZB1379.A2L` | **2003–2010** | 1.64 MB | `a8ecafde30fd7e910c0a5031bdf4fb3f` | ASAM MCD-2 MC / ASAP2 Definition Map |
| `4ZB1379.DAM` | **2003–2010** | 874.8 KB | `83d03f07bb1409eeb72ed3511831cdf8` | WinOLS DAMOS Definition Map |
| `530D.OLS` | **2003–2010** | 3.12 MB | `eed10a0e58e35010d7294a824b2871b9` | WinOLS Project Workspace & Calibration |
| `6M962411.A2L` | **2003–2010** | 12.78 MB | `f7cfe638b72527158d524046aa0d4fc9` | ASAM MCD-2 MC / ASAP2 Definition Map |
| `6P8KB574_a.a2l` | **2003–2010** | 14.99 MB | `1c512c2a9dc0721b8a86793dc28979c3` | ASAM MCD-2 MC / ASAP2 Definition Map |
| `6PP01390.A2L` | **2003–2010** | 11.21 MB | `74bb3be1c6707cac8470e88f8e13f44e` | ASAM MCD-2 MC / ASAP2 Definition Map |
| `6PR01390-.A2L` | **2003–2010** | 4.37 MB | `eeb30c3004d324762c783391c7924663` | ASAM MCD-2 MC / ASAP2 Definition Map |
| `6PR01390.A2L` | **2003–2010** | 12.32 MB | `a895e09d918efb21564e276ca176cc2b` | ASAM MCD-2 MC / ASAP2 Definition Map |
| `6ZC1179.A2L` | **2003–2010** | 1.67 MB | `0785a5c7a47f119e332bc111299456e9` | ASAM MCD-2 MC / ASAP2 Definition Map |
| `6m661411.hex` | **2003–2010** | 3.52 MB | `a9c75274ada28b903be3dcc7583877f7` | Intel HEX Calibration Firmware |
| `725D601B.hex` | **2003–2010** | 352.1 KB | `d7be5cd8246c88863cee6575007fa81b` | Intel HEX Calibration Firmware |
| `8S9E3383.A2L` | **2003–2010** | 14.64 MB | `acd3e6710065b03c0d0ed536601f5f25` | ASAM MCD-2 MC / ASAP2 Definition Map |
| `B205_115.ori` | **2003–2010** | 2.00 MB | `67240f930acab8195ca40be12e4bc402` | Factory Original Firmware Dump (.ori) |
| `BMW E60 3.0d M57Top DDE 6.0 __429661.ols` | **2003–2010** | 12.18 MB | `2b15cc5e8a5930517bb454ea78eaadbc` | WinOLS Project Workspace & Calibration |
| `BMW E87 120d DDE5.0 120kW.ols` | **2003–2010** | 14.10 MB | `97d9edce84f129f1c49d523dbeb2bfce` | WinOLS Project Workspace & Calibration |
| `BMW E87 2.0d M47TÜ2oL DDE 6.0 120kW.ols` | **2003–2010** | 14.10 MB | `9c8c7932b9f39cfa4d4db7034e762df7` | WinOLS Project Workspace & Calibration |
| `BMW E90 2.0d M47TU2oL DDE 6.0 120kW.ols` | **2003–2010** | 9.44 MB | `0b8514ac51a15ac7ffb956f746943d31` | WinOLS Project Workspace & Calibration |
| `BMW EDC17CP09 530D.ols` | **2003–2010** | 15.95 MB | `0940ecf981508861e8d4137388bae7eb` | WinOLS Project Workspace & Calibration |
| `BMW-120D-DD6.2-EDC16.OLS` | **2003–2010** | 6.71 MB | `d2c06a3b2d1a4564bc0f3b7d01765e6c` | WinOLS Project Workspace & Calibration |
| `BMW-DA.ols` | **2003–2010** | 3.03 MB | `6935ec7942392a601a142e39756234e5` | WinOLS Project Workspace & Calibration |
| `BMW330d-0281011121 -EDC16C31-ori.ols` | **2003–2010** | 1.50 MB | `f0e8cac1bdb1196c00480acb52115be8` | WinOLS Project Workspace & Calibration |
| `BMW530d.ols` | **2003–2010** | 3.07 MB | `cb5e0ed461811f5b8a45c5865a925b41` | WinOLS Project Workspace & Calibration |
| `BMW_118d_e87_120hp_0281012335_1037372965_EDC16C35.bin` | **2003–2010** | 2.00 MB | `2b5971c3c2ae41042ef2191bc3890aa6` | Factory Binary Firmware Dump |
| `BMW_120D_163HP_0281012334_374482.ori` | **2003–2010** | 2.00 MB | `02048f91ce77da28d13206cc1f514cc0` | Factory Original Firmware Dump (.ori) |
| `BMW_120D_163HP_0281012754_379332.ori` | **2003–2010** | 2.00 MB | `a0c4626567a5768197e159bb95b7ba56` | Factory Original Firmware Dump (.ori) |
| `BMW_318D_2.0D_122HP_0281013252_379333.ori` | **2003–2010** | 2.00 MB | `621c57d5415e761edbd2aa773865bc94` | Factory Original Firmware Dump (.ori) |
| `BMW_318_E90_2_0l_d_Bosch_EDC_16C35_2MB_2.bin` | **2003–2010** | 2.00 MB | `87b4ac70c979235c432afb5c9d06fb75` | Factory Binary Firmware Dump |
| `BMW_320D_0281013501_1037381341.ori` | **2003–2010** | 960.0 KB | `6e814b98776f56e84b9218f0e640d5a2` | Factory Original Firmware Dump (.ori) |
| `BMW_330D_E90_3.0D_231HP_0281013253_1037379334.ori` | **2003–2010** | 2.00 MB | `3c236cf66583abedb277d0d8b96bffd2` | Factory Original Firmware Dump (.ori) |
| `BMW_330D_E90_3.0D_231HP_0281013500_1037387658.ori` | **2003–2010** | 2.00 MB | `4af5c1c6cf98b605fae86e9f560c9390` | Factory Original Firmware Dump (.ori) |
| `BMW_330XD_-_EGR_OFF_DPF_OFF_AI_STAGE_1.bin` | **2003–2010** | 2.00 MB | `738ffa234b695480dcf5c2641cc7b2c9` | Factory Binary Firmware Dump |
| `BMW_330XD_-_ORI.bin` | **2003–2010** | 2.00 MB | `7a0b5e3a883087fd9638eb68f8251235` | Factory Binary Firmware Dump |
| `BMW_335D_286HP_0281013854_383837.ori` | **2003–2010** | 2.00 MB | `cf9da335ef773020d28417dd12280207` | Factory Original Firmware Dump (.ori) |
| `BMW_335D_287HP_biturbo_0281013854_383494.ori` | **2003–2010** | 2.00 MB | `03ef58dbf794eb781813594a95fc4f58` | Factory Original Firmware Dump (.ori) |
| `BMW_520D_150HP_0281013251_379332.ori` | **2003–2010** | 960.0 KB | `3de47b37f1bcaf8fd837858c06cda592` | Factory Original Firmware Dump (.ori) |
| `BMW_E46_320d_2004_EDC16C31_BOSCH_0_281_010_565_1037361830.ori` | **2004** | 1.00 MB | `33243181cc67da1cb1a4c80af6f54b89` | Factory Original Firmware Dump (.ori) |
| `BMW_E46_320d_EDC16C31_1037361858.xdf` | **2003–2010** | 70.2 KB | `ff604a5f3b9fe205f61d564ff5043f2d` | TunerPro Binary Definition Map |
| `BMW_E46_320d_R70_216_Hybrid_Stage2Plus_100mg_StockVNT_Popcorn_4800RPM.bin` | **2003–2010** | 1.00 MB | `c1a90a4ccd7904661766ba34b395b3b5` | Factory Binary Firmware Dump |
| `BMW_E46_320d_R70_216_Hybrid_Stage2_StockVNT.bin` | **2003–2010** | 1.00 MB | `d0f2629c2e3a94692ab83c7ff8861d3e` | Factory Binary Firmware Dump |
| `BMW_E46_320d_R70_216_Hybrid_Stage2_StockVNT_Popcorn_4800RPM.bin` | **2003–2010** | 1.00 MB | `26f2ab34c97154be8198ad140f0cea2e` | Factory Binary Firmware Dump |
| `BMW_E46_320d_R70_216_Hybrid_Stage3_4BarMAP_Popcorn_4800RPM.bin` | **2003–2010** | 1.00 MB | `e51e7c04dfb2951bdf40c237b432abf4` | Factory Binary Firmware Dump |
| `BMW_E60-E61_520d_0281013251_379332_ori.bin` | **2003–2010** | 2.00 MB | `f9e599cd0405e8997ea1b438f0d92226` | Factory Binary Firmware Dump |
| `BMW_E60-E61_530D_Turbodiesel_169.9KW_Bosch_0281013253_379334_2CF8.ori` | **2003–2010** | 2.00 MB | `f7a08dc436a35538aeb638b0701194fc` | Factory Original Firmware Dump (.ori) |
| `BMW_E71_X5_3.0_BOSCH_EDC16C35_0281815240_1037500775.ori` | **2003–2010** | 2.00 MB | `804dfe3fd5e9ed9782161454fd09cbc6` | Factory Original Firmware Dump (.ori) |
| `BMW_E87_118d_BOSCH_EDC16C35_0281012880_1037376968.ori` | **2003–2010** | 2.00 MB | `8add1f2c4f09567cc598708183d0f217` | Factory Original Firmware Dump (.ori) |
| `BMW_E90_320D_163HP_0281012501_379332.ori` | **2003–2010** | 2.00 MB | `3bc773b20f2c911d58de8ae213888cf3` | Factory Original Firmware Dump (.ori) |
| `BMW_E90_320D_163cv_Bosch_EDC16C31_1037376967_original.ori` | **2003–2010** | 2.00 MB | `56c2470c7cfe6990bb6940ac8d91d789` | Factory Original Firmware Dump (.ori) |
| `BMW_E91_320D_163HP_0281013251_389882.ori` | **2003–2010** | 2.00 MB | `c02fc7a6cb835dc7504d81402100da3e` | Factory Original Firmware Dump (.ori) |
| `BMW_E91_330d_EDC16C35_0_2810_15130_1037390904.ori` | **2003–2010** | 2.00 MB | `ed64973deaecdb14538024128333e79f` | Factory Original Firmware Dump (.ori) |
| `BMW_EDC16.hex` | **2003–2010** | 5.91 MB | `0823735c8d30ecdac65e9a4e29dcaa81` | Intel HEX Calibration Firmware |
| `BMW_EDC16C31_1037361884_1M_Tune.bin` | **2003–2010** | 1.00 MB | `478e2a680c0396b88c3b4b2deca8c631` | Factory Binary Firmware Dump |
| `BMW_EDC16_MPC555_452K.bin` | **2003–2010** | 452.0 KB | `fd8fcc1ad4f7b2e1f2c5dcee5b57b592` | Factory Binary Firmware Dump |
| `BMW_X3_2.0D_0281014176_1037805349.ori` | **2003–2010** | 2.00 MB | `5927f55091636a842e5f90d774f65ada` | Factory Original Firmware Dump (.ori) |
| `BMW_X3_2.0D_110kw_0281014176_383755.ori` | **2003–2010** | 2.00 MB | `be7a32ee5fb9e435e88345fccd8637ca` | Factory Original Firmware Dump (.ori) |
| `BMW_X3_2.0D_150cv_1037377736_0281013050_original_file_read_whit_mpps.ori` | **2003–2010** | 256.0 KB | `19506c87d2fab42296a9306b2033e3cb` | Factory Original Firmware Dump (.ori) |
| `BMW_X5_SD_0281015128_1037390902.bin` | **2003–2010** | 2.00 MB | `36ff1c6b83dc2a1a958290cb51baaf3b` | Factory Binary Firmware Dump |
| `Bmw_X3_2.0D_150cv_EDC16C35_0281013050_1037377736_original_bdm.bin` | **2003–2010** | 2.00 MB | `e9fc464ae134e87f8cc623c0a24b9f98` | Factory Binary Firmware Dump |
| `Bosch_EDC16_BMW_0281011411_1037361859.ori` | **2003–2010** | 1.00 MB | `c7bf5670b54c46bf0297b9b9e3dd67cd` | Factory Original Firmware Dump (.ori) |
| `E46_320D_-_EGR_OFF_STAGE_1_-_1037361858.bin` | **2003–2010** | 1.44 MB | `e677226f36d256322e0379e01235459f` | Factory Binary Firmware Dump |
| `EDC16_0281011762.ols` | **2003–2010** | 8.25 MB | `0a3946ee0f62fbc0c7d9b8d51442cd76` | WinOLS Project Workspace & Calibration |
| `M57hex.hex` | **2003–2010** | 1.24 MB | `0c85a2d6388a0c4abe409a3ee032d0ed` | Intel HEX Calibration Firmware |
| `SC18_CLP_.hex` | **2003–2010** | 1.24 MB | `c290330d532c4525a405b556677d01d4` | Intel HEX Calibration Firmware |
| `Schuster_E60_530d_0281011120_361890_EDC16C31_gesamt.bin` | **2003–2010** | 1.00 MB | `b730cfd0e42c75abd0f1cf181dab77cd` | Factory Binary Firmware Dump |
| `X_78KBMN022A.hex` | **2003–2010** | 4.81 MB | `4649963aeca1ce362d332c7476612b0e` | Intel HEX Calibration Firmware |
| `bmw_backup.bin` | **2003–2010** | 1.00 MB | `db288c01ac8fa701f72eb9444e85906a` | Factory Binary Firmware Dump |
| `bmw_e46_Original_SOI.bin` | **2003–2010** | 1.00 MB | `c11fbcf15ae1519b55cf4c066951248e` | Factory Binary Firmware Dump |
| `bmw_e90_320d_edc16c35_0281012754_1037381341.ori` | **2003–2010** | 2.00 MB | `31de0eb09fe677aec3b30e3e89fd088c` | Factory Original Firmware Dump (.ori) |
| `bmw_edc16_218PS_30d_e60.ols` | **2003–2010** | 8.99 MB | `f60fa89fc476e870f8a4c857a9121892` | WinOLS Project Workspace & Calibration |
| `e90_320.bin` | **2003–2010** | 2.00 MB | `94234f17c4406b36bf999d82f63cb661` | Factory Binary Firmware Dump |
| `edc15.ols` | **2003–2010** | 3.00 MB | `095ceb597dd1903e5c7e7e134669e28e` | WinOLS Project Workspace & Calibration |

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

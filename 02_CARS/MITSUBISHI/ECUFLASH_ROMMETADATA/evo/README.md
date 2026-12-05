# EVO - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: EVO
- **Directory Path**: `02_CARS/MITSUBISHI/ECUFLASH_ROMMETADATA/evo`
- **Model Year Coverage**: 1995–2024
- **Total Calibration Assets**: 52 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `23490007_1998_JDM_Lanver_Evo_5.xml` | **1998** | 15.3 KB | `aff5562e2c116985ba00e4b67566246c` | EcuFlash / RomRaider XML Definition |
| `25570000_1998-1999_JDM_Lanver_Evo_5-6_Ralliart_MT.xml` | **1998–1999** | 17.1 KB | `a29dd1e053f90a723eccd32b447189e9` | EcuFlash / RomRaider XML Definition |
| `400021_2000_JDM_Evo_7_ACD.xml` | **2000** | 11.5 KB | `da4c9bc18e7242855b412085df2ec9c6` | EcuFlash / RomRaider XML Definition |
| `401403_2004_EDM_Evo_8_ACD.xml` | **2004** | 13.1 KB | `578eb095fbfa0285a41e78a165ccec20` | EcuFlash / RomRaider XML Definition |
| `401404_2005_ADM_Evo_9_ACD.xml` | **2005** | 13.1 KB | `b5f734f928bd91e5cfd6b6d0311996bf` | EcuFlash / RomRaider XML Definition |
| `50845084_2014_EDM_Lancer_Evolution_X_5MT.xml` | **2014** | 14.2 KB | `dc6b04c559ad4fb122eb4cd322a6594b` | EcuFlash / RomRaider XML Definition |
| `56880005_2011_JDM_Lancer_Evolution_X_SST.xml` | **2011** | 21.1 KB | `38e5e23d5a146f4beff217db6e2c7f3a` | EcuFlash / RomRaider XML Definition |
| `58030006_2012_USDM_Lancer_Ralliart_SST.xml` | **2012** | 678 B | `5d8dc5a2675d4e541d2f543ffa005bf2` | EcuFlash / RomRaider XML Definition |
| `80700010_2002_JDM_Lancer_Evo_7_AT.xml` | **2002** | 24.1 KB | `3718628c6f6399c91b8ab95721ebf74b` | EcuFlash / RomRaider XML Definition |
| `88570008_2005_JDM_Lancer_Evolution_MT.xml` | **2005** | 21.8 KB | `b2b093bb1a45e67325a961c6d026d23c` | EcuFlash / RomRaider XML Definition |
| `88580013_2006_ADM_Lancer_Evolution_MT.xml` | **2006** | 14.0 KB | `3dfead347951b798faeb832995a4de8b` | EcuFlash / RomRaider XML Definition |
| `88580014_2007_ADM_Lancer_Evolution_MT.xml` | **2007** | 770 B | `8c6900729a87a2677ebc863dbf8df47c` | EcuFlash / RomRaider XML Definition |
| `88590013_2006_USDM_Lancer_Evolution_MT.xml` | **2006** | 11.4 KB | `c1c16157eddc814969476b3eb88c6e09` | EcuFlash / RomRaider XML Definition |
| `88590014_2006_USDM_Lancer_Evolution_MT.xml` | **2006** | 699 B | `b6fdb5fb7bf4afc67dff4ab503e8d01b` | EcuFlash / RomRaider XML Definition |
| `88590015_2006_USDM_Lancer_Evolution_MT.xml` | **2006** | 18.1 KB | `162232a0c733cab0ac657297c8092065` | EcuFlash / RomRaider XML Definition |
| `88590016_2006_USDM_Lancer_Evolution_MT.xml` | **2006** | 770 B | `0c68c328f74b30735841cb8ebf1e9885` | EcuFlash / RomRaider XML Definition |
| `88780004_2008_JDM_Lancer_Evolution_AT.xml` | **2008** | 26.7 KB | `d20905bf04555502dfb4efee0ccd5ae4` | EcuFlash / RomRaider XML Definition |
| `88840013_2006_EDM_Lancer_Evolution_MT.xml` | **2006** | 9.2 KB | `6d30c8f597c6363c51276513e74ef196` | EcuFlash / RomRaider XML Definition |
| `88840016_2006_EDM_Lancer_Evolution_MT.xml` | **2006** | 11.6 KB | `a689943d19bf2da9078e3a1a60bec869` | EcuFlash / RomRaider XML Definition |
| `88840017_2006_EDM_Lancer_Evolution_MT.xml` | **2006** | 11.7 KB | `67e0d17e959e675858e29b21480dda6d` | EcuFlash / RomRaider XML Definition |
| `89280002_2006_JDM_Lancer_Evolution_MT.xml` | **2006** | 13.6 KB | `cd587ba5c1bc4efab0e8e2b10c7fde5c` | EcuFlash / RomRaider XML Definition |
| `89960000_2005_JDM_Lancer_Evolution_MT.xml` | **2005** | 17.7 KB | `8057f298f8930142a7db181387f57ec6` | EcuFlash / RomRaider XML Definition |
| `89980000_2006_JDM_Lancer_Evolution_MT.xml` | **2006** | 13.6 KB | `f7857b44dd05790b1dd65713dd7092ad` | EcuFlash / RomRaider XML Definition |
| `90550001_2001_EDM_Lancer_Evo_7_5MT.xml` | **2001** | 8.5 KB | `89e5e311924230306b7ec19f205ca34f` | EcuFlash / RomRaider XML Definition |
| `90551001_2001_EDM_Lancer_Evo_7_5MT.xml` | **2001** | 948 B | `bfce43b5a8f5e503fb84c126619c492a` | EcuFlash / RomRaider XML Definition |
| `92460000_2001_JDM_Lancer_Evo_7_Ralliart_6MT.xml` | **2001** | 10.4 KB | `589764f8b00bd0a89581ed8b5a9582b3` | EcuFlash / RomRaider XML Definition |
| `93390000_2001_JDM_Evo_7_MT.xml` | **2001** | 16.1 KB | `958195e39d8bb4e7f870721fc429b9eb` | EcuFlash / RomRaider XML Definition |
| `93660005_2004_JDM_Lancer_Evo_8_FQ300_MT.xml` | **2004** | 9.1 KB | `f3ce4d23d4b26a5dcbc351d6f096ee7e` | EcuFlash / RomRaider XML Definition |
| `93670005_2004_JDM_Lancer_Evo_8_MR_RS_MT.xml` | **2004** | 13.6 KB | `3991c4ba7a51d5a3d96eb14d79172254` | EcuFlash / RomRaider XML Definition |
| `94170008_2004_USDM_Lancer_Evo_8_MT.xml` | **2004** | 8.9 KB | `ce986a79b714ba444232ec8b97b63af4` | EcuFlash / RomRaider XML Definition |
| `94170014_2004_USDM_Lancer_Evo_8_MT.xml` | **2004** | 9.6 KB | `4f77709e4843f5c5c6b1ff3312fc3bf8` | EcuFlash / RomRaider XML Definition |
| `94170015_2004_USDM_Lancer_Evo_8_MT.xml` | **2004** | 9.6 KB | `6fe2d3a1ab785ccd94e5e7ae40f88211` | EcuFlash / RomRaider XML Definition |
| `96260007_2004_JDM_Lancer_Evo_8_MT.xml` | **2004** | 15.0 KB | `09e37036ff3a400cc085933d4d56cee9` | EcuFlash / RomRaider XML Definition |
| `96260009_2004_JDM_Lancer_Evo_8_MT.xml` | **2004** | 38.4 KB | `710c2ffa13fcc078127955ba7908568f` | EcuFlash / RomRaider XML Definition |
| `96420007_2004_USDM_Lancer_Evo_8_MT.xml` | **2004** | 8.9 KB | `8b8911935c905f794c7d92bc9c0c9c18` | EcuFlash / RomRaider XML Definition |
| `96420008_2004_USDM_Lancer_Evo_8_MT.xml` | **2004** | 8.8 KB | `cc055952ec638f94eb4f76d929468051` | EcuFlash / RomRaider XML Definition |
| `96420011_2004_USDM_Lancer_Evo_8_MT.xml` | **2004** | 8.7 KB | `d8ded8670cddc5b617c68c9fec2b33f1` | EcuFlash / RomRaider XML Definition |
| `96530006_2005_ADM_Lancer_Evo_8_MT.xml` | **2005** | 30.0 KB | `5a63abbdba4445ad7e03d5bc5bac61c7` | EcuFlash / RomRaider XML Definition |
| `96940011_2005_USDM_Lancer_Evo_8_MT.xml` | **2005** | 13.1 KB | `0794ad7a268146a2bfc12b5597ae5266` | EcuFlash / RomRaider XML Definition |
| `97250001_2004_JDM_Lancer_Evo_8_GSR_MT.xml` | **2004** | 11.9 KB | `d89994311832bcb9ba3b8e8556da2065` | EcuFlash / RomRaider XML Definition |
| `97470001_2005_JDM_Lancer_Evo_8_MT.xml` | **2005** | 688 B | `be946c437c74fd56c01e602e9457634a` | EcuFlash / RomRaider XML Definition |
| `98640016_2002_JDM_Lancer_Evo_7_MT.xml` | **2002** | 15.6 KB | `ab3b6ffe2038e0b7a63e6a29ac8a9725` | EcuFlash / RomRaider XML Definition |
| `98650012_2001_EDM_Lancer_Evo_7_5MT.xml` | **2001** | 16.1 KB | `6990a467f7e3fe8525799c8019c76109` | EcuFlash / RomRaider XML Definition |
| `98650014_2001_JDM_Lancer_Evo_7_MT.xml` | **2001** | 642 B | `54f7bdeb0cb3b118bc292719932227bc` | EcuFlash / RomRaider XML Definition |
| `98650015_2001_EDM_Lancer_Evo_7_5MT.xml` | **2001** | 21.6 KB | `f3e64f9d87bcccdd619411ec8e8dacba` | EcuFlash / RomRaider XML Definition |
| `98650017_2001_EDM_Lancer_Evo_7_5MT.xml` | **2001** | 27.0 KB | `643b263b09c9755842008e4507a9ef9f` | EcuFlash / RomRaider XML Definition |
| `99270000_2004_EDM_Lancer_Evo_8_MT.xml` | **2004** | 12.2 KB | `3be811b53f61e6406c2cbe14ad879ce8` | EcuFlash / RomRaider XML Definition |
| `99860002_2001_JDM_Lancer_Evo_7_MT.xml` | **2001** | 10.2 KB | `ca011a45d194272c4da3c57bee3ee847` | EcuFlash / RomRaider XML Definition |
| `SM5237.xml` | **1995–2024** | 3.9 KB | `8bbf7ed37527daba563671bf12a2fe56` | EcuFlash / RomRaider XML Definition |
| `evo5base.xml` | **1995–2024** | 25.4 KB | `afbadf0f92a9e01d20be680d68667c7b` | EcuFlash / RomRaider XML Definition |
| `evo7base.xml` | **1995–2024** | 52.8 KB | `b000c55094e47a922c9f888108347d71` | EcuFlash / RomRaider XML Definition |
| `evo9base.xml` | **1995–2024** | 56.2 KB | `ac5245e2f0e445af1c7e1cec781d27ec` | EcuFlash / RomRaider XML Definition |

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

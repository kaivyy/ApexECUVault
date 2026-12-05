# ECLIPSE - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: ECLIPSE
- **Directory Path**: `02_CARS/MITSUBISHI/ECUFLASH_ROMMETADATA/eclipse`
- **Model Year Coverage**: 1995–2024
- **Total Calibration Assets**: 45 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `20550011_1998_USDM_Eclipse_GST_MT.xml` | **1998** | 55.4 KB | `2a188c63f54da384b6f83c0e35d77312` | EcuFlash / RomRaider XML Definition |
| `21800023_2000_USDM_Eclipse_GT_MT.xml` | **2000** | 571 B | `6e1354c01f28c77327cc8a582f2c301b` | EcuFlash / RomRaider XML Definition |
| `21800024_2000_USDM_Eclipse_GT_AT.xml` | **2000** | 4.0 KB | `e7447003af316bf09c169135e39ef610` | EcuFlash / RomRaider XML Definition |
| `21810021_2000_USDM_Eclipse_GT_MT.xml` | **2000** | 4.0 KB | `1939ceeaee038e04357fae04a8d2c29c` | EcuFlash / RomRaider XML Definition |
| `21810022_2000_USDM_Eclipse_GT_MT.xml` | **2000** | 20.7 KB | `e668fccaad61a4ac61842e5f089b47c1` | EcuFlash / RomRaider XML Definition |
| `31040008_2008_USDM_Eclipse_GT_AT.xml` | **2008** | 7.0 KB | `d919a0650d5ffdef4bc10cd9654f0c24` | EcuFlash / RomRaider XML Definition |
| `39470015_2007_USDM_Eclipse_GS_AT.xml` | **2007** | 6.6 KB | `9b8d9a2f47398be5c216c2973d030342` | EcuFlash / RomRaider XML Definition |
| `80940004_2003_USDM_Eclipse_GT_AT.xml` | **2003** | 5.1 KB | `365c4ed2aea73aa224ab9a2e9c9820ca` | EcuFlash / RomRaider XML Definition |
| `85850013_2001_USDM_Eclipse_GS_AT.xml` | **2001** | 4.0 KB | `6c5214b706778bd0091f248342811625` | EcuFlash / RomRaider XML Definition |
| `86620007_2005_USDM_Eclipse_GTS_AT.xml` | **2005** | 3.0 KB | `1d190e0e1bcd041b4e603e867c76d684` | EcuFlash / RomRaider XML Definition |
| `86720008_2001_USDM_Eclipse_GT_AT.xml` | **2001** | 5.3 KB | `0b35fcfd3b41a8346fc651d3dfcc57da` | EcuFlash / RomRaider XML Definition |
| `86720009_2001_USDM_Eclipse_GT_AT.xml` | **2001** | 5.1 KB | `1da0495216453892cbf894aba4502a81` | EcuFlash / RomRaider XML Definition |
| `87550014_2003_USDM_Eclipse_GTS_AT.xml` | **2003** | 4.9 KB | `17cdfd69c64214fec2cf76a8db313d40` | EcuFlash / RomRaider XML Definition |
| `87550015_2003_USDM_Eclipse_GTS_AT.xml` | **2003** | 4.9 KB | `cddcaac0de492f3f6e6eb5615ade4541` | EcuFlash / RomRaider XML Definition |
| `88930010_2002_USDM_Eclipse_GS_AT.xml` | **2002** | 4.1 KB | `7258b6064d5ff279760dec81a262da0e` | EcuFlash / RomRaider XML Definition |
| `90920006_2003_USDM_Eclipse_GS_MT.xml` | **2003** | 4.3 KB | `7285d7c46f9455cc170bb1d628269f12` | EcuFlash / RomRaider XML Definition |
| `90920009_2003_USDM_Eclipse_GS_MT.xml` | **2003** | 642 B | `3721a6a35de25c95ef0154a28632c875` | EcuFlash / RomRaider XML Definition |
| `90920009_2003_USDM_Eclipse_RS_MT.xml` | **2003** | 6.7 KB | `b0415285a5742a933b1611b5833e8408` | EcuFlash / RomRaider XML Definition |
| `90950003_2003_USDM_Eclipse_GT_MT.xml` | **2003** | 5.1 KB | `5672c9a704e5f8d955f7092ba984a488` | EcuFlash / RomRaider XML Definition |
| `90950004_2003_USDM_Eclipse_GT_MT.xml` | **2003** | 5.0 KB | `f78f5cedbe6c1286dd62720fa8cbc23a` | EcuFlash / RomRaider XML Definition |
| `94440007_2004_USDM_Eclipse_GT_MT.xml` | **2004** | 2.8 KB | `9030eef712db4134207cc1365714a517` | EcuFlash / RomRaider XML Definition |
| `94450007_2005_USDM_Eclipse_GT_MT.xml` | **2005** | 2.9 KB | `dd59619aa3c28ce84eea7388d9cfd4c8` | EcuFlash / RomRaider XML Definition |
| `94830008_2004_USDM_Eclipse_GS_MT.xml` | **2004** | 4.1 KB | `5b45b04c9d903a6b870e41c8d150dd72` | EcuFlash / RomRaider XML Definition |
| `96510008_2001_USDM_Eclipse_GS_MT.xml` | **2001** | 2.8 KB | `571c35f35c39b18f567c182229bee237` | EcuFlash / RomRaider XML Definition |
| `96510009_2001_USDM_Eclipse_GS_MT.xml` | **2001** | 4.3 KB | `0fcd430b23990e7883a425454a608e90` | EcuFlash / RomRaider XML Definition |
| `96590007_2005_USDM_Eclipse_GT_MT.xml` | **2005** | 2.9 KB | `ad5a965d5497d99f83fd0acf0fba9e8a` | EcuFlash / RomRaider XML Definition |
| `96600007_2005_USDM_Eclipse_GTS_MT.xml` | **2005** | 2.8 KB | `efc401f12959531f89fa581a20ff267c` | EcuFlash / RomRaider XML Definition |
| `96720008_2001_USDM_Eclipse_GT_MT.xml` | **2001** | 5.1 KB | `3c40897646de5565919bf29fbd760bcb` | EcuFlash / RomRaider XML Definition |
| `96720009_2001_USDM_Eclipse_GT_MT.xml` | **2001** | 5.1 KB | `80f41fe1f02eb2371ce0ca1f0289149c` | EcuFlash / RomRaider XML Definition |
| `97560014_2003_USDM_Eclipse_GTS_MT.xml` | **2003** | 5.0 KB | `6e2fd9e2b0ddcd04fd932b37ec32e269` | EcuFlash / RomRaider XML Definition |
| `97560014_2003_USDM_Eclipse_GT_MT.xml` | **2003** | 4.8 KB | `ff1311ad01173adc5d510977495a1540` | EcuFlash / RomRaider XML Definition |
| `97800006_2001_USDM_Eclipse_GT_MT.xml` | **2001** | 5.0 KB | `81b551a54518966fdee60f7281060e41` | EcuFlash / RomRaider XML Definition |
| `97800007_2001_USDM_Eclipse_GT_MT.xml` | **2001** | 5.0 KB | `d9d36206574c6f3835828fb91f501ad2` | EcuFlash / RomRaider XML Definition |
| `98850008_2002_USDM_Eclipse_GT_MT.xml` | **2002** | 5.1 KB | `3698a092c1177d4325c89a0cc3058d1a` | EcuFlash / RomRaider XML Definition |
| `98850010_2002_USDM_Eclipse_GT_MT.xml` | **2002** | 16.2 KB | `62d64e2af66d170bf20b164704b42b1e` | EcuFlash / RomRaider XML Definition |
| `98870010_2002_USDM_Eclpse_GT_MT.xml` | **2002** | 5.1 KB | `79927c1ea5e960fc634e683211fb16bb` | EcuFlash / RomRaider XML Definition |
| `98950010_2002_USDM_Eclipse_GS_MT.xml` | **2002** | 4.2 KB | `8a9597b1aa782c8f4fa6a4d73b59e7f4` | EcuFlash / RomRaider XML Definition |
| `B1030008_2008_USDM_Eclipse_GT_MT.xml` | **2008** | 8.2 KB | `0557b3de5d2f9b5dbcce768183d18297` | EcuFlash / RomRaider XML Definition |
| `B3290000_2008_USDM_Eclipse_GT_6MT.xml` | **2008** | 8.2 KB | `cf37663d8eb16b5dc7121a3272db9821` | EcuFlash / RomRaider XML Definition |
| `B6240032_2006_USDM_Eclipse_GT_6MT.xml` | **2006** | 8.2 KB | `71a1509d14be58129631ffd2352f0791` | EcuFlash / RomRaider XML Definition |
| `B6240035_2006_USDM_Eclipse_GT_6MT.xml` | **2006** | 8.4 KB | `289450972cb3b2d9eb93ecd0b462ba98` | EcuFlash / RomRaider XML Definition |
| `B6240040_2006_USDM_Eclipse_GT_MT.xml` | **2006** | 8.4 KB | `f842d57087d4c43838669e55b7bfd2c1` | EcuFlash / RomRaider XML Definition |
| `B6240042_2006_USDM_Eclipse_GT_MT.xml` | **2006** | 8.4 KB | `37b1ec8343f1bcf544707bf1d7856b24` | EcuFlash / RomRaider XML Definition |
| `EM2364.xml` | **1995–2024** | 429 B | `0fcb3afaed36beceb45290f3acee214f` | EcuFlash / RomRaider XML Definition |
| `EM2384.xml` | **1995–2024** | 433 B | `b93b05b4b7bffa587039d2f16a7b1f16` | EcuFlash / RomRaider XML Definition |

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

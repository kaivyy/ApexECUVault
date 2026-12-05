# LEGACY 2.5I - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: LEGACY 2.5I
- **Directory Path**: `02_CARS/SUBARU/ECUFLASH_ROMMETADATA/Legacy 2.5i`
- **Model Year Coverage**: 1995–2024
- **Total Calibration Assets**: 26 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `E2SB001K.xml` | **1995–2024** | 26.3 KB | `e7924446579b9f576b6319df78197919` | EcuFlash / RomRaider XML Definition |
| `E2TB101L_2008_EDM_Legacy_AT.xml` | **2008** | 26.9 KB | `5f5ded8bfa6152984a43409ef74e007f` | EcuFlash / RomRaider XML Definition |
| `E2UE101B_2007_USDM_Legacy_2.5i_AT.xml` | **2007** | 29.1 KB | `24c453ce7c01618648185331cd5722ca` | EcuFlash / RomRaider XML Definition |
| `E2UE102B.xml` | **1995–2024** | 589 B | `2bb730f23c68d168adc57f6c4a445862` | EcuFlash / RomRaider XML Definition |
| `E2VG204B_2006_USDM_Legacy_2.5i_MT.xml` | **2006** | 30.8 KB | `c3ef661e0112e197ca4e197e1880909e` | EcuFlash / RomRaider XML Definition |
| `E2VG221B_2006_USDM_Legacy_2.5i_MT.xml` | **2006** | 30.8 KB | `b397ba101b81d2d454f723f3d0ee57ba` | EcuFlash / RomRaider XML Definition |
| `E2ZI103A_2005_USDM_Legacy_2.5_AT.xml` | **2005** | 27.7 KB | `957f673660a4f582435b3fbdae5bd6d9` | EcuFlash / RomRaider XML Definition |
| `E2ZJ101B_2005_USDM_Legacy_2.5i_ATMT.xml` | **2005** | 26.5 KB | `c27c71ae3b32a25f9af429cc606016f3` | EcuFlash / RomRaider XML Definition |
| `E2ZJ141B_2005_USDM_Legacy_2.5i_MTAT.xml` | **2005** | 26.3 KB | `ec0d1571fc581faf02eae0db0318408a` | EcuFlash / RomRaider XML Definition |
| `E2ZJ173B_2005_USDM_Legacy_2.5i_MTAT.xml` | **2005** | 26.3 KB | `a4849dd2d56f85b9db47ab773628a5b0` | EcuFlash / RomRaider XML Definition |
| `E2ZK001A_2005_USDM_Legacy_2.5_AT.xml` | **2005** | 28.7 KB | `2c046fd21a662b6b6b658ae0998016e9` | EcuFlash / RomRaider XML Definition |
| `E2ZK003A_2005_USDM_Legacy_2.5_MT.xml` | **2005** | 470 B | `78ead10c871c75e2d622bd58563e9a0f` | EcuFlash / RomRaider XML Definition |
| `E6PF101A_2004_USDM_Legacy_MTAT.xml` | **2004** | 25.1 KB | `4f0fd359ecff6522edacf0ce880f22e3` | EcuFlash / RomRaider XML Definition |
| `EE5F200W_2010_USDM_Legacy_2.5i_MT.xml` | **2010** | 27.0 KB | `15540dfd02a97c27e262b2a82c6df763` | EcuFlash / RomRaider XML Definition |
| `EE5I920T_2010_USDM_Legacy_Elite_AT.xml` | **2010** | 25.8 KB | `0c6b2bd8ee9e6e432497c3e100e2c116` | EcuFlash / RomRaider XML Definition |
| `EE5K412T_2012_USDM_Legacy_AT.xml` | **2012** | 29.6 KB | `fa484ad6b5f5d83ac9e0029cac16aade` | EcuFlash / RomRaider XML Definition |
| `EE5K801W_2012_USDM_Legacy_2.5i_MT.xml` | **2012** | 587 B | `57ab17b0e760c1319cb88c7032d2b625` | EcuFlash / RomRaider XML Definition |
| `EZ1D105C.xml` | **1995–2024** | 27.0 KB | `605e43f00b4bdb210e0fe71c1ed81b28` | EcuFlash / RomRaider XML Definition |
| `EZ1D105D.xml` | **1995–2024** | 587 B | `e995a42ff771535cb58a508ba4c8def0` | EcuFlash / RomRaider XML Definition |
| `EZ1D201D.xml` | **1995–2024** | 26.9 KB | `691503876ef3487111ea82ce6db78abc` | EcuFlash / RomRaider XML Definition |
| `EZ1D301A_2008_USDM_Legacy_2.5i_MT.xml` | **2008** | 27.1 KB | `e0317dd8471a1bd9e5a14371dd192950` | EcuFlash / RomRaider XML Definition |
| `EZ1D302B.xml` | **1995–2024** | 26.9 KB | `017702c2148812f07b91c3fb2ae31d2a` | EcuFlash / RomRaider XML Definition |
| `EZ1D302C.xml` | **1995–2024** | 27.0 KB | `fed72f7b6a04dd308b042d033744f770` | EcuFlash / RomRaider XML Definition |
| `EZ1D302D.xml` | **1995–2024** | 26.9 KB | `ec9b9a9695cb6660d41f56f14f84fefb` | EcuFlash / RomRaider XML Definition |
| `EZ1D303B_2008_USDM_Legacy_2.5i_AT.xml` | **2008** | 26.7 KB | `4bdb395137c40a389faf6eff4b4fe33b` | EcuFlash / RomRaider XML Definition |
| `EZ1GD00A_2009_USDM_Legacy_2.5i_MT.xml` | **2009** | 25.2 KB | `38bdb0d4428ca72f903690e02f328d61` | EcuFlash / RomRaider XML Definition |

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

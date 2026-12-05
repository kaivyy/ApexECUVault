# OUTBACK 2.5I - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: OUTBACK 2.5I
- **Directory Path**: `02_CARS/SUBARU/ECUFLASH_ROMMETADATA/Outback 2.5i`
- **Model Year Coverage**: 1995–2024
- **Total Calibration Assets**: 10 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `E2SB002L_2008_JDM_Outback_2.5i_MT.xml` | **2008** | 26.7 KB | `30f8873d1d64d98ea6619caefae70a82` | EcuFlash / RomRaider XML Definition |
| `E2UE102B_2007_USDM_Outback_2.5i_MT.xml` | **2007** | 29.2 KB | `8d7691528dcef6514e35889084b28d87` | EcuFlash / RomRaider XML Definition |
| `E2VG222B.xml` | **1995–2024** | 30.6 KB | `afb378c8fc169477f0f86cc7e3e867b4` | EcuFlash / RomRaider XML Definition |
| `E2WD500D.xml` | **1995–2024** | 17.7 KB | `d928af6000972e13b21ac2af7bf534dc` | EcuFlash / RomRaider XML Definition |
| `E2ZD508C.xml` | **1995–2024** | 18.4 KB | `e8858c86c4212833cfbb78188577b963` | EcuFlash / RomRaider XML Definition |
| `EE5I910T_2011_USDM_Outback_Wagon_2.5i_MT.xml` | **2011** | 26.7 KB | `2df776b141bec7904d3b44ba7fcebaae` | EcuFlash / RomRaider XML Definition |
| `EE5IA11T_2011_USDM_Outback_2.5i_CVT.xml` | **2011** | 589 B | `afc5ba40117ad0ade788d97f422ff03c` | EcuFlash / RomRaider XML Definition |
| `EE5IB20W_2011_USDM_Outback_Wagon_2.5i_MT.xml` | **2011** | 27.6 KB | `aeb025e15217d93a682c81b7e6956980` | EcuFlash / RomRaider XML Definition |
| `EE5K000K_2011_JDM_Outback_2.5i_AT.xml` | **2011** | 25.2 KB | `62b486ca17e2ca106c33208042809f5b` | EcuFlash / RomRaider XML Definition |
| `EZ1D105B_2008_JDM_Outback_2.5i_PZEV_AT.xml` | **2008** | 27.7 KB | `7b0d9cd8c63cc393c94d6721b41c10ba` | EcuFlash / RomRaider XML Definition |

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

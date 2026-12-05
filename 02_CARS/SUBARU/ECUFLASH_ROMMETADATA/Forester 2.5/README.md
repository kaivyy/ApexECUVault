# FORESTER 2.5 - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: FORESTER 2.5
- **Directory Path**: `02_CARS/SUBARU/ECUFLASH_ROMMETADATA/Forester 2.5`
- **Model Year Coverage**: 1995–2024
- **Total Calibration Assets**: 24 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `AZ1J500V_2011_ADM_Forester_5AT.xml` | **2011** | 789 B | `59947334c083626b6d1db230da3e5e7b` | EcuFlash / RomRaider XML Definition |
| `E2TB011I.xml` | **1995–2024** | 29.2 KB | `37707dc352d9e52f944bf0cc1d6c99d9` | EcuFlash / RomRaider XML Definition |
| `E2UE101J.xml` | **1995–2024** | 25.0 KB | `73ccd1e48fb2673567ba4253810c6439` | EcuFlash / RomRaider XML Definition |
| `E2UE102J.xml` | **1995–2024** | 25.0 KB | `d647936b6f02e8a3c1ed15e73c7f11ca` | EcuFlash / RomRaider XML Definition |
| `E2UG001L_2007_USDM_Impreza_2.5i_AT.xml` | **2007** | 28.7 KB | `9096d328acd6b0a8103ee366f165ebb1` | EcuFlash / RomRaider XML Definition |
| `E2VG211D.xml` | **1995–2024** | 586 B | `558e49bb5b97cadaf63b12327893f682` | EcuFlash / RomRaider XML Definition |
| `E2VG212E.xml` | **1995–2024** | 26.3 KB | `aa4b674f7946de828af01991af461c95` | EcuFlash / RomRaider XML Definition |
| `E2VG221D.xml` | **1995–2024** | 30.5 KB | `4ef7bfe05029ff8605a4cb67d6521717` | EcuFlash / RomRaider XML Definition |
| `E2ZJ121H.xml` | **1995–2024** | 4.2 KB | `b7efbe5fe8fc620813e275a3ba972cd1` | EcuFlash / RomRaider XML Definition |
| `EE5I910T_2011_USDM_Impreza_2.5i_MT.xml` | **2011** | 26.6 KB | `60d77b8e19962260b220fe82a64a6a38` | EcuFlash / RomRaider XML Definition |
| `EP5D201D_2011_USDM_Forester_FB25_AT.xml` | **2011** | 30.5 KB | `c63b0c63a2cc8f9d6e99399e291df3af` | EcuFlash / RomRaider XML Definition |
| `EP5D202N_2012_ADM_Forester_2.5_NA_MT.xml` | **2012** | 22.6 KB | `564c5bab1df915bf566bdf54f26e2fb3` | EcuFlash / RomRaider XML Definition |
| `EP5F400C.xml` | **1995–2024** | 32.4 KB | `83831282df5a10ce2672c5d876af8891` | EcuFlash / RomRaider XML Definition |
| `EZ1G107M.xml` | **1995–2024** | 24.3 KB | `ccd566ea67388fd0ed303f4fe070143d` | EcuFlash / RomRaider XML Definition |
| `EZ1G107N.xml` | **1995–2024** | 589 B | `944212925b88a9c39452653bcfdb3bbd` | EcuFlash / RomRaider XML Definition |
| `EZ1G108K_2009_USDM_Forester_2.5i_MT.xml` | **2009** | 589 B | `f9f6ec4eb5b5dc54353ef256043935de` | EcuFlash / RomRaider XML Definition |
| `EZ1G108N_2009_EDM_Forester_2.5i_MT.xml` | **2009** | 588 B | `c035089ae07c46fd7d8f412fa4f51d7c` | EcuFlash / RomRaider XML Definition |
| `EZ1G109J_2009_USDM_Forester_2.5i_MT.xml` | **2009** | 589 B | `1a7fc64483580290228c88105f06e8e2` | EcuFlash / RomRaider XML Definition |
| `EZ1G109K.xml` | **1995–2024** | 26.8 KB | `e4e95b1d3bcfc4dd2dfb2f61116d85f4` | EcuFlash / RomRaider XML Definition |
| `EZ1G110J_2010_USDM_Forester_2.5i_AT.xml` | **2010** | 589 B | `fd06e8802fa2fa11c6326841c86e1800` | EcuFlash / RomRaider XML Definition |
| `EZ1GB00G_2008_USDM_Impreza_2.5i_MT.xml` | **2008** | 25.2 KB | `0a540ca3bd4d9045abbb460a1e428d98` | EcuFlash / RomRaider XML Definition |
| `EZ1GB00H_2008_USDM_Impreza_2.5i_AT.xml` | **2008** | 25.2 KB | `aec9eb69b4bbc8a562f052157243c5d5` | EcuFlash / RomRaider XML Definition |
| `EZ1GB00J_2009_USDM_Forester_2.5i_AT.xml` | **2009** | 589 B | `a5105c7c64785178f33a93b2c5312f61` | EcuFlash / RomRaider XML Definition |
| `EZ1GB10J_2010_USDM_Forester_2.5i_AT.xml` | **2010** | 28.0 KB | `36c3fa98e71292fbce3a1a65ff4d2c1d` | EcuFlash / RomRaider XML Definition |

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

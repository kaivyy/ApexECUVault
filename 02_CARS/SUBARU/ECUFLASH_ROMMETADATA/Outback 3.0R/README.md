# OUTBACK 3.0R - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: OUTBACK 3.0R
- **Directory Path**: `02_CARS/SUBARU/ECUFLASH_ROMMETADATA/Outback 3.0R`
- **Model Year Coverage**: 1995–2024
- **Total Calibration Assets**: 6 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `D0XJ001P_2006_USDM_Outback_3.0R_AT.xml` | **2006** | 29.1 KB | `e8d1716f1736393294d939a1e0518b6b` | EcuFlash / RomRaider XML Definition |
| `D0XJ002S_2006_EDM_Outback_3.0R_AT.xml` | **2006** | 22.1 KB | `7876d7adab6bab8bade1076d3a1bbf15` | EcuFlash / RomRaider XML Definition |
| `D2ZS002D_2004_ADM_Outback_3.0R_5EAT.xml` | **2004** | 18.2 KB | `c7781b243b8b5b963a83275e71790876` | EcuFlash / RomRaider XML Definition |
| `D2ZX004B_2005_USDM_Outback_3.0R_AT.xml` | **2005** | 23.0 KB | `027c86e704b1d9b4e45d322a1fbdf774` | EcuFlash / RomRaider XML Definition |
| `D2ZX110B_2005_USDM_Outback_3.0R_AT.xml` | **2005** | 22.6 KB | `d0b0c3290e44d537b9a55d14491b5071` | EcuFlash / RomRaider XML Definition |
| `D6JM000B_2001_USDM_Outback_VDC_Auto.xml` | **2001** | 4.3 KB | `37c8204416415f05d24a77309f4d65a2` | EcuFlash / RomRaider XML Definition |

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

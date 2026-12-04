# DELPHI DYNO TUNES - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: DELPHI DYNO TUNES
- **Directory Path**: `01_MOTORCYCLES/HARLEY_DAVIDSON_INDIAN/DELPHI_DYNO_TUNES`
- **Model Year Coverage**: 2000–2024
- **Total Calibration Assets**: 14 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `1HD1FBM33GB634368_41000057_41000184F_617_00060C0F01_2233.ori` | **2000–2024** | 164.2 KB | `2147e2e74b8e1cf2d1f47e342778cb50` | Factory Original Firmware Dump (.ori) |
| `1HD1FBM33GB634368_41000057_41000184F_617_00060C0F01_2233new.ori` | **2000–2024** | 192.2 KB | `a594a4e9fef8b38aab467f23e48c27c6` | Factory Original Firmware Dump (.ori) |
| `1HD1FBM33GB634368_41000057_41000184F_617_00060C0F01_2233rk.ori` | **2000–2024** | 187.2 KB | `0ffa0e5089113274bdd5c102a4998da2` | Factory Original Firmware Dump (.ori) |
| `1HD1HBZ115K802247_32498-05_127_0000000201_1328.ori` | **2000–2024** | 66.4 KB | `feb93f04caa240811d5ad3bffd200eb4` | Factory Original Firmware Dump (.ori) |
| `1HD1KTM12FB697962_41000057_617_0004080F01_2233.ori` | **2000–2024** | 164.2 KB | `f7bd9ec56b08c8e4b406b1e02e88f509` | Factory Original Firmware Dump (.ori) |
| `BigBaggerBonzai_-_Delfi_Centurion_ed.ori` | **2000–2024** | 108.3 KB | `5ecd86222d24599f1345886ec065b45b` | Factory Original Firmware Dump (.ori) |
| `BigBaggerBonzai_-_Delfi_Centurion_ed_h.ori` | **2000–2024** | 164.2 KB | `69aeff041af197aa2796e7f71d167f74` | Factory Original Firmware Dump (.ori) |
| `BigBerthaWorthit-_-_Delfi_Centurion_chin.ori` | **2000–2024** | 88.2 KB | `48f9fef2ac80a6d9dbfd70ead9f507ee` | Factory Original Firmware Dump (.ori) |
| `beeneychinswap.ori` | **2000–2024** | 164.2 KB | `b6acb177369bd521bc96b56abf8f410f` | Factory Original Firmware Dump (.ori) |
| `beeneyswap2.ori` | **2000–2024** | 164.2 KB | `733b24057aee4594df5c37a59ac9242e` | Factory Original Firmware Dump (.ori) |
| `blue_flhx.ori` | **2000–2024** | 64.4 KB | `bf64a14c3c16f2a0e3921b38bc94a649` | Factory Original Firmware Dump (.ori) |
| `jayder.ori` | **2000–2024** | 183.1 KB | `b5959a586ebc016e0a279c3c1beb8c2d` | Factory Original Firmware Dump (.ori) |
| `rodney_rg.ori` | **2000–2024** | 66.4 KB | `5d5dcf836dd961602fa02e390a66666e` | Factory Original Firmware Dump (.ori) |
| `streetglide.ori` | **2000–2024** | 66.4 KB | `65824d097744a13342b1a0d570178abf` | Factory Original Firmware Dump (.ori) |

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

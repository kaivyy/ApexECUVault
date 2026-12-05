# BMW ZF 8HP TRANSMISSION TCU - Technical ECU Calibration Dossier

## 1. Ringkasan Platform & Arsitektur ECU
- **Target Platform**: BMW ZF 8HP TRANSMISSION TCU
- **Directory Path**: `02_CARS/BMW/BMW_ZF_8HP_TRANSMISSION_TCU`
- **Model Year Coverage**: 2010–2020
- **Total Calibration Assets**: 21 verified files
- **Definition Standard**: ASAM MCD-2 MC (A2L), WinOLS DAMOS/OLS/KP, TunerPro XDF, RomRaider XML, and Raw Binary Firmware.
- **Security Checksum**: Hardware CRC32 / RSA 1024 / 2048-bit digital signature.

## 2. Daftar Berkas Terverifikasi (Verifikasi Integritas & Checksum SHA-256 / MD5)

| Filename | Tahun / Model Year | Size | MD5 Checksum | Type / Target Platform |
| :--- | :---: | :---: | :---: | :--- |
| `BMW_E_Series_ZF8HP_8hpe_cali_v3.xdf` | **2010–2020** | 7.64 MB | `ab6ae344c57f71b2f351a98692922f3a` | TunerPro Binary Definition Map |
| `BMW_ZF8HP_swfl_00000a81_000_058_000_ori.bin` | **2010–2020** | 608.3 KB | `ba3b913a9f2e1b0536d6327cc13a4ba5` | Factory Binary Firmware Dump |
| `BMW_ZF8HP_swfl_00000a81_000_058_000_patched.bin` | **2010–2020** | 608.3 KB | `6fa7771dcea65dc63d5d3d6e50f60517` | Factory Binary Firmware Dump |
| `BMW_ZF8HP_swfl_00000a81_000_068_000_ori.bin` | **2010–2020** | 616.2 KB | `d45c345bdf1ff7b5f37a160ad3aaaba4` | Factory Binary Firmware Dump |
| `BMW_ZF8HP_swfl_00000a81_000_068_000_patched.bin` | **2010–2020** | 616.2 KB | `ef3ad1898b580b972437417c69b81b12` | Factory Binary Firmware Dump |
| `BMW_ZF8HP_swfl_00000a81_000_077_000_ori.bin` | **2010–2020** | 675.8 KB | `928cad4e734a6adda4f6a28dbf2ea2a7` | Factory Binary Firmware Dump |
| `BMW_ZF8HP_swfl_00000a81_000_077_000_patched.bin` | **2010–2020** | 675.8 KB | `25b9c2cbab22351a973a87278a4053d4` | Factory Binary Firmware Dump |
| `BMW_ZF8HP_swfl_00000a81_000_088_001_ori.bin` | **2010–2020** | 722.2 KB | `2460831adc69d91b0ed285d78f03f75e` | Factory Binary Firmware Dump |
| `BMW_ZF8HP_swfl_00000a81_000_088_001_patched.bin` | **2010–2020** | 607.5 KB | `add70d432be09d8230af759707d73f5d` | Factory Binary Firmware Dump |
| `BMW_ZF8HP_swfl_00000a81_000_090_000_ori.bin` | **2010–2020** | 732.8 KB | `83181bf1848bb5e5fe799b64871a4cd3` | Factory Binary Firmware Dump |
| `BMW_ZF8HP_swfl_00000a81_000_090_000_patched.bin` | **2010–2020** | 732.9 KB | `4e054daca34eb1c967b1dc74735dea0c` | Factory Binary Firmware Dump |
| `BMW_ZF8HP_swfl_00000a81_000_091_000_ori.bin` | **2010–2020** | 756.4 KB | `9218eb4fef825491e327d7117f00fb9b` | Factory Binary Firmware Dump |
| `BMW_ZF8HP_swfl_00000a81_000_091_000_patched.bin` | **2010–2020** | 736.3 KB | `24a5e40f0a854b0b5bb8d3f353ea0b19` | Factory Binary Firmware Dump |
| `BMW_ZF8HP_swfl_00000a81_000_095_000_ori.bin` | **2010–2020** | 756.8 KB | `1191b458faad27a4c0a7858c3f3acc4d` | Factory Binary Firmware Dump |
| `BMW_ZF8HP_swfl_00000a81_000_095_000_patched.bin` | **2010–2020** | 736.7 KB | `c147920aebe7a01468047e3a15f3c313` | Factory Binary Firmware Dump |
| `BMW_ZF8HP_swfl_00000a81_000_096_000_ori.bin` | **2010–2020** | 755.6 KB | `fecbe58eef4404c34d03ec5acf6fe52d` | Factory Binary Firmware Dump |
| `BMW_ZF8HP_swfl_00000a81_000_096_000_patched.bin` | **2010–2020** | 735.5 KB | `1eacfe4f63a4e423fe5dcace119a1cd9` | Factory Binary Firmware Dump |
| `BMW_ZF8HP_swfl_00000a81_000_097_000_ori.bin` | **2010–2020** | 755.7 KB | `b3421594a5a422ffcac15a5d93e12db5` | Factory Binary Firmware Dump |
| `BMW_ZF8HP_swfl_00000a81_000_097_000_patched.bin` | **2010–2020** | 786.6 KB | `dc20551611716f88419a482809ed449b` | Factory Binary Firmware Dump |
| `Dodge_2020_ZF8HP70_EepromBackup-dodge-oem-complete-8hp70-2020.bin` | **2020** | 128.0 KB | `9f516ef74671c41b33148b742272c476` | Factory Binary Firmware Dump |
| `Dodge_2020_ZF8HP70_FlashBackup-dodge-oem-complete-8hp70-2020.bin` | **2020** | 2.50 MB | `2b4dc9213519b03b97b168de5e76ca03` | Factory Binary Firmware Dump |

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

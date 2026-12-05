# ⚡ ApexECUVault

<p align="center">
  <img src="https://img.shields.io/badge/Status-100%25%20Authentic%20Verified-success?style=for-the-badge&logo=shield" alt="Status" />
  <img src="https://img.shields.io/badge/Binary%20Dumps-8,876%20Files-blue?style=for-the-badge&logo=microchip" alt="BIN Dumps" />
  <img src="https://img.shields.io/badge/TunerPro%20XDF-3,045%20Maps-orange?style=for-the-badge&logo=gauge" alt="TunerPro XDFs" />
  <img src="https://img.shields.io/badge/A2L%20%2F%20KP%20%2F%20OLS-1,073%20Defs-red?style=for-the-badge&logo=code" alt="Pro Definitions" />
  <img src="https://img.shields.io/badge/EcuFlash%20XML-2,091%20Defs-green?style=for-the-badge&logo=xml" alt="EcuFlash XML" />
  <img src="https://img.shields.io/badge/Total%20Assets-15,085%20Files-purple?style=for-the-badge&logo=database" alt="Total Assets" />
  <img src="https://img.shields.io/badge/Dossiers-301%20READMEs%20(100%25)-teal?style=for-the-badge&logo=readme" alt="README Coverage" />
</p>

<p align="center">
  <b>The Premier Open-Source Automotive & Motorcycle ECU Calibration Vault</b><br>
  <i>Factory Binary Dumps • TunerPro XDF Maps • ASAM ASAP2 A2L • WinOLS DAMOS/KP/OLS • EcuFlash XML • Honda RWD Packages</i>
</p>

---

## 🏎️ Overview & Mission

**ApexECUVault** is a globally deduplicated (SHA-256 unique), high-integrity master repository of factory original binary dumps (`.bin`, `.ori`, `.rom`, `.hex`, `.s19`, `.rwd`, `.mpc`, `.fls`, `.epr`, `.e2p`, `.bck`) paired with **TunerPro XDF definition maps**, **ASAM ASAP2 (`.a2l`)**, **WinOLS DAMOS / Map Packs (`.dam`, `.kp`, `.ols`)**, and **EcuFlash / RomRaider XML definitions**.

### 🛡️ The Zero-Synthetic Standard
* **100.00% Genuine Hardware Reads**: Every binary file originates from an authentic physical memory read (EPROM, Flash, TriCore, AURIX, Renesas RL78/SH705x/SH725xx, or Motorola MCU).
* **Global SHA-256 Deduplication & Audit Verified**: Audited continuously with `check_ecu_bins.py` — zero duplicate ROM payloads, zero blank `0xFF`/`0x00` filler dumps, zero disguised image/archive files.
* **100% Dossier Coverage (0 Phantom References)**: Every asset directory contains a verified `README.md` technical dossier with MD5 checksums, byte sizes, and Model Year ranges.
* **Master Definition Catalog**: [`DAFTAR_DEFINISI_DAMOS_A2L_KP_OLS_TERVERIFIKASI.md`](DAFTAR_DEFINISI_DAMOS_A2L_KP_OLS_TERVERIFIKASI.md)
* **Verified BIN & XDF Pairs Matrix**: [`DAFTAR_PASANGAN_BIN_XDF_TERVERIFIKASI.md`](DAFTAR_PASANGAN_BIN_XDF_TERVERIFIKASI.md)
* **Verified DAMOS / A2L / .KP / .OLS Pairs Matrix**: [`DAFTAR_PASANGAN_BIN_DAMOS_A2L_KP_TERVERIFIKASI.md`](DAFTAR_PASANGAN_BIN_DAMOS_A2L_KP_TERVERIFIKASI.md)
* **Modern ECU & TCU Coverage Matrix (Available vs Missing)**: [`STATUS_CAKUPAN_ECU_TCU_MODERN.md`](STATUS_CAKUPAN_ECU_TCU_MODERN.md)
* **Category Indexes**: [`02_CARS/README.md`](02_CARS/README.md) · [`01_MOTORCYCLES/README.md`](01_MOTORCYCLES/README.md) · [`00_TOOLS_AND_CHECKSUM_ENGINES/README.md`](00_TOOLS_AND_CHECKSUM_ENGINES/README.md)

---

## 📊 Vault Statistics at a Glance

| Asset Category | File Count | Storage Size | Description & Standards |
| :--- | :---: | :---: | :--- |
| **📦 Factory Binary Firmware & Dumps** | **8,876** | ~9.73 GB | Raw factory ROMs, Flash, MPC, EEPROM, and TCU dumps (`.bin` 4,155, `.rwd` 2,422, `.ori` 1,651, `.hex` 541, `.s19` 30, `.std` 27, `.tun` 16, `.mod` 12, `.mpc` 7, `.rom` 4, `.epr` 2, `.sgo` 2, `.bck` 2, `.ctz` 1, `.0pa` 1, `.e2p` 1, `.pak` 1, `.fls` 1) |
| **🗺️ TunerPro & Logging Definitions** | **3,045** | ~3.04 GB | 2D/3D calibration tables and ME7Logger maps (`.xdf`, `.ecu`, `.adx`) |
| **📑 ASAM ASAP2 & WinOLS Definitions** | **1,073** | ~1.06 GB | Industry-standard definitions (`.a2l` 990, `.ols` 46, `.kp` 25, `.dam` 12) |
| **📋 EcuFlash & RomRaider Definitions** | **2,091** | ~265.4 MB | Open-source XML definitions for Subaru, Mitsubishi, BMW, Nissan, Mazda, and Honda (`.xml`) |
| **TOTAL MANAGED CALIBRATION ASSETS** | **15,085** | **~14.08 GB** | **100% Genuine Physical Files • 301 Dossiers • 0 Phantoms • 0 Unregistered Assets** |

---

## 🏁 Featured Platform Collections

* **VAG Bosch MG1CS002 (2.0/3.0 TFSI)** ([`02_CARS/VAG_AUDI_VOLKSWAGEN/AUDI_VW_MG1CS002_TFSI`](02_CARS/VAG_AUDI_VOLKSWAGEN/AUDI_VW_MG1CS002_TFSI)) — `2018–2025` · **3 files** (2 Firmware + 1 A2L/KP/DAM/OLS)
* **VAG Bosch MD1CP004 (3.0 TDI)** ([`02_CARS/VAG_AUDI_VOLKSWAGEN/AUDI_VW_MD1CP004_TDI`](02_CARS/VAG_AUDI_VOLKSWAGEN/AUDI_VW_MD1CP004_TDI)) — `2018–2024` · **2 files** (2 Firmware)
* **VAG Bosch AL551 / ZF8HP TCU** ([`02_CARS/VAG_AUDI_VOLKSWAGEN/BOSCH_AL551_ZF8HP_TCU`](02_CARS/VAG_AUDI_VOLKSWAGEN/BOSCH_AL551_ZF8HP_TCU)) — `2012–2018` · **1 files** (1 A2L/KP/DAM/OLS)
* **VAG Simos 18.1 / 18.10 (EA888 Gen3)** ([`02_CARS/VAG_AUDI_VOLKSWAGEN/SIMOS_18_EA888_GEN3_GOLF_R_GTI_S3`](02_CARS/VAG_AUDI_VOLKSWAGEN/SIMOS_18_EA888_GEN3_GOLF_R_GTI_S3)) — `2014–2020` · **37 files** (26 Firmware + 11 XDF/ECU)
* **VAG Simos 8.5 (3.0 TFSI)** ([`02_CARS/VAG_AUDI_VOLKSWAGEN/AUDI_VW_SIMOS85_30TFSI`](02_CARS/VAG_AUDI_VOLKSWAGEN/AUDI_VW_SIMOS85_30TFSI)) — `2010–2017` · **1 files** (1 A2L/KP/DAM/OLS)
* **VAG Temic DQ250 & DQ400E TCU** ([`02_CARS/VAG_AUDI_VOLKSWAGEN/VAG_TEMIC_DQ250_DSG_TCU`](02_CARS/VAG_AUDI_VOLKSWAGEN/VAG_TEMIC_DQ250_DSG_TCU)) — `2004–2020` · **67 files** (63 Firmware + 3 XDF/ECU + 1 XML)
* **VAG Siemens PCR2.1 & PPD1.x TDI** ([`02_CARS/VAG_AUDI_VOLKSWAGEN/VAG_SIEMENS_PCR2_1_TDI`](02_CARS/VAG_AUDI_VOLKSWAGEN/VAG_SIEMENS_PCR2_1_TDI)) — `2005–2015` · **39 files** (21 Firmware + 18 A2L/KP/DAM/OLS)
* **BMW MSV80 / MSV70 / MSS70 / MSD80 / MSD81 / MSD85** ([`02_CARS/BMW/BMW_MSV80_N52_N53`](02_CARS/BMW/BMW_MSV80_N52_N53)) — `2005–2013` · **3 files** (3 Firmware)
* **Toyota Denso 1GD/2GD (89663-F0284) & 2KD** ([`02_CARS/TOYOTA_DAIHATSU/INNOVA_REBORN_FORTUNER_VRZ_1GD_2GD`](02_CARS/TOYOTA_DAIHATSU/INNOVA_REBORN_FORTUNER_VRZ_1GD_2GD)) — `2004–2026` · **5 files** (1 Firmware + 4 XDF/ECU)
* **Isuzu Denso SH7058 Diesel** ([`02_CARS/ISUZU/ISUZU_DENSO_SH7058_DIESEL`](02_CARS/ISUZU/ISUZU_DENSO_SH7058_DIESEL)) — `2007–2016` · **1 files** (1 Firmware)
* **Subaru DIT (FA20DIT / FA24DIT / FB16DIT)** ([`02_CARS/SUBARU/SUBARU_DIT_FA20_FA24_FB16_DEFS`](02_CARS/SUBARU/SUBARU_DIT_FA20_FA24_FB16_DEFS)) — `2014–2024` · **570 files** (570 XML)
* **Mercedes-AMG A45/CLA45 MED17.7.2** ([`02_CARS/MERCEDES_BENZ/AMG_45_M133_MED17_7_2`](02_CARS/MERCEDES_BENZ/AMG_45_M133_MED17_7_2)) — `2013–2019` · **4 files** (4 Firmware)
* **BMW B48 / B58 Gen1 & Gen2 (MG1CS003/024)** ([`02_CARS/BMW/B48_B58_GEN1_GEN2_A2L_XDF`](02_CARS/BMW/B48_B58_GEN1_GEN2_A2L_XDF)) — `2015–2025` · **1,598 files** (140 Firmware + 616 XDF/ECU + 842 A2L/KP/DAM/OLS)
* **BMW S58 M3/M4 G80/G82 (MG1CS024)** ([`02_CARS/BMW/S58_M3_M4_G80_G82_A2L_XDF`](02_CARS/BMW/S58_M3_M4_G80_G82_A2L_XDF)) — `2020–2026` · **790 files** (22 Firmware + 693 XDF/ECU + 75 A2L/KP/DAM/OLS)
* **BMW M57 EDC15C4 & EDC16/EDC17CP02/CP09** ([`02_CARS/BMW/BMW_M57_EDC15C4`](02_CARS/BMW/BMW_M57_EDC15C4)) — `1998–2014` · **64 files** (61 Firmware + 3 A2L/KP/DAM/OLS)
* **BMW E60 M5 MSS65 V10 & MSS60 V8** ([`02_CARS/BMW/M_POWER_MSS65_M5_V10`](02_CARS/BMW/M_POWER_MSS65_M5_V10)) — `2005–2013` · **21 files** (18 Firmware + 1 XDF/ECU + 2 A2L/KP/DAM/OLS)
* **BMW ZF 6HP / 8HP TCU & GS20** ([`02_CARS/BMW/BMW_ZF_8HP_TRANSMISSION_TCU`](02_CARS/BMW/BMW_ZF_8HP_TRANSMISSION_TCU)) — `2002–2020` · **21 files** (20 Firmware + 1 XDF/ECU)
* **Renault / Nissan / Dacia EDC17C84** ([`02_CARS/EUROPEAN_OTHER/RENAULT_NISSAN_DACIA_EDC17C84`](02_CARS/EUROPEAN_OTHER/RENAULT_NISSAN_DACIA_EDC17C84)) — `2015–2022` · **3 files** (3 Firmware)
* **PSA Peugeot / Citroen EDC15 / EDC16C34** ([`02_CARS/EUROPEAN_OTHER/PSA_PEUGEOT_CITROEN_HDI_EDC15_EDC16`](02_CARS/EUROPEAN_OTHER/PSA_PEUGEOT_CITROEN_HDI_EDC15_EDC16)) — `1999–2012` · **266 files** (264 Firmware + 2 A2L/KP/DAM/OLS)
* **Hyundai / Kia SIM2K-250 / SIM2K-260** ([`02_CARS/HYUNDAI_KIA/SIM2K_250_260_HYUNDAI_KIA_N_PERFORMANCE`](02_CARS/HYUNDAI_KIA/SIM2K_250_260_HYUNDAI_KIA_N_PERFORMANCE)) — `2019–2024` · **17 files** (9 Firmware + 8 XDF/ECU)
* **GM LS V8 P01/P59 & Gen4/Gen5 E38/E67/E92** ([`02_CARS/GM_CHEVROLET/GM_LS_V8_P01_P59_CORVETTE_CAMARO_SILVERADO`](02_CARS/GM_CHEVROLET/GM_LS_V8_P01_P59_CORVETTE_CAMARO_SILVERADO)) — `1999–2020` · **46 files** (10 Firmware + 36 XDF/ECU)
* **ASEAN Toyota Denso 2KD / 1NR / 1NZ / 1GR** ([`02_CARS/TOYOTA_DAIHATSU/INNOVA_FORTUNER_HILUX_DIESEL_2KD`](02_CARS/TOYOTA_DAIHATSU/INNOVA_FORTUNER_HILUX_DIESEL_2KD)) — `2004–2021` · **10 files** (6 Firmware + 4 XDF/ECU)

---

## 📜 License & Disclaimers

All calibrations, definition files, and reverse engineering documents in this repository are published for **educational, diagnostic, research, and motorsports engineering purposes only**. Modifying engine or transmission parameters may affect emissions compliance, powertrain warranty, and vehicle safety. Always adhere to local road traffic and emissions regulations.

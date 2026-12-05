# 📋 Status Cakupan ECU & TCU Modern (`ApexECUVault`)

> **Status Verifikasi**: 100% Diaudit Langsung terhadap Berkas Fisik di Disk (`15.085` berkas terkelola · `301` dossier · **Zero Synthetic**)
> **Indeks Katalog**: [`README.md`](README.md) · [`DAFTAR_PASANGAN_BIN_DAMOS_A2L_KP_TERVERIFIKASI.md`](DAFTAR_PASANGAN_BIN_DAMOS_A2L_KP_TERVERIFIKASI.md) · [`DAFTAR_PASANGAN_BIN_XDF_TERVERIFIKASI.md`](DAFTAR_PASANGAN_BIN_XDF_TERVERIFIKASI.md)

Dokumen ini mendata status ketersediaan **SUDAH ADA (`✅ ADA`)** dan **BELUM ADA (`❌ BELUM ADA`)** secara transparan untuk daftar arsitektur ECU/TCU Bosch, Siemens/Continental, Temic, Denso, Delphi, Kefico, dan ACDelco.

---

## Ringkasan Cakupan Cepat

| Grup Pabrikan | Total Daftar Target | Sudah Ada di Vault | Belum Tersedia Secara Terbuka |
| :--- | :---: | :---: | :---: |
| **1A. Bosch Legacy / Motronic & MSA15** | 4 | **4 / 4** (`100%`) | 0 |
| **1B. Bosch EDC15 & EDG15 (Diesel)** | 11 keluarga (20 entri) | **4 keluarga** (`EDC15C2`, `EDC15C4`, `EDC15C7`, `EDC15P`) | 7 keluarga (`EDC15C3/C5/C6/C9/C11/M`, `EDG15C5`) |
| **1C. Bosch EDC16 (Diesel)** | 13 keluarga (21 entri) | **10 keluarga** (`C9/C31/C34/C35/C39/CP34/CP35/U1/U31/U34`) | 3 keluarga (`EDC16C2`, `EDC16CP31`, `EDC16CP36`) |
| **1D. Bosch EDC17 (Diesel)** | 35 keluarga (41 entri) | **8 keluarga** (`C08/C19/C46/C57/CP02/CP04/CP09/CP14`) + bonus `C84`, `CV44/CV54` | 27 keluarga |
| **1E. Bosch MD1 & Toyota Gen 4 (Diesel)** | 15 keluarga (27 entri) | **1 keluarga** (`MD1CP004`) | 14 keluarga + Toyota `Gen 4 Diesel` |
| **1F. Bosch MG1 (Petrol)** | 10 keluarga | **4 keluarga** (`MG1CS003/024/049/201`) + bonus `MG1CS002` | 6 keluarga (`MG1CP*`, `MG1CS100/701`) |
| **1G. Bosch TCU** | 8 keluarga (10 entri) | **3 keluarga** (`AL551`, `DQ500`, `ZF 8HP`) | 5 keluarga (`AL450/552/651`, `DQ380/381`) |
| **2. Siemens / Continental** | 9 keluarga (11 entri) | **6 keluarga** (`MS43`, `MSD80/81/85`, `MSS70`, `MSV70/80`, `PCR 2.1`, `PPD 1.x`) | 0 keluarga (semua keluarga utama terwakili) |
| **3. Temic TCU** | 5 keluarga | **4 keluarga** (`DQ200`, `DQ250`, `DQ500`, `DL501`) + bonus `DQ400E` | 1 keluarga (`DL382`) |
| **4. Denso (Toyota / Volvo)** | 4 entri | **0 dari daftar** *(tersedia 1GD/2GD XDF & 2GD `89663-F0284` ORI + 2KD)* | `Gen 2/3 Diesel`, `Volvo VEA Gen 2` |
| **5. Delphi** | 2 entri | **0 dari daftar** *(tersedia Captiva `DCM3.7`)* | `DCM 3.5`, `DCM 6.2V` |
| **6. Kefico** | 2 entri | **0 dari daftar** *(tersedia `SIM2K-250`)* | `SIM2K-510` (Hyundai/Kia Diesel) |
| **7. Continental EV** | 1 entri | **0** | `ASG1` |
| **8. ACDelco** | 1 entri | **0 dari daftar** *(tersedia GM `E38/E67/E78/E92`)* | `ACDelco E98` |

---

## 1. Bosch

### A. Legacy / Petrol Motronic & MSA15 (4)
| Tipe ECU | Merek Target | Status | Firmware (BIN/ORI/HEX) | Mappack / Definisi | Direktori Vault |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **MSA15** | VAG (Diesel) | ✅ **ADA** | 2 `.bin` | — | [`02_CARS/VAG_AUDI_VOLKSWAGEN/VAG_TDI_EDC15_EDC16_ORIGINAL_BINS`](02_CARS/VAG_AUDI_VOLKSWAGEN/VAG_TDI_EDC15_EDC16_ORIGINAL_BINS) |
| **M5.2** | BMW (Petrol) | ✅ **ADA** | `.bin` (`BMW_540.bin`, `0261204467`) | `.ols`, `.dam` (`167_3000.DAM`, `M5.2.ols`) | [`02_CARS/BMW/BMW_CLASSIC_MOTRONIC`](02_CARS/BMW/BMW_CLASSIC_MOTRONIC) · [`02_CARS/BMW/BOSCH_MOTRONIC_M1_M3`](02_CARS/BMW/BOSCH_MOTRONIC_M1_M3) |
| **M5.2.1** | BMW (Petrol) | ✅ **ADA** | — | `.dam` (`M521.DAM`, `0900E.DAM`) | [`02_CARS/BMW/BOSCH_MOTRONIC_M1_M3`](02_CARS/BMW/BOSCH_MOTRONIC_M1_M3) |
| **ME7.2** | BMW (Petrol) | ✅ **ADA** | 13 `.bin`/`.hex` | 30 `.dam`/`.a2l`/`.ols`/`.xdf`/`.xml` | [`02_CARS/BMW/BMW_ME72_M62TU_V8`](02_CARS/BMW/BMW_ME72_M62TU_V8) |

### B. EDC15 & EDG15 — Diesel (11 Keluarga)
| Tipe ECU | Merek Target | Status | Firmware | Mappack / Definisi | Direktori Vault / Catatan |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **EDC15C2** | Citroen, Opel, Peugeot, Renault | ✅ **ADA** | `.bin` | — | [`02_CARS/EUROPEAN_OTHER/PSA_PEUGEOT_CITROEN_HDI_EDC15_EDC16`](02_CARS/EUROPEAN_OTHER/PSA_PEUGEOT_CITROEN_HDI_EDC15_EDC16) |
| **EDC15C3** | Nissan, Opel, Renault, Volvo | ❌ **BELUM ADA** | — | — | Belum ada label terverifikasi EDC15C3 |
| **EDC15C4** | BMW | ✅ **ADA** | 61 `.ori`/`.bin`/`.hex` | 3 `.ols`/`.dam`/`.a2l` | [`02_CARS/BMW/BMW_M57_EDC15C4`](02_CARS/BMW/BMW_M57_EDC15C4) |
| **EDC15C5** | Alfa Romeo, Fiat | ❌ **BELUM ADA** | — | — | Lihat file 512KB tanpa label di [`BOSCH_EDC15C_EDC16C39_ORIGINAL_DUMPS`](02_CARS/ALFA_ROMEO/BOSCH_EDC15C_EDC16C39_ORIGINAL_DUMPS) |
| **EDC15C6** | Mercedes | ❌ **BELUM ADA** | — | — | Belum ada sumber terbuka publik |
| **EDC15C7** | Alfa, Fiat, Opel | ✅ **ADA** | 2 `.ori` (`Opel_Astra_G_EDC15C7*`) | — | [`02_CARS/EUROPEAN_OTHER/OPEL_VAUXHALL_BOSCH_EDC16_ME7_DELCO`](02_CARS/EUROPEAN_OTHER/OPEL_VAUXHALL_BOSCH_EDC16_ME7_DELCO) |
| **EDC15C9** | Toyota | ❌ **BELUM ADA** | — | — | Belum ada sumber terbuka publik |
| **EDC15C11** | Volvo | ❌ **BELUM ADA** | — | — | Belum ada sumber terbuka publik |
| **EDC15M** | BMW, Opel / Vauxhall | ❌ **BELUM ADA** | — | — | Belum ada sumber terbuka publik |
| **EDC15P** | VAG | ✅ **ADA** | 1 `.ori` | 1 `.xdf` (`EDC15P_1.9TDI_PD_template.xdf`) | [`02_CARS/VAG_AUDI_VOLKSWAGEN/EDC15_VAG_TDI`](02_CARS/VAG_AUDI_VOLKSWAGEN/EDC15_VAG_TDI) · [`VAG_TDI_EDC15_EDC16_ORIGINAL_BINS`](02_CARS/VAG_AUDI_VOLKSWAGEN/VAG_TDI_EDC15_EDC16_ORIGINAL_BINS) |
| **EDG15C5** | Smart | ❌ **BELUM ADA** | — | — | Belum ada sumber terbuka publik |

### C. EDC16 — Diesel (13 Keluarga)
| Tipe ECU | Merek Target | Status | Firmware | Mappack / Definisi | Direktori Vault / Catatan |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **EDC16C2** | Mercedes | ❌ **BELUM ADA** | — | — | Belum ada sumber terbuka publik |
| **EDC16C9** | Alfa, Fiat, Opel / Vauxhall | ✅ **ADA** | 43 | — | [`02_CARS/EUROPEAN_OTHER/OPEL_VAUXHALL_BOSCH_EDC16_ME7_DELCO`](02_CARS/EUROPEAN_OTHER/OPEL_VAUXHALL_BOSCH_EDC16_ME7_DELCO) |
| **EDC16C31** | BMW, Honda, Mercedes, Volvo | ✅ **ADA** | 69 | 2 (`.ols`, `.xdf`) | [`02_CARS/BMW/EDC16_320D_330XD`](02_CARS/BMW/EDC16_320D_330XD) · [`BMW_COMMUNITY_BIN_XDF`](02_CARS/BMW/BMW_COMMUNITY_BIN_XDF) |
| **EDC16C34** | Ford, PSA | ✅ **ADA** | 44 | 2 (`.a2l` DAMOS) | [`02_CARS/EUROPEAN_OTHER/PSA_PEUGEOT_CITROEN_HDI_EDC15_EDC16`](02_CARS/EUROPEAN_OTHER/PSA_PEUGEOT_CITROEN_HDI_EDC15_EDC16) |
| **EDC16C35** | BMW | ✅ **ADA** | 24 | — | [`02_CARS/BMW/EDC16_320D_330XD`](02_CARS/BMW/EDC16_320D_330XD) · [`BMW_COMMUNITY_BIN_XDF`](02_CARS/BMW/BMW_COMMUNITY_BIN_XDF) |
| **EDC16C39** | Alfa, Fiat, Opel / Vauxhall | ✅ **ADA** | 142 | — | [`02_CARS/ALFA_ROMEO/BOSCH_EDC15C_EDC16C39_ORIGINAL_DUMPS`](02_CARS/ALFA_ROMEO/BOSCH_EDC15C_EDC16C39_ORIGINAL_DUMPS) · [`OPEL_VAUXHALL_BOSCH_EDC16_ME7_DELCO`](02_CARS/EUROPEAN_OTHER/OPEL_VAUXHALL_BOSCH_EDC16_ME7_DELCO) |
| **EDC16CP31** | Mercedes | ❌ **BELUM ADA** | — | — | Belum ada sumber terbuka publik |
| **EDC16CP34** | VAG | ✅ **ADA** | 19 | — | [`02_CARS/VAG_AUDI_VOLKSWAGEN/AUDI_Q7_42TDI_EDC16CP34`](02_CARS/VAG_AUDI_VOLKSWAGEN/AUDI_Q7_42TDI_EDC16CP34) · [`VAG_TDI_EDC15_EDC16_ORIGINAL_BINS`](02_CARS/VAG_AUDI_VOLKSWAGEN/VAG_TDI_EDC15_EDC16_ORIGINAL_BINS) |
| **EDC16CP35** | BMW | ✅ **ADA** | 11 | — | [`02_CARS/BMW/EDC16_320D_330XD`](02_CARS/BMW/EDC16_320D_330XD) · [`BMW_COMMUNITY_BIN_XDF`](02_CARS/BMW/BMW_COMMUNITY_BIN_XDF) |
| **EDC16CP36** | Mercedes | ❌ **BELUM ADA** | — | — | Belum ada sumber terbuka publik |
| **EDC16U1** | VAG | ✅ **ADA** | 2 | — | [`02_CARS/VAG_AUDI_VOLKSWAGEN/VAG_TDI_EDC15_EDC16_ORIGINAL_BINS`](02_CARS/VAG_AUDI_VOLKSWAGEN/VAG_TDI_EDC15_EDC16_ORIGINAL_BINS) |
| **EDC16U31** | VAG | ✅ **ADA** | 15 | — | [`02_CARS/VAG_AUDI_VOLKSWAGEN/VAG_TDI_EDC15_EDC16_ORIGINAL_BINS`](02_CARS/VAG_AUDI_VOLKSWAGEN/VAG_TDI_EDC15_EDC16_ORIGINAL_BINS) |
| **EDC16U34** | VAG | ✅ **ADA** | 18 | 3 (`.kp`, `.ols`) | [`02_CARS/VAG_AUDI_VOLKSWAGEN/PASSAT_1_9TDI_EDC16U34_WINOLS`](02_CARS/VAG_AUDI_VOLKSWAGEN/PASSAT_1_9TDI_EDC16U34_WINOLS) · [`SKODA_SEAT_TDI_TFSI_ORIGINAL_BINS`](02_CARS/VAG_AUDI_VOLKSWAGEN/SKODA_SEAT_TDI_TFSI_ORIGINAL_BINS) |

### D. EDC17 — Diesel (35 Keluarga)
| Tipe ECU | Merek Target | Status | Firmware | Mappack / Definisi | Direktori Vault / Catatan |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **EDC17C08** | Hyundai, Kia | ✅ **ADA** | 15 `.bin` | — | [`02_CARS/HYUNDAI_KIA/HYUNDAI_KIA_EDC17C08_CRDI`](02_CARS/HYUNDAI_KIA/HYUNDAI_KIA_EDC17C08_CRDI) |
| **EDC17C19** | Opel / Vauxhall | ✅ **ADA** | 1 `.ori` | — | [`02_CARS/EUROPEAN_OTHER/OPEL_VAUXHALL_BOSCH_EDC16_ME7_DELCO`](02_CARS/EUROPEAN_OTHER/OPEL_VAUXHALL_BOSCH_EDC16_ME7_DELCO) |
| **EDC17C46** | VAG | ✅ **ADA** | 1 `.bin` | — | [`02_CARS/VAG_AUDI_VOLKSWAGEN/VW_EDC17C46_20TDI`](02_CARS/VAG_AUDI_VOLKSWAGEN/VW_EDC17C46_20TDI) |
| **EDC17C57** | Hyundai, Kia | ✅ **ADA** | 40 `.bin` | 1 `.xdf` | [`02_CARS/HYUNDAI_KIA/SANTA_FE_TUCSON_2_2_CRDI`](02_CARS/HYUNDAI_KIA/SANTA_FE_TUCSON_2_2_CRDI) |
| **EDC17CP02** | BMW | ✅ **ADA** | 8 | 12 (`.a2l`) | [`02_CARS/BMW/EDC17_CP02_CP09_330D_530D_X5D`](02_CARS/BMW/EDC17_CP02_CP09_330D_530D_X5D) |
| **EDC17CP04** | VAG | ✅ **ADA** | 1 `.ori` | — | [`02_CARS/VAG_AUDI_VOLKSWAGEN/VAG_TDI_EDC15_EDC16_ORIGINAL_BINS`](02_CARS/VAG_AUDI_VOLKSWAGEN/VAG_TDI_EDC15_EDC16_ORIGINAL_BINS) |
| **EDC17CP09** | BMW | ✅ **ADA** | 1 | 11 (`.a2l`, `.ols`, `.xdf`) | [`02_CARS/BMW/EDC17_CP02_CP09_330D_530D_X5D`](02_CARS/BMW/EDC17_CP02_CP09_330D_530D_X5D) |
| **EDC17CP14** | VAG, Hyundai, Kia | ✅ **ADA** | 80 (22 VAG + 58 H/K) | — | [`02_CARS/VAG_AUDI_VOLKSWAGEN/BOSCH_EDC17CP14_2_0TDI`](02_CARS/VAG_AUDI_VOLKSWAGEN/BOSCH_EDC17CP14_2_0TDI) · [`HYUNDAI_KIA_EDC17CP14_CRDI`](02_CARS/HYUNDAI_KIA/HYUNDAI_KIA_EDC17CP14_CRDI) |
| **EDC17C84** *(Bonus)* | Renault, Nissan, Dacia | ✅ **ADA** | 3 | — | [`02_CARS/EUROPEAN_OTHER/RENAULT_NISSAN_DACIA_EDC17C84`](02_CARS/EUROPEAN_OTHER/RENAULT_NISSAN_DACIA_EDC17C84) |
| **EDC17CV44/CV54** *(Bonus)* | GAZ / Commercial Diesel | ✅ **ADA** | 55 `.bin` | — | [`02_CARS/EUROPEAN_OTHER/BOSCH_EDC17CV44_CV54`](02_CARS/EUROPEAN_OTHER/BOSCH_EDC17CV44_CV54) |
| **Lainnya (27 tipe)** | BMW/VAG/Fiat/Honda/MB/Volvo/FCA | ❌ **BELUM ADA** | — | — | `EDC17C06`, `C18`, `C41`, `C49`, `C50`, `C54`, `C56`, `C58`, `C59`, `C64`, `C69`, `C74`, `C79`, `CP06`, `CP16`, `CP20`, `CP22`, `CP24`, `CP44`, `CP45`, `CP46`, `CP48`, `CP52`, `CP54`, `CP57`, `U01`, `U05` |

### E. MD1 & Toyota Gen 4 — Diesel (15 Keluarga)
| Tipe ECU | Merek Target | Status | Firmware | Mappack / Definisi | Direktori Vault / Catatan |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **MD1CP004** | VAG | ✅ **ADA** | 2 (Flash + EEPROM) | — | [`02_CARS/VAG_AUDI_VOLKSWAGEN/AUDI_VW_MD1CP004_TDI`](02_CARS/VAG_AUDI_VOLKSWAGEN/AUDI_VW_MD1CP004_TDI) |
| **Gen 4 Diesel (BETA)** | Toyota | ❌ **BELUM ADA** | — | — | *(Tersedia `1GD`/`2GD` Gen 2/3 `.xdf` & `89663-F0284` ORI di [`INNOVA_REBORN_FORTUNER_VRZ_1GD_2GD`](02_CARS/TOYOTA_DAIHATSU/INNOVA_REBORN_FORTUNER_VRZ_1GD_2GD))* |
| **MD1 Lainnya (13 tipe)** | BMW/MB/VAG/Ford/Fiat/PSA/CN/Agri | ❌ **BELUM ADA** | — | — | `MD1CE101`, `MD1CP001`, `MD1CP002`, `MD1CP032`, `MD1CS001`, `MD1CS004`, `MD1CS005`, `MD1CS006`, `MD1CS015`, `MD1CS069`, `MD1CS089`, `MD1CS115`, `MD1CS199` |

### F. MG1 — Petrol (10 Keluarga + Bonus)
| Tipe ECU | Merek Target | Status | Firmware | Mappack / Definisi | Direktori Vault / Catatan |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **MG1CS003** | BMW / Toyota Supra B58 | ✅ **ADA** | 17+ `.bin` | `.xdf`, `.a2l`, `.kp`, `.ols` | [`02_CARS/BMW/B48_B58_GEN1_GEN2_A2L_XDF`](02_CARS/BMW/B48_B58_GEN1_GEN2_A2L_XDF) · [`S58_M3_M4_G80_G82_A2L_XDF`](02_CARS/BMW/S58_M3_M4_G80_G82_A2L_XDF) |
| **MG1CS024** | BMW B58/S58 | ✅ **ADA** | 16+ `.bin` | `.xdf`, `.a2l` | [`02_CARS/BMW/B48_B58_GEN1_GEN2_A2L_XDF`](02_CARS/BMW/B48_B58_GEN1_GEN2_A2L_XDF) · [`S58_M3_M4_G80_G82_A2L_XDF`](02_CARS/BMW/S58_M3_M4_G80_G82_A2L_XDF) |
| **MG1CS049** | BMW S58 | ✅ **ADA** | 14 `.bin` | `.xdf`, `.a2l` | [`02_CARS/BMW/S58_M3_M4_G80_G82_A2L_XDF`](02_CARS/BMW/S58_M3_M4_G80_G82_A2L_XDF) |
| **MG1CS201** | BMW B48/B58/S63 | ✅ **ADA** | 137 `.bin` | `.xdf`, `.a2l` | [`02_CARS/BMW/B48_B58_GEN1_GEN2_A2L_XDF`](02_CARS/BMW/B48_B58_GEN1_GEN2_A2L_XDF) · [`N63_S63_TWIN_TURBO_V8_A2L_XDF`](02_CARS/BMW/N63_S63_TWIN_TURBO_V8_A2L_XDF) |
| **MG1CS002** *(Bonus)* | VAG Audi 2.0/3.0 TFSI | ✅ **ADA** | 2 (`.hex`/`.bin`) | 1 `.a2l` (39,7 MB) | [`02_CARS/VAG_AUDI_VOLKSWAGEN/AUDI_VW_MG1CS002_TFSI`](02_CARS/VAG_AUDI_VOLKSWAGEN/AUDI_VW_MG1CS002_TFSI) |
| **MG1 Mercedes (6 tipe)** | Mercedes | ❌ **BELUM ADA** | — | — | `MG1CP002`, `MG1CP003`, `MG1CP004`, `MG1CP777`, `MG1CS100`, `MG1CS701` |

### G. TCU Bosch (8 Keluarga)
| Tipe TCU | Merek Target | Status | Firmware | Mappack / Definisi | Direktori Vault / Catatan |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **AL551** | VAG | ✅ **ADA** | — | 1 `.a2l` | [`02_CARS/VAG_AUDI_VOLKSWAGEN/BOSCH_AL551_ZF8HP_TCU`](02_CARS/VAG_AUDI_VOLKSWAGEN/BOSCH_AL551_ZF8HP_TCU) |
| **DQ500** | VAG | ✅ **ADA** | `.bin` (`0BH`/`0DL` MQB) | — | [`02_CARS/VAG_AUDI_VOLKSWAGEN/VAG_TEMIC_DQ250_DSG_TCU`](02_CARS/VAG_AUDI_VOLKSWAGEN/VAG_TEMIC_DQ250_DSG_TCU) |
| **ZF 8HP (Gen 1/2/3)** | BMW / Dodge | ✅ **ADA** | 20 `.bin` (18 BMW `0a81` + 2 Dodge 8HP70) | `.xdf` (`8hpe`) | [`02_CARS/BMW/BMW_ZF_8HP_TRANSMISSION_TCU`](02_CARS/BMW/BMW_ZF_8HP_TRANSMISSION_TCU) *(+ ZF 6HP di [`BMW_ZF_6HP_TRANSMISSION_TCU`](02_CARS/BMW/BMW_ZF_6HP_TRANSMISSION_TCU))* |
| **Lainnya (5 tipe)** | VAG | ❌ **BELUM ADA** | — | — | `AL450`, `AL552`, `AL651`, `DQ380`, `DQ381` |

---

## 2. Siemens / Continental (9 Keluarga)
| Tipe ECU | Merek Target | Status | Firmware | Mappack / Definisi | Direktori Vault / Catatan |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **MS43** | BMW (Petrol) | ✅ **ADA** | 34+ | 38+ (`.ols`, `.xdf`) | [`02_CARS/BMW/SIEMENS_MS43`](02_CARS/BMW/SIEMENS_MS43) |
| **MSD80** | BMW (Petrol) | ✅ **ADA** | 45 | 33 (`.a2l`, `.ols`, `.xdf`) | [`02_CARS/BMW/BMW_N54_MSD80_MSD81_335I_135I`](02_CARS/BMW/BMW_N54_MSD80_MSD81_335I_135I) |
| **MSD81** | BMW (Petrol) | ✅ **ADA** | 45 | 33 (`.a2l`, `.xdf`) | [`02_CARS/BMW/BMW_N54_MSD80_MSD81_335I_135I`](02_CARS/BMW/BMW_N54_MSD80_MSD81_335I_135I) |
| **MSD85** | BMW (Petrol) | ✅ **ADA** | — | 1 `.ols` (`MSD 85 335I DAMOS.ols`) | [`02_CARS/BMW/BMW_N54_MSD80_MSD81_335I_135I`](02_CARS/BMW/BMW_N54_MSD80_MSD81_335I_135I) |
| **MSS70** | BMW (Petrol) | ✅ **ADA** | 1 `.s19` | 3 (`.a2l` 16,5MB + `.xdf`) | [`02_CARS/BMW/BMW_MSS70_S54_Z4M`](02_CARS/BMW/BMW_MSS70_S54_Z4M) |
| **MSV70** | BMW (Petrol) | ✅ **ADA** | 2 `.bin` | 4 `.xdf` | [`02_CARS/BMW/BMW_MSV70_N52`](02_CARS/BMW/BMW_MSV70_N52) · [`BMW_COMMUNITY_BIN_XDF`](02_CARS/BMW/BMW_COMMUNITY_BIN_XDF) |
| **MSV80** | BMW (Petrol) | ✅ **ADA** | 3 (`.0pa` + `.bin`) | — | [`02_CARS/BMW/BMW_MSV80_N52_N53`](02_CARS/BMW/BMW_MSV80_N52_N53) |
| **PCR 2.1** | VAG (Diesel) | ✅ **ADA** | 21 `.bin` | 18 `.a2l` | [`02_CARS/VAG_AUDI_VOLKSWAGEN/VAG_SIEMENS_PCR2_1_TDI`](02_CARS/VAG_AUDI_VOLKSWAGEN/VAG_SIEMENS_PCR2_1_TDI) |
| **PPD 1.2 / 1.3 / 1.5** | VAG (Diesel) | ✅ **ADA** | 15 `.bin`/`.ori` (`PPD1.1/1.2/1.3/1.5`) | — | [`02_CARS/VAG_AUDI_VOLKSWAGEN/VAG_SIEMENS_PPD1_TDI`](02_CARS/VAG_AUDI_VOLKSWAGEN/VAG_SIEMENS_PPD1_TDI) |
| **Simos 18 & 8.5** *(Bonus)* | VAG (Petrol) | ✅ **ADA** | 25+ `.bin` | `.xdf` + `.a2l` | [`02_CARS/VAG_AUDI_VOLKSWAGEN/SIMOS_18_EA888_GEN3_GOLF_R_GTI_S3`](02_CARS/VAG_AUDI_VOLKSWAGEN/SIMOS_18_EA888_GEN3_GOLF_R_GTI_S3) · [`AUDI_VW_SIMOS85_30TFSI`](02_CARS/VAG_AUDI_VOLKSWAGEN/AUDI_VW_SIMOS85_30TFSI) |

---

## 3. Temic — TCU (5 Entri + Bonus)
| Tipe TCU | Merek Target | Status | Firmware | Mappack / Definisi | Direktori Vault / Catatan |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **DQ200 / DQ250 / DQ500 / DL501** | VAG DSG | ✅ **ADA** | 64 `.bin` (`DQ250`, `DQ200`, `DQ500`, `DL501 Gen2`) | 4 (`.xdf`, `.xml`) | [`02_CARS/VAG_AUDI_VOLKSWAGEN/VAG_TEMIC_DQ250_DSG_TCU`](02_CARS/VAG_AUDI_VOLKSWAGEN/VAG_TEMIC_DQ250_DSG_TCU) |
| **DQ400E** *(Bonus)* | VW Golf GTE | ✅ **ADA** | 1 `.bin` | — | [`02_CARS/VAG_AUDI_VOLKSWAGEN/VW_GOLF_GTE_TEMIC_DQ400E_TCU`](02_CARS/VAG_AUDI_VOLKSWAGEN/VW_GOLF_GTE_TEMIC_DQ400E_TCU) |
| **DL382** | VAG | ❌ **BELUM ADA** | — | — | Belum ada rilis terbuka publik |

---

## 4–8. Denso, Delphi, Kefico, Continental ASG1, ACDelco
| Pabrikan | Tipe ECU | Merek Target | Status | Direktori Vault / Keterangan |
| :--- | :--- | :--- | :---: | :--- |
| **Denso** | **Gen 2 / Gen 3 Diesel** | Toyota Diesel | ⚠️ **PARSIAL (`1GD/2GD`)** | Ada `Toyota_2GD_FTV_89663-F0284_BitBox_VR_ORI.bin` + 4 `.xdf` (`1GD`/`2GD`) di [`INNOVA_REBORN_FORTUNER_VRZ_1GD_2GD`](02_CARS/TOYOTA_DAIHATSU/INNOVA_REBORN_FORTUNER_VRZ_1GD_2GD), plus 2KD di [`INNOVA_FORTUNER_HILUX_DIESEL_2KD`](02_CARS/TOYOTA_DAIHATSU/INNOVA_FORTUNER_HILUX_DIESEL_2KD) & Isuzu SH7058 di [`ISUZU_DENSO_SH7058_DIESEL`](02_CARS/ISUZU/ISUZU_DENSO_SH7058_DIESEL). |
| **Denso** | **VEA Gen 2 (Diesel & Petrol)** | Volvo | ❌ **BELUM ADA** | *(Yang ada Volvo Bosch ME7 di [`VOLVO_ME7_T5_R`](02_CARS/VOLVO_SAAB/VOLVO_ME7_T5_R))* |
| **Delphi** | **DCM 3.5 / DCM 6.2V** | Ford / VAG | ❌ **BELUM ADA** | *(Yang ada Delphi `DCM3.7` Captiva 2.2 di [`CHEVROLET_CAPTIVA_2_2_AWD`](02_CARS/GM_CHEVROLET/CHEVROLET_CAPTIVA_2_2_AWD))* |
| **Kefico** | **SIM2K-510** | Hyundai / Kia Diesel | ❌ **BELUM ADA** | *(Yang ada `SIM2K-250`/`260` di [`SIM2K_250_GENESIS`](02_CARS/HYUNDAI_KIA/SIM2K_250_GENESIS) & [`SIM2K_250_260_HYUNDAI_KIA_N_PERFORMANCE`](02_CARS/HYUNDAI_KIA/SIM2K_250_260_HYUNDAI_KIA_N_PERFORMANCE))* |
| **Continental** | **ASG1 (BETA)** | VAG (Electric) | ❌ **BELUM ADA** | Belum ada rilis terbuka publik |
| **ACDelco** | **E98 (BETA)** | GM (Diesel) | ❌ **BELUM ADA** | *(Yang ada 131+ stok GM/Opel `E37`/`E38`/`E39`/`E39A`/`E67`/`E78`/`E83`/`E92`/`LBZ` di [`GM_ACDELCO_STOCK_BINS`](02_CARS/GM_CHEVROLET/GM_ACDELCO_STOCK_BINS) & [`GM_GEN4_GEN5_E38_E67_E78_E92_LBZ`](02_CARS/GM_CHEVROLET/GM_GEN4_GEN5_E38_E67_E78_E92_LBZ))* |

---

## Catatan Kebijakan Keaslian
Seluruh entri bertanda **❌ BELUM ADA** tidak diisi dengan file dummy maupun hasil modifikasi nama dari ECU lain. Penambahan berkas baru di masa mendatang akan diaudit melalui `check_ecu_bins.py` serta diperbarui otomatis ke dokumen ini.

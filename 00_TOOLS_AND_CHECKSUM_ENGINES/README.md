# 🛠️ Direktori Utilitas, Engine Checksum & Spesifikasi Memori ECU

Direktori ini memuat perangkat lunak bantu (scripts, checksum engines, dan spesifikasi batasan memori) yang esensial untuk proses flashing dan tuning.

---

## 📁 Daftar Tool & Direktori

1. **[`MOTO_ECU_CHECKSUM/`](MOTO_ECU_CHECKSUM)**:
   - Engine Python & Web UI (`index.html`, `app.js`, `algorithms/*.js`) untuk verifikasi dan kalkulasi checksum firmware motor:
     * Bosch MSE6.0 & MSE8.0 (`bosch_mse6_checksum.py`, `bosch_mse8_checksum_beta.py`)
     * Bosch MG1 (`bosch_mg1_checksum.py`)
     * Honda Keihin (`algorithms/honda-keihin.js`)
     * Yamaha MT (`algorithms/yamaha-mt.js`)
     * Italjet Dragster / Suzuki (`algorithms/italjet-suzuki.js`)
     * Dell'Orto ECM (`algorithms/dellorto-ecm.js`)

2. **[`YAMAHA_HONDA_FLASH_SPECS/`](YAMAHA_HONDA_FLASH_SPECS)**:
   - [`YAMAHA_ECU_MEMORY_WRITE_BOUNDARIES.txt`](YAMAHA_HONDA_FLASH_SPECS/YAMAHA_ECU_MEMORY_WRITE_BOUNDARIES.txt): Penjelasan area baca/tulis terlindungi (*protected vs writable map area*) untuk ECU Renesas 64KB dan 128KB.
   - [`YamahaFlasher_support_list.xls`](YAMAHA_HONDA_FLASH_SPECS/YamahaFlasher_support_list.xls): Matriks dukungan hardware dan software flasher Yamaha.

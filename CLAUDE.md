# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Windows desktop application (PyQt6) for writing and verifying EtherCAT EEPROM `.bin` files to EtherCAT slave devices. Deployed as both Python source and a PyInstaller-compiled executable.

## Running the Application

```bash
# Launch the GUI
python main.py

# Run the backend script directly (prompts for .bin file path)
python ec_install_eeprom.py
```

## Building the Executable

Built with PyInstaller using the committed `main.spec`:

```bash
pyinstaller main.spec
```

The spec bundles the icon/logo PNGs (`datas`), sets the exe icon (`stxi_ethercat_logo.ico`), and deletes the intermediate `build/` folder after the build completes. Do not use the one-shot `pyinstaller --onefile --windowed main.py` command — it regenerates the spec and drops these settings.

Output: `dist/STXi EEPROM Installer V<x.y>.exe` — the name is derived from `VERSION` in `main.py`. Releases are committed by copying that exe to the repo root (`dist/` is gitignored). Bump `VERSION` in both `main.py` and `ec_install_eeprom.py` and add a README changelog entry for each release.

## Dependencies

No `requirements.txt` is committed. Install manually:

```bash
pip install PyQt6 pysoem
```

System requirement: [NPCAP](https://npcap.com/#download) installed in **API-Compatible Mode** (checkbox during NPCAP install). The application will fail with `writeSDO` exceptions without it. A real-time-capable network card (usually Intel chipsets) is also required.

## Architecture

Two files contain all application logic:

**`ec_install_eeprom.py`** — hardware communication layer (no GUI imports):
- `setup_ethercat()` — tries every network adapter and returns the master on the first one with EtherCAT slaves; retries 5× with 1.5 s delays
- `read_eeprom_bin_file(path)` — reads a `.bin` file into bytes
- `read_eeprom_data(slave, eeprom_size)` — reads `eeprom_size` bytes of live EEPROM. `pysoem`'s `eeprom_read()` takes a **word** address and returns **4 bytes** per call, so the loop advances the word address by `len(chunk) // 2` and truncates to exactly `eeprom_size` bytes — getting this units math wrong is what caused the historical "verification always fails" bug (it read 2× the requested bytes). With a BIN file loaded, both GUI read paths read exactly `len(bin_data)` so the two hex views match. Without one, `ReadWorker` reads the size the device declares in SII word 0x3E (`read_device_eeprom_size()`; value = size in Kbit − 1, so bytes = (value + 1) × 128), falling back to `EEPROM_SIZE = 2048` (16 Kbit, the ZED devices' size) for blank EEPROMs.
- `write_eeprom_data(slave, bin_file)` — writes bytes to slave EEPROM one word (2 bytes) at a time; retries up to 3× on failure
- `verify_eeprom_data(slave, bin_file)` — compares live EEPROM against a bytes object; returns bool

**`main.py`** — PyQt6 GUI layer:
- `EEPROMUI` — main window; buttons row (with the STXi logo top-right), a BIN-file hex pane and a device-EEPROM hex pane side by side, and a process log
- `ReadWorker(QThread)` / `WriteWorker(QThread)` — run device I/O off the main thread; emit `log`, device/data-ready, and `finished` signals
- `format_hex_html(data, diff)` / `_refresh_hex_views()` — when both hex panes hold data, differing bytes within the range both cover are highlighted in orange in both views; bytes past the shorter one are not marked
- The GUI programs `master.slaves[-1]` (last slave in the chain); the CLI script programs `master.slaves[0]`
- `resource_path(name)` — resolves bundled assets (icon/logo PNGs) for both source and PyInstaller runs

The `.bin` files must be created in TwinCAT from an `.xml` ESI file — this tool does not generate them.

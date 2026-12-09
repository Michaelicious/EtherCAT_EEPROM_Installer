# STXi EtherCAT EEPROM Tool

A Windows desktop tool for writing EtherCAT EEPROM `.bin` files to an EtherCAT slave device and checking that the write was successful.

**Version:** V1.9
**Author:** Michael.grinberg@stxim.com

---

## What it does

- Loads an EEPROM `.bin` file and shows its contents as a hex dump.
- Reads the EEPROM that is currently on the connected device and shows it next to the file.
- Highlights every byte that differs between the file and the device in **orange**.
- Writes the file to the device, reads it back, and confirms the result.
  If the device already matches the file, nothing is written.

---

## Before you start

You need all of the following:

1. **A `.bin` EEPROM file.** This tool does not create them. Export the `.bin` from TwinCAT using the device's `.xml` (ESI) file.
2. **NPCAP, installed in API-Compatible Mode.**
   - Download the latest version from [npcap.com](https://npcap.com/#download).
   - During installation, tick **"Install Npcap in WinPcap API-compatible Mode"**.
   - Without this, the tool can't open the network adapter and you'll get `writeSDO` errors.
3. **A real-time capable network card**, usually an Intel chipset. Many USB and Realtek adapters do not work.
4. **The EtherCAT device**, powered on and connected straight to that network card with an Ethernet cable.

> **Only connect the one device you want to program.** If several slaves are connected in a chain, the tool reads and writes the **last** device in the chain.

---

## Installing

No installation needed. Copy `STXi EEPROM Installer V1.9.exe` to your PC and double-click it.

---

## How to use it

The window has three buttons at the top, two hex views in the middle (**BIN FILE** on the left, **DEVICE EEPROM** on the right), and a **PROCESS LOG** at the bottom.

### 1. Load the BIN file

Click **Choose BIN File** and select your `.bin` file.
The file name, size and path appear under the buttons, and the file's contents appear in the **BIN FILE** view.
The **Write to Device** button is only available after a file is loaded.

### 2. (Optional) Read the device first

Click **Read Device EEPROM** to see what is on the device now.
The device's EEPROM appears in the **DEVICE EEPROM** view. If a BIN file is loaded, exactly the same number of bytes as the file is read, so both views are the same size. With no file loaded, the tool reads the EEPROM size the device declares in its own header (the log shows it). A blank device has no valid size in its header, so 2048 bytes are read. If a BIN file is also loaded, any differences are highlighted in orange in both views, and the log shows how many bytes differ.

If you read the device **before** loading the BIN file, the two views may be different sizes. The log then shows a note; click **Read Device EEPROM** again to read the same length as the file.

### 3. Write to the device

Click **Write to Device**. The tool will:

1. Connect to the device.
2. Read its current EEPROM.
3. If it already matches the BIN file, stop and report **"already matches the BIN file — no write needed"**.
4. Otherwise, write the BIN file to the device (retrying up to 3 times if needed).
5. Read the EEPROM back and compare it against the file.

The buttons are greyed out while this runs. Don't unplug or power off the device until a final message appears.

### 4. Check the result

Look at the last line in the **PROCESS LOG**:

| Message | Meaning |
|---|---|
| 🟢 `SUCCESS: EEPROM written and verified successfully.` | Done. The device now contains the BIN file. |
| 🟢 `SUCCESS: Device EEPROM already matches the BIN file — no write needed.` | The device was already up to date. |
| 🔴 `ERROR: No EtherCAT slave found.` | See *Troubleshooting* below. |
| 🔴 `ERROR: Write failed after 3 attempts.` | The write was interrupted. Check the cable and power, then try again. |
| 🔴 `FAILURE: Post-write verification failed…` | The data on the device doesn't match the file. Write again. If it keeps failing, check whether the device's EEPROM is write-protected. |

After a successful write, **power-cycle the device** so it loads the new EEPROM contents.

---

## Troubleshooting

**"No EtherCAT slave found"**
- Check that the device is powered and the cable is connected to the right network port.
- Check that NPCAP is installed in **API-Compatible Mode**. If you aren't sure, reinstall it and tick that option.
- Try an Intel network card. The tool tries every adapter on the PC and uses the first one that has an EtherCAT device on it.
- Close TwinCAT or any other EtherCAT master that may be using the same adapter.

**`writeSDO` exceptions**
- Almost always an NPCAP or network card problem. See the two points above.

**Connection takes a while**
- The tool retries the connection up to 5 times, about 1.5 seconds apart. Wait for the final message before trying again.

**Many bytes are orange after reading**
- Expected if the device has an old or different EEPROM image. After a successful write, nothing should be orange.

---

## Command-line version (advanced)

`ec_install_eeprom.py` does the same check-and-write without the window. Run it from the folder that contains your `.bin` file:

```
python ec_install_eeprom.py
```

It asks for the path to the `.bin` file. Press Enter to use `ESCeepromdata.bin` from the same folder. If the device doesn't match the file, it writes the file and prints the verification result.
Unlike the window version, the command-line version programs the **first** device in the chain.

Running from source requires Python 3.10+ and:

```
pip install PyQt6 pysoem
```

---

## Changelog

**V1.9**
- Blank devices (no valid size in the SII header) are now read at 2048 bytes instead of 4096, matching the 16 Kbit ZED EEPROM and BIN files.

**V1.8**
- The device EEPROM is now read at exactly the BIN file's length, so the BIN FILE and DEVICE EEPROM views are always the same size (previously at least 4096 bytes, which left a longer device view for 2 KB files).
- With no BIN file loaded, the read length comes from the EEPROM size the device declares in its SII header (word 0x3E), instead of a fixed 4096 bytes.
- Loading a BIN file whose length doesn't match the size declared in its own header now logs a note.

**V1.7**
- **Read Device EEPROM** now reads at least as many bytes as the loaded BIN file (previously fixed at 4096), so a larger BIN file is no longer compared against a short device read that showed the file's tail as orange differences.
- The EEPROM read loop now always returns exactly the requested number of bytes, whatever chunk size the device driver returns.
- Only the range covered by both hex views is compared, so bytes beyond the end of the BIN file or the device read are no longer marked orange. If the device read is shorter than the BIN file, the log asks you to read again.
- Fixed a confusing `device_count` error when no network adapter is found; the normal "No EtherCAT slave found" hints are shown instead.

**V1.6**
- Device EEPROM is now always read at full chip length (4096 bytes) instead of the first 1024 bytes, so 0xFF-padded regions are shown in the hex view.
- Write/verify comparison unchanged: it is still judged on the region the BIN file covers.
- Fixed the command-line script (`ec_install_eeprom.py`) passing arguments in the wrong order and always exiting on a broken file-type check.

**V1.5**
- Differing bytes between the BIN file and the device EEPROM are now highlighted in orange in both hex views.

**V1.4**
- Fixed post-write verification always failing (the device EEPROM read returned double the requested byte count, so it never matched the BIN file).
- Added application icon and STXi logo to the UI.

**V1.3**
- Updated UI.
- Added option to read from the device.

**V1.2**
- Added human-readable translation of EEPROM binary content.

**V1.1**
- Created UI, fixed missing result variable.

**V1**
- Script, with the option of entering the EEPROM file location or using the default name.

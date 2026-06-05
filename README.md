# MadsenUPDI (updiload) - High Speed UPDI Programmer

**updiload V0.9** – A reliable and robust UPDI programmer for ATTINY, ATMEGA, AVR-Dx, and AVR-EA microcontrollers.

Developed by **Jens D. Madsen**.

## Features

- Supports up to **1.5 Mbaud** with CH340G (750 kbaud for devices without external crystal)
- Programs all ATTINY, ATMEGA, AVR-Dx, and AVR-EA devices
- Erases protected devices with `-EA` (even if fuse 5 is programmed to zero)
- Supports Flash, EEPROM, and USERROW programming
- USERROW programming works even on protected chips (with automatic size detection)
- Fuse and lock bit programming
- Robust operation even when the target chip is transmitting on USART
- Very simple hardware: Only one resistor or none
- Supports automatic switching between USART and UPDI mode (recommended: 2 diodes + 4 resistors)
- Supports I8HEX, I16HEX and I32HEX files
- Available for Windows and Linux

## Download

**[Download UPDILOAD_V09.zip](UPDILOAD_V09.zip)**

## File Verification (SHA256)

To ensure you have the original files, please verify the checksums:

**updiload.exe**:
```
7d9dd0154847b9183631b9ac5c18a5a58d3d94aa30613d96be7f948398583ba9
```

**UPDILOAD_V09.zip**:
```
9e88c4b18a9b3131513331fa922218077e251a8d8342b0f3a170b693c960d6da
```

**How to verify:**

**Windows (PowerShell):**
```powershell
Get-FileHash UPDILOAD_V09.zip -Algorithm SHA256
Get-FileHash updiload.exe -Algorithm SHA256
```

**Linux / macOS:**
```bash
sha256sum UPDILOAD_V09.zip
sha256sum updiload.exe
```

## Usage

Run `updiload.exe -h` for the full help screen.

## Installation

Detailed installation instructions for **MCUdude's MegaCoreX** and **Spence Konde's DxCore** are available in **[ReadMe.txt](UPDILOAD_V09/ReadMe.txt)** inside the ZIP file.

**Note:** Use the standalone `updiload.exe` for EEPROM, USERROW, protected chip erase, fuse programming, etc.

### Old Windows Systems (XP / 32-bit)

If `updiload.exe` complains about missing DLLs (`libgcc_s_dw2-1.dll` or `libstdc++-6.dll`), you can download them from:
- [libgcc_s_dw2-1.dll](https://www.dll-files.com/libgcc_s_dw2-1.dll.html)
- [libstdc++-6.dll](https://www.dll-files.com/libstdc++-6.dll.html)

## Antivirus Notice

Windows Defender and other antivirus programs may flag unsigned `.exe` files. This program contains **no malware**. Always verify with the SHA256 hashes above.

## License

This project is licensed under the **MIT License**.
See the [`LICENSE`](LICENSE) file for full details.

## Contact

If you have any questions, feedback, or need further assistance, feel free to [Contact Me](https://www.arduino.one/contact.html) through my online form.

Thank you for visiting this repository!

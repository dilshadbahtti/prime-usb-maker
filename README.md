# Prime USB Maker

**Windows 7, 8, 8.1, 10 and 11 on one USB — with your software and drivers installed automatically.**

**Ek USB par Windows 7, 8, 8.1, 10 aur 11 — software aur drivers khud install hote hain.**

## ⬇️ Download

**[Download Prime USB Maker (Setup.exe)](https://github.com/dilshadbahtti/prime-usb-maker/releases/latest/download/PrimeUSBMaker-Setup.exe)**

Windows 10 / 11 (64-bit). The app needs Administrator rights because it formats the USB.

> If Windows shows *"Windows protected your PC"*, click **More info** → **Run anyway**.
> Agar Windows *"Windows protected your PC"* dikhaye to **More info** → **Run anyway** dabayein.

## What it does / Kya karta hai

- Makes a USB bootable (BIOS + UEFI) with a folder for each Windows: put the ISO in, pick it from the boot menu.
- **Other ISO** folder for anything else (Linux, Hiren's BootCD, antivirus rescue...). The app reads the name inside each ISO.
- **Software** folder: every setup file is installed silently after Windows is installed — plus popular programs from the internet (winget, Windows 10 / 11).
- **Drivers**: from the USB, from Snappy Driver Installer driver packs (no internet), Windows Update, and the PC maker's own tool on Dell, HP and Lenovo.
- Asks for a LAN cable / WiFi when the internet is needed and goes on by itself.
- Optional **wipe the whole disk** and make new C / D / E drives (asks the sizes and wants you to type HAAN / YES first).
- **Video / Image / Audio** test files to check the new PC's screen and speakers.
- **Boot Guide**: boot-menu key for every brand and the Secure Boot fix.
- English + Roman Urdu.

## How to use / Istemal ka tareeqa

1. Install and open **Prime USB Maker**, plug in a USB (16 GB+, 64 GB+ with driver packs).
2. **Make bootable** (this erases the USB).
3. Add Windows ISOs, software, test media and drivers → **Save to USB**.
4. Start the new PC from the USB (boot-menu key: F12 / F11 / F9 / F8 / Esc — see **How to boot?** in the app).
5. Pick a Windows, then `prime-autounattend.xml` (normal) or `prime-wipe-disk.xml` (erase disk 0 and make new drives).
6. After the first login the dashboard opens: tick software → **Install all**.

## Third-party software

- **Ventoy 1.1.19** (GPLv3) is included unchanged to make the USB bootable — source: <https://github.com/ventoy/Ventoy/tree/v1.1.19>. License text: [licenses/GPL-3.0.txt](licenses/GPL-3.0.txt).
- **Snappy Driver Installer Origin** (GPLv3) is not included; the app downloads the official file when you ask for it.

See [THIRD-PARTY.txt](THIRD-PARTY.txt).

## Support

uchat.support@gmail.com

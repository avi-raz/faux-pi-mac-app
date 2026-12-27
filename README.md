# Faux Pi for Mac

**A Mac fork of [Faux Pi](https://github.com/OzarkVigilanceCommittee/Faux-Pi) by OzarkVigilanceCommittee.** The firmware work, the flashing tools, the safety checks, the guides, the photos and the name are theirs, used with permission. If this helps you, star and thank the original project. They haven't checked this fork, so problems with the Mac app belong here, not there.

It raises the temperature limit of a Creality Space Pi X4 Lite filament dryer (model DB-06) from 75 °C to 90, 95 or 100 °C, from one Mac app.

## ⚠️ Disclaimer

**This is untested beta code. Use it at your own risk.** It has only been run against a simulated dryer, never a real ST-Link or dryer.

I'm not responsible for melted printers, melted dryers, melted spools, dead boards, voided warranties or any other damage. It comes with no warranty of any kind. Don't leave a modified dryer running unattended.

## Download

1. Open [Releases](../../releases/latest) and download the `.zip`.
2. Double-click it, then drag **Faux Pi** into Applications.
3. Open it. It's signed and checked by Apple.

It needs macOS 14 or later and works on Apple and Intel Macs.

## Before you start

- Flashing voids the dryer's warranty, and wrong wiring can destroy its chip. Keep the dryer unplugged from the wall until its case is closed again.
- Never post the `.bin` files from your backups. They contain Creality's firmware.

## The wiring guide

![ST-Link 3.3V wiring](images/wiring-stlink-3v3.png)
![Separate 5V wiring](images/wiring-separate-5v.png)

## Credits

- **[Faux Pi](https://github.com/OzarkVigilanceCommittee/Faux-Pi)** by OzarkVigilanceCommittee. Code under the MIT license, documents and photos under CC BY 4.0.
- **[OpenOCD](https://openocd.org)**, a second way to reach the chip for ST-Link copies the usual tool can't use. A separate program under the GNU GPL, in the [xPack build](https://github.com/xpack-dev-tools/openocd-xpack/releases/tag/v0.12.0-7), which also has the source.
- **[creality-dryer-flasher](https://github.com/verhogladov/creality-dryer-flasher)** by Alexey Verhogladov, the original 90 °C mod that inspired Faux Pi, and the source of the separate 5V wiring.

Not affiliated with or endorsed by Creality.

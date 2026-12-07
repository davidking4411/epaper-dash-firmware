# epaper-dash-firmware

Update files for a home e-paper dashboard (ESP32-S3). Each release holds:

- `manifest.json`: build number, size, checksum and a signature
- `firmware.enc`: the firmware, encrypted

The displays check `releases/latest/download/manifest.json` and only install a build
whose signature they can verify. The files are of no use to anyone else, and the
source code is not published.

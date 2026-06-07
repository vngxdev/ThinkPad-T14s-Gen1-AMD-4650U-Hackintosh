# Compatibility

## Working on tested unit

- macOS Sequoia 15.7.1 boot
- AMD Radeon / Renoir iGPU acceleration with NootedRed
- Internal display
- Keyboard / TrackPoint: expected working
- APFS boot with OpenCore

## Not working / unsupported on tested unit

- MediaTek MT7921 Wi-Fi
- MediaTek Bluetooth
- Fingerprint / Windows Hello
- SD card reader
- AirDrop / Handoff with stock MediaTek card

## Notes

Chromium/Electron apps may be slow with NootedRed. Disable hardware acceleration in Chrome, Edge, Discord, VS Code, etc.

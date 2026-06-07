# ThinkPad T14s Gen 1 AMD Ryzen 5 PRO 4650U Hackintosh EFI

OpenCore EFI for **Lenovo ThinkPad T14s Gen 1 AMD** with **Ryzen 5 PRO 4650U**.

Tested by the maintainer on **macOS Sequoia 15.7.1**.

> [!WARNING]
> This is a Hackintosh EFI for educational/testing purposes. Use at your own risk. Back up your data before using it.

## Hardware

| Component | Status |
|---|---|
| CPU | AMD Ryzen 5 PRO 4650U |
| iGPU | AMD Radeon / Renoir, working with NootedRed |
| Internal display | Working |
| Audio speaker | Working / requires testing per unit |
| TrackPoint / keyboard | Working / requires testing per unit |
| Touchpad | Requires testing per unit |
| Ethernet | Realtek, expected to work if available |
| Wi-Fi | **MediaTek MT7921 unsupported** |
| Bluetooth | **MediaTek unsupported** |
| Fingerprint / Windows Hello | Unsupported |
| SD card reader | Unsupported |

## Important configuration

The default `EFI/OC/config.plist` is the working NootedRed configuration:

- Based on `config.panicfix3-legacy-memory.plist` memory quirks.
- `NootedRed.kext` enabled.
- `DeviceProperties -> Add` cleared to avoid the NootedRed panic seen on this machine.
- Legacy/unused `GenericUSBXHCI.kext` and disabled `ForgedInvariant.kext` are not included in this cleaned GitHub package.
- APFS scanning settings enabled:
  - `ScanPolicy = 0`
  - `HideAuxiliary = false`
  - `EnableJumpstart = true`
  - `MinDate = -1`
  - `MinVersion = -1`

Extra configs:

```text
EFI/OC/config.nred1-working-sanitized.plist  # same as default config.plist
EFI/OC/config.safe-nootedred-off.plist       # safe boot, GPU will show as Display 7 MB
EFI/OC/config.installer-safe.plist           # installer-safe fallback
```

## BIOS notes

Recommended BIOS settings:

```text
Secure Boot: Disabled
UEFI Only: Enabled
Boot Display Device: ThinkPad LCD
Boot Time Extension: Disabled
UMA Frame Buffer Size: 2G, if available
```

The machine this EFI was tested on required legacy memory Booter quirks:

```text
EnableWriteUnprotector = True
RebuildAppleMemoryMap = False
SyncRuntimePermissions = False
SetupVirtualMap = True
```

## SMBIOS is intentionally removed

Before using this EFI, generate your own SMBIOS values with GenSMBIOS or another trusted tool.

In `EFI/OC/config.plist`, replace these placeholders:

```text
PlatformInfo > Generic > SystemSerialNumber = CHANGEME_SERIAL
PlatformInfo > Generic > MLB = CHANGEME_MLB
PlatformInfo > Generic > SystemUUID = 00000000-0000-0000-0000-000000000000
PlatformInfo > Generic > ROM = 000000000000
```

Do **not** use someone else's serial/MLB/SystemUUID.

## Known limitations

- MediaTek MT7921 Wi-Fi is not supported in macOS.
- MediaTek Bluetooth is not supported in macOS.
- AirDrop/Handoff will not work unless you replace the Wi-Fi/Bluetooth card with a compatible solution.
- Chromium apps may be slow with NootedRed. Disable hardware acceleration in Chrome/Edge/Discord/VS Code if needed.

## Kext inventory

- `AppleALC.kext`: 1.9.8 (as.vit9696.AppleALC)
- `AppleMCEReporterDisabler.kext`: 1.2 (org.xlnc.disabler.MCEReporter)
- `BrightnessKeys.kext`: 1.0.4 (as.acidanthera.BrightnessKeys)
- `Lilu.kext`: 1.7.3 (as.vit9696.Lilu)
- `NVMeFix.kext`: 1.1.4 (org.acidanthera.NVMeFix)
- `NootedRed.kext`: 0.8.10 (org.ChefKiss.NootedRed)
- `RealtekRTL8111.kext`: 2.4.2 (com.insanelymac.RealtekRTL8111)
- `RestrictEvents.kext`: 1.1.7 (as.vit9696.RestrictEvents)
- `SMCBatteryManager.kext`: 1.3.8 (ru.usrsse2.SMCBatteryManager)
- `SMCLightSensor.kext`: 1.3.8 (ru.usrsse2.SMCLightSensor)
- `USBToolBox.kext`: 1.2.0 (com.dhinakg.USBToolBox.kext)
- `UTBMap.kext`: 1.1 (com.dhinakg.USBToolBox.map)
- `VirtualSMC.kext`: 1.3.8 (as.vit9696.VirtualSMC)
- `VoodooPS2Controller.kext`: 2.3.8 (as.acidanthera.voodoo.driver.PS2Controller)
- `YogaSMC.kext`: 1.5.3 (org.zhen.YogaSMC)

## Credits

This repository is only a configuration bundle. Third-party binaries remain owned and licensed by their original authors.

See [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).


## Repository hygiene

This cleaned package removes personal SMBIOS values, OpenCore logs, macOS metadata files, and unused disabled kext binaries.

Before publishing a release, verify with:

```bash
find . -name ".DS_Store" -delete
find . -name "opencore-*.txt" -delete
plutil -lint EFI/OC/config.plist
```

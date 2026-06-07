# Third-party notices

This repository may include third-party bootloader, driver, and kext binaries for convenience. They remain licensed by their original authors and projects. Check the upstream repositories for full license text before redistribution.

Important projects commonly included in this EFI:

- OpenCorePkg / OpenCore.efi — Acidanthera, BSD-3-Clause.
- Lilu.kext — Acidanthera.
- VirtualSMC.kext and plugins — Acidanthera.
- AppleALC.kext — Acidanthera.
- NVMeFix.kext — Acidanthera.
- RestrictEvents.kext — Acidanthera.
- NootedRed.kext — ChefKissInc, Thou Shalt Not Profit License. This may restrict commercial/profit use; check upstream before redistribution.
- USBToolBox.kext / UTBMap.kext — USBToolBox project / generated map.
- VoodooPS2Controller.kext — VoodooPS2 / Acidanthera-related community project.
- RealtekRTL8111.kext — community Realtek Ethernet driver.
- HfsPlus.efi — commonly redistributed OpenCore filesystem driver; verify upstream license.

Do not treat this entire repository as MIT/BSD-free for commercial reuse. NootedRed and other included projects may have non-commercial or other restrictions.


Disabled/unused kext binaries such as GenericUSBXHCI and ForgedInvariant are intentionally not included in this cleaned release package.

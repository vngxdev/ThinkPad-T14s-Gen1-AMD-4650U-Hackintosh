# BIOS settings

Tested baseline for Lenovo ThinkPad T14s Gen 1 AMD Ryzen 5 PRO 4650U:

```text
Secure Boot: Disabled
UEFI/Legacy Boot: UEFI Only
CSM/Legacy: Disabled if available
Boot Display Device: ThinkPad LCD
Boot Time Extension: Disabled
UMA Frame Buffer Size: 2G, if available
```

This machine required legacy OpenCore Booter memory quirks:

```text
EnableWriteUnprotector = True
RebuildAppleMemoryMap = False
SyncRuntimePermissions = False
SetupVirtualMap = True
```

If macOS shows a prohibitory sign intermittently, run from macOS:

```bash
sudo diskutil apfs updatePreboot /
```

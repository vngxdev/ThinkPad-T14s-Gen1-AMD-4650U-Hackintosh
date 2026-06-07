# Post-install notes

1. Boot using OpenCore.
2. Select the internal `MacOS` volume, not `Install macOS Sequoia`.
3. After a successful boot, verify graphics:

```text
About This Mac > Graphics = AMD Radeon Pro Graphics 2 GB
```

4. If Chrome/Chromium apps are very slow, disable hardware acceleration.
5. Do not format the APFS partition from Windows or MiniTool Partition Wizard.
6. Keep `EFI/Microsoft` if dual-booting with Windows.

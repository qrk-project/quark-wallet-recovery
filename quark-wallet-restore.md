![Quark Wallet restore guide](assets/quark-wallet-guide-article-banner.png)

# How to Restore Quark Wallet from wallet.dat

Place the file in the data folder, start the wallet, and rescan.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


Install the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> on the computer before you restore.

To restore Quark Wallet, install the current release, close the app, and copy your backup file into the data folder with the exact name wallet.dat. Start the wallet and let it sync. If the balance does not show at once, run a rescan so the wallet finds the transactions tied to your keys.

<!-- ARTICLE-BODY-BEGIN -->

## Install the current release first

Download the installer for the system and run it. Start the wallet once so it creates the data folder, then close it before you copy the backup in.

The installer to use is the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a>. A restore into an older build can miss the fixes in the newer one.

## Place wallet.dat in the data folder

1. Make sure Quark Wallet is closed.
2. Open the data folder: %APPDATA%\Quarkcoin on Windows, ~/Library/Application Support/Quarkcoin on Mac, or ~/.quarkcoin on Linux.
3. Copy your backup file into the folder and name it exactly wallet.dat.
4. Replace the empty file the new install created.
5. Start Quark Wallet.

The file name must be wallet.dat, all lowercase. A name such as old wallet.dat is invisible to the wallet. The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md">data folder guide</a> shows how to reach the folder on each system.

## Run a rescan after the restore

The wallet scans the blockchain for transactions tied to your keys. Open Settings and choose Rescan, or start quark-qt with -rescan. The restore checker in the current release validates the file name, starts the rescan, and reports the address and balance count when it finishes.

If the wallet shows zero balance right after the file copy, read the <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-restore-empty.md">restore shows empty fix</a>.

If the backup is encrypted, the <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-encrypted-backup.md">encrypted backup restore guide</a> covers the passphrase step.

## Check the result and protect the file again

Wait for the block height to reach the network tip and check that your old addresses appear in the Receive tab. Then make a fresh backup so a working copy exists on another drive.

The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md">Quark Wallet backup guide</a> shows the File menu route and how to store the copy.

If the restored wallet is on a second machine, the <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-move-new-computer.md">move to a new computer guide</a> covers the transfer.

## FAQ

### Why must the restored file be named exactly wallet.dat?
Quark Wallet looks for that exact file name in the data folder. Any other name is ignored and the wallet creates a new empty file.

### Do I need to rescan after restoring wallet.dat?
Run a rescan if the balance does not appear at once. The current release runs the scan automatically through its restore checker.

### Can I restore a wallet.dat from Windows on a Mac?
Yes. The same wallet.dat file works on Windows, macOS and Linux. Copy it into the Mac data folder and start the wallet.

<!-- ARTICLE-BODY-END -->

## How to install Quark Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe">quark-wallet-v0.10.7.5-win.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `a880a84c6b0c4c0a0aeeca9c0475aa3cfa7699999cc45eacff90b393ac714dfa`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg">quark-wallet-v0.10.7.5-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `ecf6d8bb8cc666110f1c34ed128225b21ef6cd1766907901442a368265fbf585`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip && unzip -o app.zip && chmod +x quark-qt && ./quark-qt
```

Manual install:
1. Download <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip">quark-wallet-v0.10.7.5-linux.zip</a>.
2. Extract the archive.
3. Run `quark-qt`.

Check the download: run the command below and compare the result with `0089b8a1bf14832963c4c376e8ebdf1e3cd22e7d10a4090bab223f936240e739`.

```bash
sha256sum app.zip
```


## Related guides
- [Restore shows empty fix](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-restore-empty.md)
- [Encrypted backup restore guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-encrypted-backup.md)
- [Quark Wallet data folder guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md)
- [Quark Wallet backup guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md)
- [Move to a new computer guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-move-new-computer.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)

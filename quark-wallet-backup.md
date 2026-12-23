![Quark Wallet backup guide](assets/quark-wallet-guide-article-banner.png)

# How to Back Up a Quark Wallet

Use Backup Wallet in the File menu, keep wallet.dat safe, and test the copy.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


Backup Wallet is in the File menu of the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> on Windows, macOS and Linux.

To back up Quark Wallet, open the File menu and choose Backup Wallet, then save the copy of wallet.dat to a separate drive. You can also copy wallet.dat by hand from the data folder while the wallet is closed. Keep at least two copies and test that the file opens.

<!-- ARTICLE-BODY-BEGIN -->

## What a Quark Wallet backup is

Your wallet is one file: wallet.dat. It holds the private keys that control your QRK. The blockchain data can be downloaded again, but the keys exist only in wallet.dat, and there is no recovery phrase.

That makes wallet.dat the single item to protect. A backup is a copy of that file stored away from the computer.

## Use Backup Wallet in the File menu

1. Open Quark Wallet.
2. Open the File menu and choose Backup Wallet.
3. Pick a folder on a separate drive, such as a USB stick or a second disk.
4. Save the file with the name wallet.dat and note the date.

The wallet saves a copy of the current file wherever you choose. Encrypt the wallet first so the backup is protected. The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-encrypt-passphrase.md">passphrase encryption walkthrough</a> shows how to set the passphrase.

## Copy wallet.dat by hand

Quit Quark Wallet. Open the data folder for your system and copy wallet.dat to a USB drive or a second folder. The paths are %APPDATA%\Quarkcoin on Windows, ~/Library/Application Support/Quarkcoin on Mac, and ~/.quarkcoin on Linux.

The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md">data folder guide</a> lists every file in the folder so you copy only what you need.

## Before a repair or migration

Back up wallet.dat before any hardware repair, operating system reinstall or move to a new computer. A password and keys that live only on one disk can be lost when the disk is replaced or the machine is wiped.

If a repair already happened and the wallet will not open, the <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-restore.md">Quark Wallet restore guide</a> shows how to put a saved copy back.

To move to another machine, follow the <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-move-new-computer.md">move to a new computer guide</a>.

## Test the backup

A backup is only good if it opens. Once a year, restore the file into a test folder or a spare computer and confirm your addresses appear. Start from the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> for the test.

## FAQ

### How do I back up a Quark wallet?
Open the File menu, choose Backup Wallet, and save the copy on a separate drive. You can also copy wallet.dat by hand while the wallet is closed.

### Why did my password stop working after a laptop repair?
If the repair replaced the disk or cleared the profile, the old keys or password store may be gone. Keeping wallet.dat and the passphrase on a separate drive avoids this loss.

### Is copying the blocks folder part of the backup?
No. Back up wallet.dat only. The wallet downloads the blockchain again on a new machine.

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
- [Encrypt Quark Wallet with a passphrase](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-encrypt-passphrase.md)
- [Quark Wallet data folder guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md)
- [Quark Wallet restore guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-restore.md)
- [Move to a new computer guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-move-new-computer.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)

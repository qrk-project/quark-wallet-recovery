![Quark Wallet encrypted backup restore guide](assets/quark-wallet-guide-article-banner.png)

# How to Restore an Encrypted Quark Wallet Backup

Enter the passphrase, let the wallet rescan, and check the balance.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


Encrypted restore runs in the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> with automatic rescan and progress feedback.

To restore an encrypted Quark wallet backup, copy the encrypted wallet.dat into the data folder, start the wallet, and enter the passphrase when asked. The restore checker runs the rescan and shows progress. If the window looks busy at "scanning block", leave it open and watch the progress bar until the scan finishes.

<!-- ARTICLE-BODY-BEGIN -->

## What an encrypted backup contains

An encrypted wallet.dat holds the same keys, locked with your passphrase. The blockchain data is not part of it. The file opens only with the exact passphrase you set when you encrypted the wallet.

Keep the passphrase with the backup copy but separate from the drive, for example in a password manager. The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-encrypt-passphrase.md">passphrase encryption walkthrough</a> explains how the passphrase was set.

## Restore the encrypted file and enter the passphrase

1. Install the release and start it once, then close it.
2. Copy your encrypted backup into the data folder as wallet.dat.
3. Start Quark Wallet.
4. Enter the passphrase when the wallet asks.
5. Wait for the restore checker to finish the rescan.

The standard restore steps, with the exact folder paths, are in the <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-restore.md">Quark Wallet restore guide</a>.

## Let the rescan finish

The restore flow prompts for the passphrase, runs the rescan, and shows progress until the scan completes. During the scan the wallet rebuilds the view of which transactions belong to your keys. Do not close the window while progress is moving.

If the window shows "scanning block" and the progress bar does not move, check that the wallet has free disk space and that the chain data is complete. Close other programs that compete for the same disk.

## If the passphrase is rejected

Check that Caps Lock is off and that the keyboard layout matches the one you used when you set the passphrase. If you wrote the passphrase down, copy it character by character. There is no way to reset the passphrase, so read the <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-password-forgotten.md">forgotten passphrase guide</a> before you try a new file.

Keep a backup copy of the encrypted file untouched. The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md">Quark Wallet backup guide</a> explains how to store it.

The restore flow needs the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> to run the rescan with progress feedback.

## FAQ

### Why does the restore stop at "scanning block"?
The wallet is rescanning the blockchain for your keys. On an older build the window froze with no feedback. The current release shows progress, so leave the window open.

### Can I restore an encrypted backup without the passphrase?
No. The passphrase locks the keys and there is no recovery phrase. Without the passphrase the file cannot be opened.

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
- [Quark Wallet restore guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-restore.md)
- [Passphrase encryption walkthrough](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-encrypt-passphrase.md)
- [Quark Wallet password forgotten](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-password-forgotten.md)
- [Quark Wallet backup guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)

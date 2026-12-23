![Quark Wallet recovery without wallet.dat guide](assets/quark-wallet-guide-article-banner.png)

# Quark Wallet Recovery Without wallet.dat

Where copies can still exist, what a paper key can do, and the hard limits.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


Use the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> to restore any wallet.dat copy you find.

Can you recover a Quark Wallet without wallet.dat? Only if another copy of the file exists, or if you hold a paper or private key. Without the file or a key, the funds on the blockchain stay unreachable. Nobody can recover keys from an address alone.

<!-- ARTICLE-BODY-BEGIN -->

## What can be recovered without wallet.dat

Your QRK sits on the blockchain under addresses controlled by private keys. Those keys exist only in wallet.dat or in a key you exported or printed. Recovery is possible when at least one of these is true:

- a backup copy of wallet.dat exists on a drive, a cloud folder you own, or another computer;
- you printed or exported a private key and still have it;
- the old computer still has the data folder on its disk.

If none of these is true, the keys are not stored anywhere else.

## Where a copy of wallet.dat can still exist

Check the usual places carefully. The data folder is %APPDATA%\Quarkcoin on Windows, ~/Library/Application Support/Quarkcoin on Mac, and ~/.quarkcoin on Linux. Look for backups on USB drives, old hard disks, email attachments you saved, and a spare computer.

A deleted file can sometimes be restored from the Recycle Bin or Trash before it is overwritten. Stop using the disk for other work while you look, and copy every wallet.dat candidate you find.

## If you only have a paper key

A paper key can move the funds into a new wallet. Install the current release, open Tools, and run the Legacy Key Inspector to check the key format and the address balance. Then import the key and sweep the funds to a fresh address.

The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-paper-wallet-import.md">paper wallet import guide</a> covers the inspector and the sweep step by step.

## When recovery is not possible

Without wallet.dat or a key, no tool can recreate your keys. Quark Wallet has no recovery phrase, and support cannot recover a file it does not have. The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-recovery-phrase.md">recovery phrase guide</a> explains the key model.

Backups are the only prevention. The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md">Quark Wallet backup guide</a> shows how to keep copies.

The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-exchange-custody.md">exchange custody comparison</a> explains how self-custody differs from exchange accounts.

Begin again with the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> and save a backup before you receive QRK.

## FAQ

### Can I recover my wallet without wallet.dat?
Only if you hold another copy of wallet.dat or a private key. Without the file or a key, the QRK on an address cannot be moved.

### Does Quark Wallet or its support recover lost files?
No. Nobody holds your keys. This is why the backup copy and passphrase matter more than any support ticket.

### I deleted wallet.dat. What should I do first?
Stop using the disk and check the Recycle Bin or Trash, then look through every backup drive and old computer for a copy of the file.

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
- [Quark Wallet backup guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md)
- [Recovery phrase guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-recovery-phrase.md)
- [Paper wallet import guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-paper-wallet-import.md)
- [Exchange custody comparison](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-exchange-custody.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)

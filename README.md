![Quark Wallet recovery, backup and restore guides](assets/quark-wallet-setup-install-guides-hub-banner.png)

# Quark Wallet Recovery: Backup, Restore and Stay Safe

Back up wallet.dat, restore it on any computer, and keep your passphrase private.

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


> The keys live only in wallet.dat on your computer. Take a backup with the File menu today and store the passphrase apart from it.

## What this recovery set covers

Quark Wallet is the official desktop wallet for the original Quark (QRK) network. It keeps your keys in one file named wallet.dat inside the data folder. There is no account, no recovery phrase and no server that holds a copy. That design puts you in full control, and it means the backup file and the passphrase are the whole safety plan.

These 13 guides cover that plan from every side. They show how to save a backup from the File menu, how to put the file back on the same computer or a new one, how to restore an encrypted backup, and how to bring in a paper wallet key or a private key. They explain what to do when a passphrase is forgotten, what a restore that shows an empty wallet means, and what to keep private. They also answer the common claims with facts you can check: how the wallet is distributed, how to read the network state in your own wallet, and how exchange custody differs from holding your own keys. Every guide starts with the current release from the block above.

## The backup steps that matter most

A backup takes a minute and protects the whole wallet. Open the File menu, choose Backup Wallet, and save the copy on a USB drive or a second disk that is not the computer. Keep the passphrase in a separate place, such as a password manager or a written note stored away from the drive. After a large receive or any change to the wallet, save a fresh copy and test that it opens by reading the [Quark Wallet restore guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-restore.md). The wallet also reminds you to back up after the first receive and checks that the saved copy opens.

## Guides by need

### Save and restore the wallet file

The [Quark Wallet backup guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md) shows the File menu route and how to test the saved copy. To put the file back on the same computer, follow the [restore wallet.dat guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-restore.md). When a restored wallet shows an empty balance, the [restore shows empty fix](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-restore-empty.md) lists the checks in order.

If the backup was saved with encryption, the [encrypted backup restore guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-encrypted-backup.md) covers the passphrase step and the automatic rescan.

### Keys and passphrases

A printed paper key can move funds into a new wallet; the [paper wallet import guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-paper-wallet-import.md) shows how to inspect and sweep it. For keys exported from another wallet, the [private key import guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-private-key-import.md) shows the import route.

When the passphrase is forgotten, the [password forgotten guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-password-forgotten.md) explains what you can try and what nobody can do. The [recovery phrase explainer](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-recovery-phrase.md) covers why Quark Wallet has none, and the [recovery without wallet.dat guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-recovery-without-wallet-dat.md) lists where another copy can still exist.

### Safety, facts and custody

The [Quark Wallet safety guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-safe.md) lists the habits that keep your keys private. The [Quark Coin scam facts guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-scam-facts.md) answers the common accusation with sources you can verify, and the [chain status check](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-chain-still-alive.md) shows how to read the network in your own wallet. Finally, the [exchange custody comparison](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-exchange-custody.md) explains where to keep long-term QRK.

## Common problems and quick fixes

| Symptom | First step | Full guide |
| --- | --- | --- |
| Restored wallet looks empty | Check the file name is wallet.dat and rescan | [Restore shows empty fix](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-restore-empty.md) |
| Encrypted backup asks for a passphrase | Use the passphrase set on that copy | [Encrypted backup guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-encrypted-backup.md) |
| Paper key will not import | Check the key format in the key inspector | [Paper wallet import guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-paper-wallet-import.md) |
| Passphrase forgotten | Restore a backup with a passphrase you know | [Password forgotten guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-password-forgotten.md) |

## Questions people ask

### Does Quark Wallet have a recovery phrase?
No. Quark Wallet has no recovery phrase and no seed words. The wallet.dat file and its passphrase are the only way to reach your keys, so keep a backup on a separate drive.

### What should I keep private?
Keep wallet.dat, your passphrase and any private key private. Share only your receiving address when you want QRK sent to you.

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


## About and license

These recovery guides describe Quark Wallet, the official desktop wallet for the original Quark (QRK) network, published by the Quark Project under the MIT license. Start with a backup from the [Quark Wallet backup guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md).

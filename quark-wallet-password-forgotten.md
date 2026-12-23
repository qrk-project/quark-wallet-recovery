![Quark Wallet password forgotten guide](assets/quark-wallet-guide-article-banner.png)

# Quark Wallet Password Forgotten: What You Can Do

Try the passphrase you remember, restore a backup, and know the limits.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


Passphrase tools in the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> let you change a passphrase you still know.

If you forgot your Quark Wallet passphrase, there is no reset and no recovery phrase. Try every passphrase you may have used, check your written notes, and restore an older backup copy of wallet.dat if you have one. Nobody can unlock the keys without the correct passphrase.

<!-- ARTICLE-BODY-BEGIN -->

## What the passphrase protects

The passphrase unlocks the encrypted keys in wallet.dat. The keys never leave your computer, and the wallet does not keep a copy of the passphrase anywhere. The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-encrypt-passphrase.md">passphrase encryption walkthrough</a> shows how the passphrase was set the first time.

## Try the passphrase you remember

Check every place you may have written it down. Look for a password manager entry, a paper note, or a message to yourself. Type carefully: Caps Lock, keyboard layout and leading or trailing spaces all change the result.

Common variations are a capital letter added at the start, a number added at the end, and a symbol typed on a different keyboard layout. Try those variations slowly, one at a time.

## Restore from a backup copy

A backup of wallet.dat taken before you set the passphrase, or with a different passphrase, can still open with its own passphrase. Copy the backup into the data folder under the name wallet.dat, start the wallet, and enter the passphrase that belongs to that copy.

The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-restore.md">Quark Wallet restore guide</a> shows where the data folder is on each system and how to rescan after the copy.

## What is not possible

Quark Wallet cannot reset the passphrase, and support cannot recover it. Any service that offers to unlock a wallet for a fee is asking for your money and your keys. Never send wallet.dat, a passphrase or a private key to anyone.

Keep the backup file safe while you think. The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md">Quark Wallet backup guide</a> explains how to keep the copies.

The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-safe.md">safety guide</a> covers the habits that prevent this situation in the first place.

Get the passphrase change and strength tools from the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a>.

## FAQ

### Can I reset my Quark Wallet passphrase?
No. The passphrase locks the keys and there is no reset. You need the exact passphrase or a backup copy with a passphrase you know.

### Does Quark Wallet have a recovery phrase for forgotten passwords?
No. Quark Wallet has no recovery phrase. The wallet.dat file and its passphrase are the only way to reach the keys.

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
- [Passphrase encryption walkthrough](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-encrypt-passphrase.md)
- [Quark Wallet backup guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md)
- [Quark Wallet safety guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-safe.md)
- [Quark Wallet restore guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-restore.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)

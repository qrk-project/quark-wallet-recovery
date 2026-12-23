![Does Quark Wallet have a recovery phrase guide](assets/quark-wallet-guide-article-banner.png)

# Does Quark Wallet Have a Recovery Phrase?

No. Learn what replaces it and how to protect wallet.dat instead.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


The key model described here is the same in the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> on every platform.

Quark Wallet does not have a recovery phrase. Your keys live in wallet.dat inside the data folder, and the only way to restore a wallet is to put that file back. Protect wallet.dat with a passphrase, keep at least two copies on separate drives, and store the passphrase away from the computer.

<!-- ARTICLE-BODY-BEGIN -->

## Quark Wallet uses wallet.dat, not a recovery phrase

Many newer wallets show twelve or twenty-four words and call them a recovery phrase. Quark Wallet does not work that way. The keys are stored in a single file named wallet.dat, created on first launch.

That design makes the file itself the backup. If the file is lost and no copy exists, the keys are gone. If a copy exists, the wallet opens with that file and you are back in control.

## What to do instead of a recovery phrase

1. Set a strong passphrase in Settings under Encrypt Wallet.
2. Open the File menu and choose Backup Wallet.
3. Store the saved wallet.dat on a USB drive or a second disk.
4. Store the passphrase separately, for example in a password manager.
5. Repeat the backup after every large receive or wallet change.

These five steps replace the recovery phrase in Quark Wallet, and they work on Windows, Mac and Linux.

## How to protect wallet.dat

Treat the file like the cash it controls. Do not upload it, do not email it, and do not share it with anyone. The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md">Quark Wallet backup guide</a> shows the File menu route and how to test the copy.

If someone asks for your recovery phrase, the request is not from Quark Wallet. Quark Wallet never asks for one because it does not exist. The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-safe.md">safety guide</a> lists the phrases and habits that protect you.

## When you only have a paper key

If the wallet.dat file is gone but you still hold a printed paper key, the key can bring the funds into a new wallet. The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-paper-wallet-import.md">paper wallet import guide</a> shows how to inspect and sweep it.

If no file and no paper key exist, read the <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-recovery-without-wallet-dat.md">recovery without wallet.dat guide</a>.

Start again from the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> and take a backup on the first day.

## FAQ

### Is there any seed phrase for Quark Wallet?
No. Quark Wallet has no recovery phrase and no seed words. The wallet.dat file is the only backup of your keys.

### Why does Quark Wallet not show a recovery phrase?
The wallet keeps keys only in wallet.dat on your computer. Nothing else holds them, so no phrase exists to recover the wallet.

### Can I write down the keys as a recovery phrase?
Some wallets store keys as words, but Quark Wallet does not use that format. Keep the wallet.dat backup and the passphrase instead.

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
- [Recovery without wallet.dat guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-recovery-without-wallet-dat.md)
- [Quark Wallet safety guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-safe.md)
- [Paper wallet import guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-paper-wallet-import.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)

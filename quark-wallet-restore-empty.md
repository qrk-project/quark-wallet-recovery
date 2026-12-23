![Quark Wallet restore shows empty fix](assets/quark-wallet-guide-article-banner.png)

# Quark Wallet Restore Shows Empty: How to Fix It

Fix the file name, run the restore checker, and rescan the chain.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


The restore checker is built into the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> and flags file name problems before launch.

An empty wallet after a restore almost always means the restored file is not named exactly wallet.dat, or the wallet has not scanned the chain yet. Name the file wallet.dat, put it in the data folder, run the restore checker, and let the rescan finish. Then wait for the wallet to sync before you judge the balance.

<!-- ARTICLE-BODY-BEGIN -->

## The filename rule that fixes most empty restores

Quark Wallet opens only the file named wallet.dat in its data folder. A backup named quark-backup.dat or old wallet.dat is ignored, and the app creates a fresh empty wallet.dat beside it.

Close the app, rename your backup to wallet.dat, and copy it into the data folder, replacing the empty file. On Windows the folder is %APPDATA%\Quarkcoin, on Mac it is ~/Library/Application Support/Quarkcoin, and on Linux it is ~/.quarkcoin.

## Use the restore checker and rescan

The restore checker validates the file name, offers the rescan, and confirms the address and balance counts after the restore. Open Settings and choose Restore Check, or run the rescan from the same menu. Wait for the scan to finish before you close the window.

The full file placement steps sit in the <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-restore.md">Quark Wallet restore guide</a>.

If you restored from an encrypted file, read the <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-encrypted-backup.md">encrypted backup guide</a> first.

## Check the sync state

A wallet that is still downloading blocks shows an empty balance until it catches up. Open the status bar and check the peer count and block height. When the height matches the network tip, the correct balance appears.

If the height does not move, the wallet is not synced yet. The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md">data folder guide</a> confirms the folder holds the right wallet.dat while the sync runs.

## If the balance is still zero

Confirm that the backup file is the right one: the file size should be close to the original. A zero-byte file or a shortcut copied instead of the file cannot be read.

Install the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> and run the restore checker again.

If the balance stays empty after a full sync and rescan, read the <a href="https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-balance-zero.md">balance zero guide</a> for the remaining checks.

## FAQ

### Why does my restored wallet show zero balance?
The file is probably not named exactly wallet.dat, or the wallet has not synced and rescanned yet. Fix the name, run the restore checker, and wait for the sync.

### How long does the rescan take after a restore?
The scan reads the blockchain for keys in your file. It takes minutes to hours depending on how much chain data is already on disk.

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
- [Quark Wallet data folder guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md)
- [Encrypted backup guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-encrypted-backup.md)
- [Balance zero guide](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-balance-zero.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)

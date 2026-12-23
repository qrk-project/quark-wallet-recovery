![Quark Wallet private key import guide](assets/quark-wallet-guide-article-banner.png)

# How to Import a Private Key into Quark Wallet

Import the key locally, sweep to a fresh address, and back up.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


The key import tools run inside the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> and never send a key off your computer.

To import a private key into Quark Wallet, wait for the wallet to sync, open Tools, choose Import Private Key, paste the key, and confirm. Then sweep the funds to a fresh receiving address from your own wallet and save a backup. Only paste a private key into the wallet on your own computer.

<!-- ARTICLE-BODY-BEGIN -->

## Before you import a private key

Let the wallet finish syncing and make sure you have a backup of your current wallet.dat. The import writes a new key into your wallet file, so a fresh backup protects the keys you already hold.

Keep the key off websites, chat messages and email. The wallet has no reason to ask for a key on a web page. Read the <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-safe.md">Quark Wallet safety guide</a> before you handle an old key.

## Import the key in Quark Wallet

1. Open Quark Wallet and confirm the status bar shows a full sync.
2. Open Tools, then Import Private Key.
3. Paste the private key and confirm the import.
4. Open the Receive tab and check that the new address is listed.
5. Wait for the rescan to show the balance at that address.

The key stays on your computer inside wallet.dat. The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-paper-wallet-import.md">paper wallet import guide</a> covers the legacy key inspector if the key is rejected.

## Sweep to a fresh address

1. Open the Receive tab and copy a fresh address from your own wallet.
2. Open the Send tab, paste that address, and send the full imported balance.
3. Review the fee and confirm the send.
4. Wait for the transaction to confirm.

The sweep moves the QRK to an address whose key you control inside wallet.dat. The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-send-qrk.md">QRK send and receive guide</a> shows the confirmation states.

## Back up after the import

Open the File menu and choose Backup Wallet. Save the new copy to a separate drive. The imported key now lives in wallet.dat, so the old backup does not include it.

The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md">Quark Wallet backup guide</a> shows how to test that the new copy opens.

Get the import tools from the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> for Windows, Mac and Linux.

## FAQ

### Where do I paste a private key in Quark Wallet?
Open Tools, then Import Private Key, paste the key, and confirm. The tool runs locally inside the wallet.

### Should I leave funds on an imported address?
Sweep the funds to a fresh address from your own wallet. The fresh key sits in wallet.dat and has no history with old tools.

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
- [Paper wallet import guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-paper-wallet-import.md)
- [QRK send and receive guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-send-qrk.md)
- [Quark Wallet safety guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-safe.md)
- [Quark Wallet backup guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)

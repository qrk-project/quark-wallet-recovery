![Is Quark Wallet safe to use guide](assets/quark-wallet-guide-article-banner.png)

# Is Quark Wallet Safe to Use?

Where keys live, how to download, and what to keep private.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


Get the official build only from the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> and verify its checksum.

Yes, Quark Wallet is safe to use when you download it from the official release and protect your wallet file. The wallet keeps your keys on your own computer in wallet.dat, encrypts them with a passphrase, and has no account or recovery phrase that a server could leak. Your job is to keep the file and passphrase private and backed up.

<!-- ARTICLE-BODY-BEGIN -->

## Where your keys live

Quark Wallet is a full-node desktop wallet. It downloads the Quark blockchain, checks every block, and stores your keys in wallet.dat inside the data folder. The keys stay on your computer. The Quark Project does not hold a copy and cannot spend your QRK.

Because the keys are local, the passphrase and the backup file are the whole security model. The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-encrypt-passphrase.md">passphrase encryption walkthrough</a> shows how to lock the file.

## Download only from the official release

Get Quark Wallet from the release block above or the release page on GitHub. Never install a copy sent in a message, offered in an ad, or linked from a video. The wallet is MIT licensed open source, so anyone can publish a modified copy under another name.

Compare the SHA-256 checksum of the file with the value on the release page before you open it. The download block on this page lists the value for each platform.

## Passphrase and backup habits

Set a strong passphrase in Settings, then save a backup of wallet.dat on a separate drive. Store the passphrase away from the computer. Repeat the backup after a large receive or a wallet change.

These habits matter more than any antivirus tool, because a copied wallet.dat without the passphrase still cannot be spent. The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md">Quark Wallet backup guide</a> shows the File menu route.

## What to keep private

Never share these with anyone, and never type them on a website:

- wallet.dat and any copy of it
- your passphrase
- a private key or a paper wallet key
- a signed transaction or a screen that shows your keys

Your receiving address is safe to share; it is how people send you QRK. If a message asks for a passphrase or a private key, it is not from Quark Wallet.

## Check the numbers yourself

Trust comes from things you can verify. The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-scam-facts.md">Quark Coin scam facts guide</a> answers the common accusation with sources.

The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-chain-still-alive.md">chain status check</a> shows how to read the live network state in your own wallet.

Install the official build from the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> on Windows, macOS or Linux.

## FAQ

### Is Quark Wallet safe to use?
Yes, when you install the official release and protect wallet.dat with a passphrase and backups. Your keys stay on your computer and no server holds them.

### What should I keep private?
Keep wallet.dat, your passphrase and any private key private. Share only your receiving address when you want QRK sent to you.

### Can someone steal my QRK with my receiving address only?
No. A receiving address can only receive. Spending needs the private key inside wallet.dat or the paper key.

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
- [Quark Coin scam facts guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-scam-facts.md)
- [Chain status check](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-chain-still-alive.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)

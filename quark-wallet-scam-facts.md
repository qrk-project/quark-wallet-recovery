![Is Quark Coin a scam facts guide](assets/quark-wallet-guide-article-banner.png)

# Is Quark Coin a Scam? Quark Wallet and QRK Facts

What Quark Coin is, how the wallet is distributed, and what to verify.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


Install only the official build from the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> and compare its checksum.

Quark Coin is a real, open blockchain launched in 2013, and Quark Wallet is its official desktop wallet published by the Quark Project under the MIT license. Older forum debates about the early distribution are allegations, not findings. Judge the wallet by what you can verify: the official repository, the release files, the source code and the checksums.

<!-- ARTICLE-BODY-BEGIN -->

## What Quark Coin is

Quark Coin, also written QuarkCoin, ticker QRK, is a peer-to-peer cryptocurrency on its own chain launched in 2013. The chain uses proof of work and proof of stake to confirm transactions, and miners can earn block rewards. The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-what-is-quark-coin.md">Quark Coin explainer</a> covers the coin and its ticker in more detail.

## How Quark Wallet is distributed

Quark Wallet is published by the Quark Project, a decentralized project, on the GitHub account qrk-project. The source is open under the MIT license, and release files with SHA-256 checksums are listed in the download block above. You can read the code, check the repository history and compare the checksum of every file.

Fake copies exist for every popular wallet. Download only from this site or the release page, and never from a message, an ad or a video. The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-safe.md">safety guide</a> covers the verification steps.

## What the wallet never asks for

Quark Wallet never asks for a recovery phrase, because there is no recovery phrase. It never asks you to type wallet.dat, a passphrase or a private key on a website. It never charges a fee to unlock your wallet, and it never sends your keys to a server.

If someone contacts you with any of those requests, do not answer. Your receiving address is the only thing you share when you want QRK sent to you.

## Check the network and the release yourself

Open Quark Wallet and read the status bar: peer count, last block time and chain height. When the height rises, the chain is advancing. The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-chain-still-alive.md">chain status check</a> explains each reading.

Holding on an exchange is a separate risk from holding in your own wallet. The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-exchange-custody.md">exchange custody comparison</a> explains the difference.

For a fresh start, install the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> and save a backup before you receive QRK.

## FAQ

### Is Quark Coin a scam?
Quark Coin is an open blockchain launched in 2013, and Quark Wallet is the official MIT-licensed desktop wallet. Judge it by the public code and the checksums you can verify.

### Why do old forum threads call Quark a scam?
Early threads argued about the launch distribution and moderation. Those posts are allegations from 2013, not findings, and they do not describe the current wallet.

### How do I know my Quark Wallet download is genuine?
Download from the official release block or the GitHub release page, then compare the SHA-256 checksum with the published value.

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
- [Quark Wallet safety guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-safe.md)
- [What is Quark Coin explainer](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-what-is-quark-coin.md)
- [Chain status check](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-chain-still-alive.md)
- [Exchange custody comparison](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-exchange-custody.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)

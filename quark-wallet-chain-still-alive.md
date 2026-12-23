![Is the Quark chain still alive status check](assets/quark-wallet-guide-article-banner.png)

# Is the Quark Chain Still Alive? Quark Wallet Network Check

Read the status bar, compare the height, and know what your keys need.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


Use the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> to read the live chain state in your own wallet.

You can check the Quark network in your own wallet. Open Quark Wallet, read the status bar, and compare the block height with the last block time from connected peers. When the height rises and blocks are recent, the chain is advancing. Your keys stay in wallet.dat and your QRK stays on the chain regardless of peer count.

<!-- ARTICLE-BODY-BEGIN -->

## Check the network in your own wallet

Open Quark Wallet and look at the status bar. It shows the peer count, the last block time, the chain height and a plain-language state: connected, catching up or stalled. This reading comes from the network peers your wallet talks to.

For a second view, compare the height with a public Quark block explorer. Two independent readings that agree give you a clear answer.

## Read block height and peers

| Reading | What it means | Next step |
| --- | --- | --- |
| Height rising with recent blocks | The chain is advancing | No action |
| Height rising slowly | Catching up after a restart | Leave the wallet open |
| Height frozen, peers above zero | Wallet stalled on chain data | Follow the not syncing fix |
| Peers at zero | No peer connection | Follow the no connections fix |

The network check built into the wallet compares the local height with seed nodes and reports whether the chain is advancing, so you can tell a slow sync from a stalled one.

## What to do if the height stops

Open the <a href="https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-not-syncing.md">not syncing fix</a> and work through the checks in order: restart, confirm the current release, then rebuild chain data with wallet.dat kept.

If the peer count sits at zero, the <a href="https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-no-connections.md">no connections fix</a> covers the firewall, peer list and log checks.

## What the chain means for your keys

Your keys live in wallet.dat on your own computer. The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-what-is-quark-coin.md">Quark Coin explainer</a> describes the coin and the chain.

The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-safe.md">safety guide</a> explains why the wallet holds keys locally, and peer count never changes the keys in the file.

Install the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> for the complete status bar and the in-wallet network check.

## FAQ

### Does my QRK depend on the network status?
No. Your keys stay in wallet.dat and your QRK stays on the chain. Network status only decides when the wallet can show the latest balance and send new payments.

### How do I know the Quark chain is not dead?
Open the status bar in your wallet and check that block height rises with recent block timestamps. Compare the height with a public explorer for a second reading.

### My height stopped moving while peers stay connected. What now?
Restart the wallet, then follow the not syncing fix to rebuild chain data while keeping wallet.dat.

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
- [Not syncing fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-not-syncing.md)
- [No connections fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-no-connections.md)
- [What is Quark Coin explainer](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-what-is-quark-coin.md)
- [Quark Wallet safety guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-safe.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)

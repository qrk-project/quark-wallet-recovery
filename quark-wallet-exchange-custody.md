![Quark Wallet or exchange custody comparison](assets/quark-wallet-guide-article-banner.png)

# Quark Wallet or Exchange: Where to Keep QRK

How self-custody differs from exchange custody and what you control.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


Self-custody starts with the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> on Windows, macOS or Linux.

Quark Wallet keeps your keys on your own computer, so you control your QRK directly. An exchange holds the keys for you and credits your account balance, which is convenient for trading but depends on the exchange staying open and honest. For long-term holdings, self-custody in Quark Wallet removes that third-party risk.

<!-- ARTICLE-BODY-BEGIN -->

## How exchange custody differs from Quark Wallet

When QRK sits on an exchange, the exchange controls the private keys and you hold an account balance. You can trade there, but you withdraw only while the exchange processes withdrawals. When an exchange pauses withdrawals or closes, funds can be stranded.

With Quark Wallet, the keys live in wallet.dat on your computer, and no third party can freeze or move your QRK. You answer for the backup and the passphrase yourself. The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-safe.md">safety guide</a> covers those duties.

## Feature comparison

| Point | Quark Wallet | Exchange account |
| --- | --- | --- |
| Who holds the keys | You, in wallet.dat | The exchange |
| Account sign-up | None | Required |
| Withdrawal control | You send at any time | Exchange sets limits and pauses |
| Fee to hold | None | Exchange terms apply |
| Backup duty | You keep wallet.dat | Exchange holds funds |
| Closes if the operator fails | No | Yes, funds may be stranded |

## Closed exchange accounts and recovery

If an exchange closed or delisted QRK while you held a balance, Quark Wallet cannot recover those funds. The coins were under the exchange's keys, not yours. Contact the exchange or its appointed administrator and keep your account records.

A wallet can only move coins that sit under the keys in its own wallet.dat. The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md">Quark Wallet backup guide</a> explains how to keep your own keys safe.

The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-restore.md">restore guide</a> shows how to bring a saved backup back into a working wallet.

## Move QRK from an exchange to your wallet

1. Install the release and wait for the sync.
2. Open the Receive tab and copy an address.
3. Open your exchange withdrawal page and paste the address.
4. Send a small test amount first, confirm it arrives, then send the rest.

The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-send-qrk.md">QRK send and receive guide</a> shows the confirmation states for a receive.

Get the wallet from the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> and take a backup before your first deposit.

## FAQ

### Can the wallet recover funds left on a closed exchange?
No. Funds held on an exchange are under the exchange's keys. Quark Wallet can only move QRK controlled by the keys in your wallet.dat.

### Should I keep QRK on an exchange or in a wallet?
Keep long-term holdings in Quark Wallet under your own keys. Use an exchange only for trades you plan to complete and withdraw.

### Is a wallet safer than an exchange?
A wallet removes the risk that an exchange freezes or loses your funds. It puts the backup and passphrase duty on you, so keep two copies of wallet.dat.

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
- [Quark Wallet restore guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-restore.md)
- [Quark Wallet safety guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-safe.md)
- [QRK send and receive guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-send-qrk.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)

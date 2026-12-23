![Quark Wallet paper wallet import fix](assets/quark-wallet-guide-article-banner.png)

# Quark Paper Wallet Import: Fix a Key That Will Not Import

Check the key format, use the inspector, and sweep the funds safely.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


The legacy key inspector and import tools are in the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> on Windows, macOS and Linux.

If a Quark paper wallet key will not import, check that the key is complete, use the legacy key inspector in Quark Wallet to see whether it matches an address with QRK, and import it again with the right tool. Never keep trying variations and never type a private key on a website. If the key starts with an L, the inspector explains whether it belongs to a Quark address.

<!-- ARTICLE-BODY-BEGIN -->

## What a Quark paper key looks like

A paper wallet holds a private key, often printed with its matching address. Quark keys are long strings of letters and digits, and one character matters. Copy the key exactly, with no spaces and no missing characters, and check the address printed next to it.

Compare the public address with a block explorer to confirm that the QRK still sits there. The funds stay on chain until you sweep them into your wallet.

## Use the legacy key inspector

Open Quark Wallet, choose Tools, then Legacy Key Inspector. Paste the private key and choose Check. The inspector reads the key format and prefix, reports whether the key is valid for Quark, and shows whether it matches an address with a balance.

If the inspector reports an invalid key, compare the printed key with the entry. A key that begins with L is a different format, and the inspector tells you so instead of failing without an answer. Never paste the key into a website or a chat message; the inspector runs inside the wallet on your computer.

## Import the key and sweep the funds

1. Let Quark Wallet finish syncing.
2. Open Tools, then Import Private Key, and paste the valid key.
3. Confirm the imported address and the balance shown.
4. Open the Send tab and send the full balance to a fresh receiving address from your own wallet.
5. Wait for the sweep to confirm.

The sweep moves the QRK to an address whose key sits in your wallet.dat. After the sweep confirms, the old paper key holds no funds. The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-private-key-import.md">private key import guide</a> shows the import fields in detail.

## If the key is the only copy of your QRK

Keep the paper key in a safe place until the sweep confirms. If you have no backup besides the paper, read the <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-recovery-without-wallet-dat.md">recovery without wallet.dat guide</a>.

Read the <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-safe.md">Quark Wallet safety guide</a> before you store or share the key.

After the sweep, save a fresh backup of wallet.dat. The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md">backup guide</a> shows how.

The import tools come from the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> for Windows, Mac and Linux.

## FAQ

### Why will my paper wallet private key not import?
The key may be incomplete, copied with extra spaces, or in a different format. Run it through the legacy key inspector, which reports the exact reason.

### My paper key starts with L. Is it a Quark key?
Paper keys from older tools can use the L prefix. The legacy key inspector tells you whether the key is valid for Quark and whether it matches an address with QRK.

### Is it safe to import a paper key in Quark Wallet?
Yes. The inspector and import tools run locally in the wallet. Never enter a private key on a website or send it in a message.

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
- [Private key import guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-private-key-import.md)
- [Recovery without wallet.dat guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-recovery-without-wallet-dat.md)
- [Quark Wallet safety guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-safe.md)
- [Quark Wallet backup guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)

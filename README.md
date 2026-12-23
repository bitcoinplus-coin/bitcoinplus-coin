![Bitcoin Plus wallet, staking and security guides](assets/bitcoin-plus-wallet-staking-xbc-guide-profile-banner.png)

# Bitcoin Plus

Official repositories for the Bitcoin Plus (XBC) desktop wallet, its wallet, staking and security guides, and the network tools behind the coin.

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


> Every repository on this account belongs to the Bitcoin Plus project, and every guide links back to the official release page.

## What Bitcoin Plus does

Bitcoin Plus (XBC) is a proof-of-stake coin with a capped supply of 1,000,000 coins, 20% Proof-of-Stake block rewards and the X13 hashing algorithm. The project publishes BitcoinPlus Core, a full desktop wallet for Windows, macOS and Linux that keeps keys in wallet.dat, sends and receives XBC and stakes coins while the wallet is online.

This account holds the wallet source and its releases, three guide hubs that answer the questions holders ask most, a DNS seeder for peer discovery and the X13 hash library used by the coin. The wallet is a full node client, so it stores the block chain data next to your wallet file and connects to XBC peers directly instead of asking a server for balances.

Every guide is written for a reader who wants a working wallet: short answer first, then the steps, then the next action. Each guide opens with the download buttons for the current release, because the first fix for almost every wallet problem is the latest version. The release page carries all three installers with their SHA-256 values, so you can check any download before you open it.

The repositories work as one set. The desktop wallet repository holds the code and the releases; the three guide hubs explain how to use, stake and protect it; and the seeder and hash library cover the network side of the same coin. Start from the need that brought you here and follow the link in the table below.

## Guides by need

| Need | Repository | Start with |
| --- | --- | --- |
| Download, install, back up, restore and fix the desktop wallet | [bitcoin-plus-wallet](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet) | [Wallet download guide](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-download-guide.md) |
| Stake XBC, read rewards, check supply, mining and coin basics | [bitcoin-plus-staking](https://github.com/bitcoinplus-coin/bitcoin-plus-staking) | [Staking guide](https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-staking-guide.md) |
| Verify a download, avoid scams, keep UK tax records and check status | [bitcoin-plus-security](https://github.com/bitcoinplus-coin/bitcoin-plus-security) | [Fake download guide](https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-wallet-fake-download.md) |
| Read the wallet source, the release page and the checksum table | [xbc-desktop-wallet](https://github.com/bitcoinplus-coin/xbc-desktop-wallet) | [Project status guide](https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-project-status.md) |
| See every guide and tool from one profile page | [bitcoinplus-coin](https://github.com/bitcoinplus-coin/bitcoinplus-coin) | [Profile overview](https://github.com/bitcoinplus-coin/bitcoinplus-coin) |
| Understand node discovery and peer statistics | [bitcoinplus-seeder](https://github.com/bitcoinplus-coin/bitcoinplus-seeder) | [Node and seeder guide](https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-node-seeder.md) |
| Read the thirteen hash functions of X13 | [x13-hash](https://github.com/bitcoinplus-coin/x13-hash) | [Mining and X13 guide](https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-mining.md) |

## How to check a download before you open it

Open the release page of the xbc-desktop-wallet repository and compare the three file names with the table at the top of this page. The Windows file is bitcoinplus-wallet-v2.8.4-windows.exe, the macOS file is bitcoinplus-wallet-v2.8.4-mac.dmg and the Linux file is bitcoinplus-wallet-v2.8.4-linux64.tar.gz.

Next, run the checksum command for your system in the folder that holds the download: `certutil -hashfile <file> SHA256` on Windows, `shasum -a 256 <file>` on macOS and `sha256sum <file>` on Linux. Compare the printed value with the SHA-256 value on the release page. Every character must match, and a changed value means the file is not the release file, so delete it and download again.

## Popular questions

### Where do I download the official Bitcoin Plus wallet?

Open the release page of the xbc-desktop-wallet repository and pick the file for your operating system. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-download-guide.md">wallet download guide</a> lists the three files and the checksum command for each one.

### How do I back up my XBC?

Use File > Backup Wallet in the desktop wallet, or run the backupwallet command, and keep the copy on a separate drive. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-backup-guide.md">wallet backup guide</a> explains what the backup file contains and how to store it.

### How does XBC staking work?

Coins that are mature and sit in an unlocked, online wallet take part in block creation under the 20% Proof-of-Stake rule. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-staking-guide.md">staking guide</a> covers maturity, rewards and the status panel.

### How can I tell a fake wallet download from the real one?

Compare the file name and the SHA-256 value with the official release page before you open anything. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-wallet-fake-download.md">fake download guide</a> shows the checks step by step.

## Repositories

- [xbc-desktop-wallet](https://github.com/bitcoinplus-coin/xbc-desktop-wallet) holds BitcoinPlus Core, the desktop wallet source and the official release page for Windows, macOS and Linux.
- [bitcoin-plus-wallet](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet) holds the wallet guides for download, setup, update, backup, restore, send, receive, sync and balance checks.
- [bitcoin-plus-staking](https://github.com/bitcoinplus-coin/bitcoin-plus-staking) holds the staking and network guides for proof of stake, coin maturity, rewards, supply, inflation, mining, nodes and the block explorer.
- [bitcoin-plus-security](https://github.com/bitcoinplus-coin/bitcoin-plus-security) holds the security and trust guides for fake downloads, scams, seed phrase safety, giveaways, UK tax records and project status.
- [bitcoinplus-coin](https://github.com/bitcoinplus-coin/bitcoinplus-coin) is this profile repository, which maps every guide and tool on the account in one page.
- [bitcoinplus-seeder](https://github.com/bitcoinplus-coin/bitcoinplus-seeder) holds the DNS seeder crawler that checks XBC nodes and keeps peer statistics for fast discovery.
- [x13-hash](https://github.com/bitcoinplus-coin/x13-hash) holds the C hash library with the thirteen hash functions of the X13 algorithm.

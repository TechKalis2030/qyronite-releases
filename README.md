# Qyronite for Windows

Download the Windows x64 ZIP for the program you want, extract it, and run the file shown below. The ZIPs include the Node.js runtime.

| Program | ZIP and checksum | Run after extraction |
| --- | --- | --- |
| Node 1.5.1 | [Download ZIP](https://github.com/TechKalis2030/qyronite-releases/releases/download/node-v1.5.1/Qyronite-Node-1.5.1-win-x64.zip) · [SHA-256](https://github.com/TechKalis2030/qyronite-releases/releases/download/node-v1.5.1/Qyronite-Node-1.5.1-win-x64.zip.sha256) | `Start-QyroniteNode.cmd` |
| Wallet 1.8.2 | [Download ZIP](https://github.com/TechKalis2030/qyronite-releases/releases/download/wallet-v1.8.2/Qyronite-Wallet-1.8.2-win-x64.zip) · [SHA-256](https://github.com/TechKalis2030/qyronite-releases/releases/download/wallet-v1.8.2/Qyronite-Wallet-1.8.2-win-x64.zip.sha256) | `Qyronite-Wallet.exe` |
| Miner 1.8.1 | [Download ZIP](https://github.com/TechKalis2030/qyronite-releases/releases/download/miner-v1.8.1/Qyronite-Miner-1.8.1-win-x64.zip) · [SHA-256](https://github.com/TechKalis2030/qyronite-releases/releases/download/miner-v1.8.1/Qyronite-Miner-1.8.1-win-x64.zip.sha256) | `Start-QyroniteMiner.cmd` |

Mainnet block **500** activates a **60-second target** and **5 QYRC base mining reward**. At block **520**, the mainnet proof of work switches from SHA-512 to RandomX.

- **Node 1.5.1** verifies the chain, uses a second public sync endpoint when the default is unavailable, and reports directly to the Cloudflare explorer when public map sharing is enabled.
- **Wallet 1.8.2** uses the Qyronite coin icon in Windows and includes the setup and recovery wizard, recovery-key registration and confirmation counts. To update an existing wallet, close it, extract the new ZIP into a separate folder, and run `Update-InstalledWallet.cmd` to preserve its data and settings.
- **Miner 1.8.1** mines on one hashing thread with a default average budget of 25% of one logical CPU. Start with `Start-With-Public-Map.cmd` to share the miner's ID, hash rate, and current mining connection on the explorer.

Verify a downloaded ZIP with `Get-FileHash -Algorithm SHA256 .\Qyronite-Node-1.5.1-win-x64.zip` in PowerShell and compare the output with the published checksum.

[All releases](https://github.com/TechKalis2030/qyronite-releases/releases) · [Qyronite Explorer](https://qyronite-explorer.pages.dev/) · [Official download checksums](https://qyronite-explorer.pages.dev/downloads/SHA256SUMS.txt)

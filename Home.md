# Deterministic Zelnode and Zelflux Install Guide
This guide will be using the install script using Hetzner's VPS platform
## Requirements
* Collateral (10K Basic/ 25K Super/ 100K BAMF) [Exchange List](https://www.coingecko.com/en/coins/zelcash#markets)
* Control wallet and will recommend to use [Zelcore](https://zel.network/project/zelcore/download.html)
* SSH client such as [MobaXterm](https://mobaxterm.mobatek.net/download.html) or [Putty](https://www.putty.org/)
* VPS that meets the required specs for the tier
  * BAMF | 8vCore | 32GB RAM | 600GB SSD | 6TB total monthly bandwidth @ 100mbps+
  * Super | 4vCore | 8GB RAM | 150GB SSD | 4TB total monthly bandwidth @ 100mbps+
  * Basic | 2vCore | 4GB RAM | 50GB SSD | 2.5TB total monthly bandwidth @ 100mbps+
## Setting up Control Wallet
**1. Login to your Zelcore account and set automatic log out to never. Also while in settings go to asset management and turn full node encryption off for now.**

![Screenshot_1](https://user-images.githubusercontent.com/47246006/75715564-76fcbc00-5c82-11ea-9311-7ca22a586ca8.png)
![Screenshot_2](https://user-images.githubusercontent.com/47246006/75715580-7c5a0680-5c82-11ea-947b-22c6f3ef4313.png)
##
**2. Select Zel from your portfolio, click on the 3 dots in top right corner to see options, and start full node.**

 ![Screenshot_3](https://user-images.githubusercontent.com/47246006/75716050-597c2200-5c83-11ea-8534-e87a2e4fddec.png)
##
**3. If you don't have a Sapling address create one first and backup your private keys. To create a Sapling address click on Receive and then New Sapling Address. Now click on Tools, Wallet Management, then Import/Export. Click to choose path on Export option and export to a location of your choice.**

![Screenshot_4](https://user-images.githubusercontent.com/47246006/75717570-34d57980-5c86-11ea-8d32-152f82b24e50.png)
![Screenshot_5](https://user-images.githubusercontent.com/47246006/75717580-39019700-5c86-11ea-9ca1-127f968d9c93.png)
##
**4. Send the exact amount of Zel for your Zelnode collateral all in one transaction no more no less.




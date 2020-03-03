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

![Screenshot_3](https://user-images.githubusercontent.com/47246006/75739057-b8a85980-5cb8-11ea-8557-e32e3b191339.png)
##
**3. If you don't have a Sapling address create one first and backup your private keys. To create a Sapling address click on Receive and then New Sapling Address. Now click on Tools, Wallet Management, then Import/Export. Click to choose path on Export option and export to a location of your choice. Save this offline somewhere safe. Also backup the wallet.dat file which you could find in your appdata roaming folder(Windows), library app folder(Mac), or .zelcash(Linux).**

![Screenshot_4](https://user-images.githubusercontent.com/47246006/75717570-34d57980-5c86-11ea-8d32-152f82b24e50.png)
![Screenshot_5](https://user-images.githubusercontent.com/47246006/75717580-39019700-5c86-11ea-9ca1-127f968d9c93.png)
##
**4. Click on Receiving Address and copy one of your transparent address you want to send your collateral to. Send the exact amount of Zel for your Zelnode collateral to the transparent address you just copied all in one transaction no more no less. Keep in mind with this upgrade to deterministic Zelnodes you now how to wait 100 confirmations(3.5 hours) before starting your Zelnode. So before moving on to the next step go do something and kill some time.**
## 
**5. Now time to setup the Zelnode on the VPS. Whether you use Vultr, Digital Ocean, or Hetzner make sure you select the right server with the hardware specs you need for the Zelnode you are trying to setup. You will fail to get the Zelnode on the network if you try on a server that doesn't meet the requirements. Following images are from Hetzner and for a Super Zelnode. Select a location, choose Ubuntu 18.04 as your OS(recommended), name your server, and create and buy.**

![Screenshot_2](https://user-images.githubusercontent.com/47246006/75742670-32dddb80-5cc3-11ea-9326-ec91f66fe2f2.png)
![Screenshot_4](https://user-images.githubusercontent.com/47246006/75742680-38d3bc80-5cc3-11ea-80f5-3dbaecc02124.png)
![Screenshot_5](https://user-images.githubusercontent.com/47246006/75742696-3cffda00-5cc3-11ea-90d9-300236f70c29.png)
![Screenshot_6](https://user-images.githubusercontent.com/47246006/75742713-48530580-5cc3-11ea-8196-a6ff05581051.png)
![Screenshot_7](https://user-images.githubusercontent.com/47246006/75742718-4be68c80-5cc3-11ea-843f-6b74ab61d68b.png)
![Screenshot_8](https://user-images.githubusercontent.com/47246006/75742721-5012aa00-5cc3-11ea-8645-1b53c4cc7f71.png)
## 
**5. In the Zelnodes section which is in the bottom right select the Zelnode Wizard to start your Zelnode configuration.**

![Screenshot_1](https://user-images.githubusercontent.com/47246006/75741303-0d4ed300-5cbf-11ea-9124-5171b7852974.png)
##






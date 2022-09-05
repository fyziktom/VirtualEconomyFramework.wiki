### What is IPFS

The Interplanetary File System is a protocol and peer-to-peer network for storing and sharing data in a distributed file system. IPFS uses content-addressing to uniquely identify each file in a global namespace connecting all computing devices. As it can be seen in the graphic, there is no centralized server that serves user requests, but instead it is a distributed file system with a peer to peer networking.

![](https://ve-framework.com/ipfs/QmVpXPiycpLhnXX5HHbLSyW8FzWTDnV4dDJqQZwtGzWVeP)

![](https://ve-framework.com/ipfs/QmNfG4oCL1J6zKZhXBhjR5deLX3eAViCEvYJrJxdMg5Gk6)

Source: https://medium.com/coinmonks/a-hands-on-introduction-to-ipfs-ee65b594937

![](https://ve-framework.com/ipfs/QmWmtrQaupPgTtaUVCPu8jjMhbAWdYAuFGMZXHqWy4FtaP)

Source: https://hackernoon.com/ipfs-ed2952cb748b


### Install IPFS Desktop

IPFS Desktop bundles an IPFS node, file manager, peer manager, and content explorer into a single, easy-to-use application.

Installation Link: https://docs.ipfs.io/install/ipfs-desktop/#windows

After installation, the IPFS Desktop should look something similar to the following screen shot.

![IPFS Desktop](https://ve-framework.com/ipfs/QmerioyuCcYCdfzFhLFkQLiGpn5YcAXWiT9asNiUhcZWhn)

### Publish VENFT APP to a local folder

* From Visual Studio right click on the project to be deployed to IPFS and click publish.
* Please follow the screen shots below.
* The third screen shot has the output we need.

![Publish VENFT App - I](https://ve-framework.com/ipfs/QmXRNjSbTF2p4G7ofmPBShGiBc4NUnaAj9yhAgeDkvZ3c5)

![](https://ve-framework.com/ipfs/QmV4gG9DSCWFcAa6z5iZJwaoLZcDxrZu8N5PcyraTPRCPT)

![](https://ve-framework.com/ipfs/QmbRPriEJamhkRZfWouUgkQXiEbQgryYyVccXWcB6iogBV)

### Installing IPFS Companion for Chrome

* Install IPFS companion from https://docs.ipfs.io/install/ipfs-companion/

* IPFS Companion allows you to interact with your IPFS node and the extended IPFS network through your browser. The add-on is available for Brave, Chrome, Edge, Firefox, and Opera. It enables support for ipfs:// addresses, automatically loads websites and file paths from an IPFS gateway, allows you to easily import and share a file with IPFS, and more. IPFS Companion works in tandem with an IPFS node running on your local machine, so make sure you have a node installed before installing this add-on.

![IPFS Companion](https://ve-framework.com/ipfs/QmTQtpNQpVQFJmjDxXBU7LyZvACSqiNAMLnqy6fdRNBEAZ)


### Uploading files to IPFS

* Open IPFS Desktop Application
* Click on the FILES option in the left tool bar.
* Click Import and select the root folder where our wwwroot folder and web.config file are housed.
* Ex: D:\TechnicInsider\Publish\VENFTApp-Blazor will be the root folder inside which wwwroot folder and web.config file are available.
* After uploading the root folder, IPFS should look similar to the following where we can see the VENFTApp-Blazor folder.
* At this time, deployment to IPFS is successful.

![](https://ve-framework.com/ipfs/QmX3FEGBgShxW9EUbJ2MGiog8TF9HDg2HHbFFjCXwgxWjp)

### Pinning files to IPFS

* After importing files, lets PIN to make sure garbage collector doesn’t remove the files.
* To do so, click on the ellipsis button to the right of the root folder as show in the screen shot below.
* Select Set Pinning
* In the popup that opens, check the local node and click Apply.
* The default Pinning type is recursive so the root and all of its content inside the root folder will be pinned locally.

![Pinning Files](https://ve-framework.com/ipfs/QmaiabuCLXgynoUT2m55CYSBdoByEfQ3v6pxeAKqWno1gY)

### Consuming VENT APP in a supported browser with IPFS companion extension installed

1. Copy CID of the www folder inside root folder. 
Ex: VENFTApp-Blazor/wwwroot	

![Copy CID](https://ve-framework.com/ipfs/QmSUwZm2pw5ivhxrjjc93sNWeW1vbP3E1beH6kgZftBspM)


2. Open a browser with IPFS companion installed.
3. In the browser url text box, Type `https://ipfs.io/ipfs/<<CID from previous step>>`

Ex: ipfs.io/ipfs/QmbKGauXZs7966YdedaLGoEFwA1pxt2T8j1D2KEZ6gy3Br

4. Output below

![Output](https://ve-framework.com/ipfs/QmZpPapzFA9o5S6RiS6viSkW1Sqc8eAUXPLCgmtCkgJZyx)


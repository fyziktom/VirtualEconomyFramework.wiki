# Creating Wallet

VEconomy is prepared to work with multiple cryptocurrencies (will be added soon, now just Neblio). 
This is why it contains wallet manager. It will help you to connect different desktop wallets (like QT Wallet).

Creating wallet is simple. You can do it on main page with click on:

![Create New Wallet](https://ik.imagekit.io/7d3qwn8it/createNewWallet_HQ3Ku8hpG.png)

Then you can fill information. Now you can keep the default parameters and change the name. Other parameters are advanced.

![create wallet](https://ik.imagekit.io/7d3qwn8it/VEF/wallet/AddNewWallet_eequIOvVR.PNG)

After creating the wallet you can open its detail:

![wallet details](https://ik.imagekit.io/7d3qwn8it/VEF/wallet/walletDetails_a8abCH4xj.PNG)

In this dialog you can add the new Neblio address (each address is called "Account" in the VEF). Again with the "+" button.

![add new account](https://ik.imagekit.io/7d3qwn8it/VEF/wallet/addNewAccount_yDxwAjObIy.PNG)

If you will keep checked "Save Just to Db" it will save address just to Db without creating new address. In this case you have to provide the address and then import the private key for signing transactions. Or you can add the address without key just for "read-only" operations. 

If you will uncheck the "Save Just to Db" and you will leave the address field empty application will create new Neblio address and its private key. This key is stored to the Db in encrypted form. That is why you have to fill password during this operation. I recommend to use strong password. Minimum 8 characters with combination small and capital letters, numbers and special characters. This password is not stored in the Db. It is stored just the hash and it is impossible to reconstruct the password from the hash. You will need to fill this password to unlock the account or provide it to just one transaction.

More information about storing keys will be in separated page.

## Account details

In account details you can find number of your tokens, its types and your actual balance of Neblio. Also you can change the name, unlock account and import key. Some UI do not have some "loading" popup now, so please if you do not see any response immediately please wait a second or try to close and open modal again. All these UI features will be added soon.

![account details](https://ik.imagekit.io/7d3qwn8it/VEF/wallet/accountDetails_B3pFmfOSsu.PNG)

If you want to send transactions you have to unlock the account. Just click to Unlock button and fill your password.

Then you can send transactions of Neblio or if you will click to info icon next to exact token you can send the token (not NFT).

Token details 

![token details](https://ik.imagekit.io/7d3qwn8it/VEF/wallet/tokenDetails_kcV8LJoZqX.PNG)


## Sending Tokens

You can send tokens without any additional metadata. Please be sure you have some lot of tokens. This form will not allow to send unique tokens.

![send token](https://ik.imagekit.io/7d3qwn8it/VEF/wallet/sendToken_qnBBOY8wf.PNG)

If you want to add metadata, just click to "+" button.

![add metadata](https://ik.imagekit.io/7d3qwn8it/VEF/wallet/sendTokenAddHashToMetadata_1jgsSoXqp.PNG)

If you want to create proof of existence of some file you can create hash with inbuild section (later will be better to use NFT features, but now it is good option too). You will just drag and drop the file to the form and it will calculate SHA256 hash which is unique just for this file.

![calculate hash of file](https://ik.imagekit.io/7d3qwn8it/VEF/wallet/sendtokenCalculateHash_SQOG2g7SwT.PNG)

## Browse history and receipts

You can also browse the account transactions here. Just by click on "Transaction History" button:

![transactions history](https://ik.imagekit.io/7d3qwn8it/VEF/wallet/transactionHistory_VMuN6JC4N4.PNG)

in details of Tx you can download the receipt as HTML file:

![tx details receipt download](https://ik.imagekit.io/7d3qwn8it/VEF/wallet/downloadReceipt_sSXIkrpJCJ.PNG)

This is how the receipt looks:

![tx receipt](https://ik.imagekit.io/7d3qwn8it/VEF/wallet/receipt_StWFuXXeU.PNG)

## Other info

Now you know how to create Neblio address. If you want to use NFT features please create two addresses. Now you will need the second one for minting new NFTs.


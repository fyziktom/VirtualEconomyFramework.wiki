In this article you can find examples of use of VEDriversLite.

All this examples you can find in the project [TestVEDriversLite](https://github.com/fyziktom/VirtualEconomyFramework/tree/main/VirtualEconomyFramework/TestVEDriversLite) exactly in [this file](https://github.com/fyziktom/VirtualEconomyFramework/blob/main/VirtualEconomyFramework/TestVEDriversLite/VEDriversLiteTests.cs). Testing utility consumes parameters separated by ',' or ' '. Please check the details of the functions to provide correct parameters to the functions.

If you will need any other examples please let me know. I recommend to check [VENFT App Blazor project](https://github.com/fyziktom/VirtualEconomyFramework/tree/main/VirtualEconomyFramework/VENFTApp-Blazor), which uses VEDriversLite.

Most of the tests are available for Doge Coin too. [Please explore it in code here](https://github.com/fyziktom/VirtualEconomyFramework/blob/b1a5dae321c60bcf501822468c552069234fee73/VirtualEconomyFramework/TestVEDriversLite/VEDriversLiteTests.cs#L554).

# Installation into Your Project

There are two ways how to add VEDriversLite to your project. 
- First is simple via installation of [Nuget Package](https://www.nuget.org/packages/VEFramework.VEDriversLite/). Please visit [this guidelines](https://docs.microsoft.com/en-us/nuget/quickstart/install-and-use-a-package-in-visual-studio) if you do not know how to install Nuget package in your project.
- Second way is add Project Reference from clone of the repository. This is helpful when you need to debug inside of VEDriversLite library. In this case clone the repository, then in your solution "Add" -> "Existing Project" -> find VEDriversLite csproj and add it. In the project in your solution where you want to use it please right-click to "Dependencies" -> "Add Project Reference" and add VEDriversLite project.

# Creating and Initialization of NeblioAccount Instance

Main object in the VEDriversLite i [NeblioAccount](https://docs.veframework.com/VEDriversLite/api/VEDriversLite.NeblioAccount.html). In the example it is created as static variable, but you can create multiple instances of this class.

```csharp
private static NeblioAccount account = new NeblioAccount();
```

## Create New Address

This class can be created without any parameters in constructor, but it allow just few actions. If you do not have Neblio address yet you can create new one with this function:

```csharp
await account.CreateNewAccount(password, true);
```

[Test Function](https://github.com/fyziktom/VirtualEconomyFramework/blob/69a742899b16f2aa099a456ed03858f012bc56e2/VirtualEconomyFramework/TestVEDriversLite/VEDriversLiteTests.cs#L32).

Password is some your password which will encrypt the new address Private Key with use of AES encryption. If you set second parameter "true" function will save the address and key to the file in the exe root directory ("key.txt" filename, you can change this filename as third optional parameter of the function [Example here](https://github.com/fyziktom/VirtualEconomyFramework/blob/58f2eae80f8d7808ea8210aaa7b19744bdb960e4/VirtualEconomyFramework/TestVEDriversLite/VEDriversLiteTests.cs#L70)). If you want to obtain the address and key you can call this:

```csharp
var address = account.Address;
var encryptedKey = await account.AccountKey.GetEncryptedKey("", true);
var decryptedKey = await account.AccountKey.GetEncryptedKey("", false);
var decryptedKey1 = await account.AccountKey.GetEncryptedKey();
```

[Test Function](https://github.com/fyziktom/VirtualEconomyFramework/blob/69a742899b16f2aa099a456ed03858f012bc56e2/VirtualEconomyFramework/TestVEDriversLite/VEDriversLiteTests.cs#L94).

## Load Existing Address

If you have unlocked account (means password is loaded) last two calls are equal. If you have existing account you can load it directly:

```csharp
await account.LoadAccount(password); //for existing key.txt in exe root directory
await account.LoadAccount(password, encryptedKey, address); //for load from external source
```

[Test Function](https://github.com/fyziktom/VirtualEconomyFramework/blob/69a742899b16f2aa099a456ed03858f012bc56e2/VirtualEconomyFramework/TestVEDriversLite/VEDriversLiteTests.cs#L77).

## Load Existing Address from VENFT Backup file

You can load existing environment from VENFT App into the VEDriversLite. This is very helpful, because you can very easily copy whole environment and use same in client and server.

```csharp
await account.LoadAccountFromVENFTBackupAsync(password, filename);
```

Filename must contain path to .json file with the backup downloaded from the VENFT App. It uses [BackupDataDto](https://github.com/fyziktom/VirtualEconomyFramework/blob/58f2eae80f8d7808ea8210aaa7b19744bdb960e4/VirtualEconomyFramework/VEDriversLite/Dto/BackupDataDto.cs) class as Dto.

[Test Function](https://github.com/fyziktom/VirtualEconomyFramework/blob/58f2eae80f8d7808ea8210aaa7b19744bdb960e4/VirtualEconomyFramework/TestVEDriversLite/VEDriversLiteTests.cs#L180).


## Auto Refresh of Address Data

When you have loaded account you can run auto-refreshing of the account data manually. In most of the load account functions the call is included.

```csharp 
await account.StartRefreshingData(); // run with default 3s interval
await account.StartRefreshingData(5000); // customize interval
```

[Test Function](https://github.com/fyziktom/VirtualEconomyFramework/blob/69a742899b16f2aa099a456ed03858f012bc56e2/VirtualEconomyFramework/TestVEDriversLite/VEDriversLiteTests.cs#L63).


This function now does not contains CancellationToken (will be added soon). It runs periodically (3000ms is default value) and reload Neblio address Utxos and Transactions info. Address Balances are calculated from list of utxos. During this refresh NFTs and other lists are updated when there is some changes in them.

Anytime you can obtain different kind of informations like this:

```csharp
Console.WriteLine("Account Details");
Console.WriteLine($"Account Total Balance: {account.TotalBalance} NEBL");
Console.WriteLine($"Account Total Spendable Balance: {account.TotalSpendableBalance} NEBL");
Console.WriteLine($"Account Total Unconfirmed Balance: {account.TotalUnconfirmedBalance} NEBL");
Console.WriteLine($"Account Total Tx Count: {account.AddressInfo.Transactions?.Count}");
Console.WriteLine($"Account Total Utxos Count: {account.Utxos.Count}");
Console.WriteLine("-----------------------------------------------------");
Console.WriteLine("Account Utxos:");
account.Utxos.ForEach(u => { Console.WriteLine($"Utxo: {u.Txid}:{u.Index}"); });
Console.WriteLine("-----------------------------------------------------");
Console.WriteLine($"Account Total NFTs Count: {account.AddressNFTCount}");
Console.WriteLine("-----------------------------------------------------");
Console.WriteLine("Account NFTs Names:");
account.NFTs.ForEach(n => { Console.WriteLine($"NFT Name is: {n.Name}"); });
Console.WriteLine("-----------------------------------------------------");
```

[Test Function](https://github.com/fyziktom/VirtualEconomyFramework/blob/69a742899b16f2aa099a456ed03858f012bc56e2/VirtualEconomyFramework/TestVEDriversLite/VEDriversLiteTests.cs#L110).

## Catch the Info and Error Messages

NeblioAccount class has Event called "NewEventInfo" which is invoked when some important action is finished. It can carry Info Error and Warning messages due to [IEventInfo interface](https://docs.veframework.com/VEDriversLite/api/VEDriversLite.Events.html). You can subscribe to this events like this:

```csharp
account.NewEventInfo += NewEventInfoHandler;
private void NewEventInfoHandler(object sender, IEventInfo e)
{
    eventInfo = e;
    Console.WriteLine("Some new Message" + e.Message);
}
```

# Sending of the Transactions 

If you have some Neblio on the address you can send the transactions:

```csharp
var res = await account.SendNeblioPayment(receiver, amount);
```

[Test Function](https://github.com/fyziktom/VirtualEconomyFramework/blob/69a742899b16f2aa099a456ed03858f012bc56e2/VirtualEconomyFramework/TestVEDriversLite/VEDriversLiteTests.cs#L130).


Receiver is some Neblio address. Amount is in Neblio (not Neblio Sathoshi!). 
After successful send you will obtain new TxId as the result.

## Add Message to the payment

You can attach custom message to each Neblio and Doge transaction. In case of the Neblio you are limited to 1kb/standard fee and + 0.0001NEBL/1kb for additional kB up to 4kB per transaction. In case of Doge you are limited up to 83 bytes per one transaction.

If you want to add the message just call this format of the function:


```csharp
var res = await account.SendNeblioPayment(receiver, amount, "Payment for the Order12345");
```

[Test Function](https://github.com/fyziktom/VirtualEconomyFramework/blob/58f2eae80f8d7808ea8210aaa7b19744bdb960e4/VirtualEconomyFramework/TestVEDriversLite/VEDriversLiteTests.cs#L276)


# Sending of the Token Transaction

If you need to send Neblio NTP1 tokens function is very similar. But you can add Metadata with some your custom data into the transaction and amount must be integer.

```csharp
var metadata = new Dictionary<string, string>();
metadata.Add("Data", "My first Neblio token metadata");
var res = await account.SendNeblioTokenPayment(NFTHelpers.TokenId, metadata, receiver, amount);
```

[Test Function](https://github.com/fyziktom/VirtualEconomyFramework/blob/69a742899b16f2aa099a456ed03858f012bc56e2/VirtualEconomyFramework/TestVEDriversLite/VEDriversLiteTests.cs#L148).

TokenId is constant with Id of [VENFT](https://explorer.nebl.io/token/La58e9EeXUMx41uyfqk6kgVWAQq9yBs44nuQW8) tokens, but you can use any other tokens. After successful send you will obtain new TxId as the result.


# Sending splitting transaction

You can send transaction which will split neblio or the tokens. The outputs are lots of same amount. These outputs can be send back to your address, all to another address or each to different address.

If you want to send them to your own address you do not need to provide any receiver and function will fill your address as receiver automatically.
This is very helpful function when you need to speed up processing of some action with the address. You will have more available Utxos for the fees or for the token transactions.

```csharp
var amount = 0.05;
var count = 3;
var res = await account.SplitNeblioCoin(new List<string>(), count, amount);
```

If you want to send them all to one address provide just this one address no matter how many count of lots you want to create.

```csharp
var amount = 0.05;
var count = 3;
var receivers = new List<string>() { receiver };
var res = await account.SplitNeblioCoin(receivers, count, amount);
```

If you want to send each to different address you must specify exact number of the addresses as requested number of the outputs.

```csharp
var amount = 0.05;
var count = 3;
var receivers = new List<string>();
receivers.Add("MyFirstReceiverNeblioAddress");
receivers.Add("MySecondReceiverNeblioAddress");
receivers.Add("MyThirdReceiverNeblioAddress");
var res = await account.SplitNeblioCoin(receivers, count, amount);
```

For the token splitting transactions works the same rules. You just need to provide TokenId and you can optionally add the metadata to this transaction.

```csharp
var amount = 0.05;
var count = 3;
var tokenid = "yourtokenId";
var receivers = new List<string>() { receiver };
var metadata = new Dictionary<string,string>();
metadata.Add("Data","This is splitting transaction.");
var res = await account.SplitTokens(tokenid, receivers, metadata, count, amount);
```

[Test Function](https://github.com/fyziktom/VirtualEconomyFramework/blob/58f2eae80f8d7808ea8210aaa7b19744bdb960e4/VirtualEconomyFramework/TestVEDriversLite/VEDriversLiteTests.cs#L296).

# Get Transaction Details

You can obtain detailed information about the any Neblio transaction.

```csharp
var txinfo = await NeblioTransactionHelpers.GetTransactionInfo(txid);
Console.WriteLine(txinfo.Confirmations);
Console.WriteLine("Vins:");
            txinfo.Vin.ToList().ForEach(v => {
                Console.WriteLine($"Vin of value: {v.ValueSat} Nebl sat. from txid: {v.Txid} and vout index {v.Vout}");
            });
Console.WriteLine("Vouts:");
            txinfo.Vout.ToList().ForEach(v => {
                Console.WriteLine($"Vout index {v.N} of value: {v.Value} Nebl sat. to receiver scrupt pub key {v.ScriptPubKey?.Addresses?.FirstOrDefault()}");
            });
```

[Test Function](https://github.com/fyziktom/VirtualEconomyFramework/blob/69a742899b16f2aa099a456ed03858f012bc56e2/VirtualEconomyFramework/TestVEDriversLite/VEDriversLiteTests.cs#L382).

It contains lots of useful information. Main is the number of the confirmations and Input and Output vectors (vin, vout). [Here you can find all properties of the response](https://docs.veframework.com/VEDriversLite/api/VEDriversLite.NeblioAPI.GetTransactionInfoResponse.html).

# Minting of the NFTs

NFT is any unique token transaction which carry some unique data. Usually the data are connected to 1 token. This case is widely called as NFT. VEDriversLite contains [set of drivers to handle NFTs](https://docs.veframework.com/VEDriversLite/api/VEDriversLite.NFT.html). 

Creating of the NFT is called Minting. Process is simple. You will send transaction to yourself, where you split 1 token from the lot of the tokens and add some metadata to the transaction. This will create origin of the NFT because anytime you can iterate backward and find the moment when this 1 token was splited. In the case of NFTs there is prepared structure of the metadata which helps to identify them and it creates some structure of data transfer objects in it.

If you want to mint NFT you have to create NFT carrier first. For example if you want to create NFT Image you will call this:

```csharp
var nft = new ImageNFT("");
nft.Name = "My First NFT";
nft.Author = "fyziktom";
nft.ImageLink = "https://gateway.ipfs.io/ipfs/QmWTkVqaWn1ABZ1UMKL91pxxspzXW6yodJ9bjUn6nPLeHX";
```

[Test Function](https://github.com/fyziktom/VirtualEconomyFramework/blob/69a742899b16f2aa099a456ed03858f012bc56e2/VirtualEconomyFramework/TestVEDriversLite/VEDriversLiteTests.cs#L187).

There is more parameters which can be filled. Please check the specific classes to know what you can save in them.

If you have some prepared NFT you can Mint it with the account:

```csharp
var res = await account.MintNFT(NFTHelpers.TokenId, nft);
```

[Test Function](https://github.com/fyziktom/VirtualEconomyFramework/blob/69a742899b16f2aa099a456ed03858f012bc56e2/VirtualEconomyFramework/TestVEDriversLite/VEDriversLiteTests.cs#L175).

You will receive new TxId as the result.

# Get NFT Details

You can load any NFT in Neblio network created with this library in one line and then just use any parameter you want.

```csharp
var nft = await NFTFactory.GetNFT(NFTHelpers.TokenId, txid, 0, true);
Console.WriteLine(nft.Name);
Console.WriteLine(nft.Author);
Console.WriteLine(nft.ImageLink);
```

[Test Function](https://github.com/fyziktom/VirtualEconomyFramework/blob/69a742899b16f2aa099a456ed03858f012bc56e2/VirtualEconomyFramework/TestVEDriversLite/VEDriversLiteTests.cs#L414).

If you set last parameter as true the function will wait after all data of the NFT is loaded. If this is Image NFT or Music NFT it can take a while if it has a long history. For the cases when you dont need to use data immediately and you just want to start some async load you can set it false and it will load data in the background (unfortunately now without the CancellationToken and feedback about finish).

# Sending NFTs

If you have loaded NFT and it is your unspended NFT you can send it with very simple command:

```csharp
var res = await account.SendNFT(receiver, nft, false, 0);
```

[Test Function](https://github.com/fyziktom/VirtualEconomyFramework/blob/69a742899b16f2aa099a456ed03858f012bc56e2/VirtualEconomyFramework/TestVEDriversLite/VEDriversLiteTests.cs#L235).

Parameters false and 0 means "Price Write". If you will set it true and add some price (bigger than 0.0002 NEBL) it will write the price into the NFT and resend it back to you. This will allow to use NFT payment features for automatic selling of the NFTs. The receiver in this case is rewritten by your address.

If you will leave false you can use this function to send NFT to another Address. Then you must provide Neblio Address of the receiver and your unspended loaded NFT. You will receive TxId as the result.

# Send NFT Payment

If some NFT has setted price you can buy it. First you need to load NFT what you want to buy. It will be some NFT which is as Utxo on some another Neblio Address. Then you will just run the automatic function which will read the price from the NFT and create combined transaction of Neblio and NTP1 token with metadata, which tells receiver what NFT you want to buy and he can match the price, NFT and send it to you.

```csharp
var nft = await NFTFactory.GetNFT(NFTHelpers.TokenId, nftutxo, 0, true);
var res = await account.SendNFTPayment(receiver, nft);
```

[Test Function](https://github.com/fyziktom/VirtualEconomyFramework/blob/69a742899b16f2aa099a456ed03858f012bc56e2/VirtualEconomyFramework/TestVEDriversLite/VEDriversLiteTests.cs#L284).

You will receive TxId as the result. This NFT Payment is kind of NFT too. It can be loaded same as NFT and automatically processed. When you start refreshing data of the account it checking also incoming NFT Payments and when some come and you have the NFT it is processed and send to the buyer automatically.

# Verification of the NFT Ownership

This feature is very usefull and I think it is one of the best feature in this library. In most of the usecases with NFTs you need to validate what is this NFT and if the owner who "showing" this NFT to you is really owner of it. For this purposes VEDriversLite contains NFT Ownership Verifier functions.

How does the verification works you can see on this picture:

![NFT Verification scheme](https://ik.imagekit.io/7d3qwn8it/VEF/VEDriversLite/NFT_Verification_zpSd8vRbu.JPG)

## Generation of the Verification Code

From the view of the code it is very simple to use this verification. Generation of the code is one line:

```csharp
var res = await account.GetNFTVerifyCode(nftutxo);
```

You will receive OwnershipVerificationCodeDto class as result. It has TxId and Signature inside. This is what Alice provide to Bob.

**!Remember that this code is valid just 1 minute, because it is created from the UTC time rounded to the minutes!**

## Verification

If Bob wants to verify ownership of this Alice NFT he will call function:

```csharp
var vres = await OwnershipVerifier.VerifyOwner(new OwnershipVerificationCodeDto() { 
                                        TxId = nftutxo, 
                                        Signature = res.Signature 
                                        });
```

Result of this function is not just the result if the verification is valid or not. It contains just other usefull information which are important for verification and you can then reuse them for some another action. The whole structure you can see in [OwnershipVerificationResult](https://docs.veframework.com/VEDriversLite/api/VEDriversLite.NFT.OwnershipVerificationResult.html). During verification whole NFT is loaded, so in the result you can simple call for example this:

```csharp
Console.WriteLine(vres.Owner);
Console.WriteLine(vres.NFT.Name);
Console.WriteLine(vres.NFT.ImageLink);
```

[Test Function](https://github.com/fyziktom/VirtualEconomyFramework/blob/69a742899b16f2aa099a456ed03858f012bc56e2/VirtualEconomyFramework/TestVEDriversLite/VEDriversLiteTests.cs#L311).

# Signatures And Encryption

Blockchain uses Asymetric encryption (with ECDSA algorithm). It means that each Address (which is derived from Public Key) has some unique Private Key. The process of creation new Neblio address starts with generation of the Private Key. Then it is derived Public Key and this is mixed with network parameters to obtain Address. This creates matematical relations in the keys which can be used for encryption or signatures. One example of use of the signatures was mentioned in previous chapter. Now some examples of direct use of signatures or encryption.

## Sign the Message

With use of the private key you can create signature for any message. Usually some text (string) message. If you need to sign some longer message it is recommended to create hash first (for example with [this function](https://docs.veframework.com/VEDriversLite/api/VEDriversLite.Security.SecurityUtils.html)) and then sign just the hash. When you have your message and you have unlocked account just call:

```csharp
var signature = await account.SignMessage(message);
```

[Test Function](https://github.com/fyziktom/VirtualEconomyFramework/blob/69a742899b16f2aa099a456ed03858f012bc56e2/VirtualEconomyFramework/TestVEDriversLite/VEDriversLiteTests.cs#L343).

Then you can send this signature to your partner and he can check the message was really send by you. This helps another applications to verify that you are really owner of the address.

## Verify the Message

You can verify the message with use of Public Key or just the Address. It is more simple to use just the address, but as you will see later it is possible to obtain also original form of the Public Key of some adress.
Verification is simple again:

```csharp
var ver = await ECDSAProvider.VerifyMessage(message, signature, address);
```

[Test Function](https://github.com/fyziktom/VirtualEconomyFramework/blob/69a742899b16f2aa099a456ed03858f012bc56e2/VirtualEconomyFramework/TestVEDriversLite/VEDriversLiteTests.cs#L360).

This method has also overload and you can input PubKey class (from NBitcoin library) directly.
Result of verification is just touple of bool and string which response "Verified" or "Not Verified".

## Encrypt Message

Same as other asymmetric encryption algorithms ECDSA allows to encrypt message with the Public Key and decrypt with Private Key. If you want to encrypt some message you will need to know original form of the Public Key. This can be obtained from last signed transaction on blockchain made by the address which key you are looking for. If Addres did not spend any coin you will not be able to obtain original Public Key. Process of encryption is following:

```csharp
var pk = await NFTHelpers.GetPubKeyFromLastFoundTx(split[1]);
if (!pk.Item1)
    throw new Exception("Cannot load public key of this address. Probably does not have any spended transaction.");
var res = await ECDSAProvider.EncryptMessage(message, pk.Item2.ToHex());
```

[Test Function](https://github.com/fyziktom/VirtualEconomyFramework/blob/69a742899b16f2aa099a456ed03858f012bc56e2/VirtualEconomyFramework/TestVEDriversLite/VEDriversLiteTests.cs#L440).

Result is encrypted message which you can send to the address owner and he can decrypt it with use of his Private Key.

## Decrypt Message

Decryption is simple, you need just loaded unlocked account or decrypted form of the Private Key.

```csharp
var res = await ECDSAProvider.DecryptMessage(message, await account.AccountKey.GetEncryptedKey());
```

[Test Function](https://github.com/fyziktom/VirtualEconomyFramework/blob/69a742899b16f2aa099a456ed03858f012bc56e2/VirtualEconomyFramework/TestVEDriversLite/VEDriversLiteTests.cs#L463).

Result is decrypted message.

## Encrypt Message With Shared Secret

ECDSA Algorithm with combination use of EDCH algorithm can provide "Shared Secret". This is absolutelly great behavior. It allow to create same unique key which can be generated on boths side idependently. Main relations is this:

```
EDCH Shared Secret == (Public Key Alice, Private Key Bob) == (Private Key Alice, Public Key Bob)
```

When you have Shared Secret you can use simple AES encryption for encrypt the message and you know that on the other side owner of the Address can read it.

All of these functions is already wrapped to simple commands. If you need to necrypt message  just call:

```csharp
var res = await ECDSAProvider.EncryptStringWithSharedSecret(message, address, account.Secret);
```

[Test Function](https://github.com/fyziktom/VirtualEconomyFramework/blob/69a742899b16f2aa099a456ed03858f012bc56e2/VirtualEconomyFramework/TestVEDriversLite/VEDriversLiteTests.cs#L480).

In this case address must have some already spended transaction. It is important for find raw form of the Public Key.

## Decrypt Message With Shared Secret

Decryption is same easy as encryption:

```csharp
var res = await ECDSAProvider.DecryptStringWithSharedSecret(encryptedMessage, address, account.Secret);
```

[Test Function](https://github.com/fyziktom/VirtualEconomyFramework/blob/69a742899b16f2aa099a456ed03858f012bc56e2/VirtualEconomyFramework/TestVEDriversLite/VEDriversLiteTests.cs#L500).

In this function you need to provide BitcoinSecret (NBitcoin class) or Private Key as string.


## Encrypt Message With AES

VEDriversLite has functions for AES encryption. Encryption of the message is called:

```csharp
var res = await SymetricProvider.EncryptString(password, message);
```

[Test Function](https://github.com/fyziktom/VirtualEconomyFramework/blob/69a742899b16f2aa099a456ed03858f012bc56e2/VirtualEconomyFramework/TestVEDriversLite/VEDriversLiteTests.cs#L520).

## Decrypt Message With AES

Decryption is same simple:

```csharp
var res = await SymetricProvider.DecryptString(password, message);
```

[Test Function](https://github.com/fyziktom/VirtualEconomyFramework/blob/69a742899b16f2aa099a456ed03858f012bc56e2/VirtualEconomyFramework/TestVEDriversLite/VEDriversLiteTests.cs#L536).


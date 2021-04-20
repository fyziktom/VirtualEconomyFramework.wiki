# Console app with VEDrivers

It is very simple to use VEDrivers and connect your application to blockchain. In this tutorial I will show you how to do it.

At first create empty .NET Core console application:

![createNewProject](https://ik.imagekit.io/7d3qwn8it/VEF/ConsoleAppExample/newproject_kueKesqrl.PNG)

![nameProject](https://ik.imagekit.io/7d3qwn8it/VEF/ConsoleAppExample/newproject-name_MQCgpvv3X.PNG)

You have to select correct .NET. This drivers are already prepared for **.NET 5.0.** . Usually it is preset to 3.1!!! 
You can change it in project properities.

![changeDotNet](https://ik.imagekit.io/7d3qwn8it/VEF/ConsoleAppExample/changeNETframework_tzPzTpxU0.png)

Then you have to add VEDrivers nuget package. The page of package is [here](https://www.nuget.org/packages/VEFramework.VEDrivers/). But much more simply is add the package inside of Visual Studio:

![addNugetPackage](https://ik.imagekit.io/7d3qwn8it/VEF/ConsoleAppExample/addNugetPackage_yxz7vgPct.PNG)

The package will install you also all dependencies. If you are not able to install it please check again the version of .NET of your app. It must be .NET 5.0.

Then you are able to work with all VEDrivers namespaces. 

![VEDriversNamespaces](https://ik.imagekit.io/7d3qwn8it/VEF/ConsoleAppExample/namespaces_mj9tN93_g.png)

Let's write some code now. Whole example is available [here](https://github.com/fyziktom/VirtualEconomyFramework/blob/main/VirtualEconomyFramework/NeblioConsoleAppExample/Program.cs)

At start you have to setup components what you want to use. For simply app you don't need any other app like QT Wallet or similar external dependencies. Everything for creating addresses and signing transaction is already built in.

```csharp
   EconomyMainContext.WorkWithDb = false;
   EconomyMainContext.WorkWithQTRPC = false;
   NeblioTransactionHelpers.qtRPCClient = new QTWalletRPCClient();
```

In package 0.1.2 you must init qtRPCClient even if you dont use it. This will be removed in next version. 

Then declare some variables:

```csharp
   // declare address and key
   var sender = "NeNE6a2YQCq4yBLoVbVpcCzx44jVEBLaUE"; // add your address
   var senderPrivateKey = "........................"; // add your private key for the sender address
   var receiver = "NPWBL3i8ZQ8tmhDtrixXwYd93nofmunvhA"; // tx will be send to this address
   var mypass = "mypass"; // fill some your address
```

In this demo you need to add sender private key. It must be key for the address you will fill as sender. If you have address in QT Wallet you can obtain private key with RPC command:

```
dumpprivatekey YOUR_ADDRESS
```

If you do not have any address you can create it with NBitcoin library:

```csharp
   var network = NBitcoin.Altcoins.Neblio.Instance.Mainnet;
   Key privateKey = new Key(); // generate a random private key
   PubKey publicKey = privateKey.PubKey;
   BitcoinSecret privateKeyFromNetwork = privateKey.GetBitcoinSecret(network);
   var address = publicKey.GetAddress(ScriptPubKeyType.Legacy, network);
```

If you will create new address you have to load some Neblio and tokens on it before you will try to send some from it!

Then you can create abstract object IAccount with use of AccountFactory:

```csharp
   var account = AccountFactory.GetAccount(Guid.Empty, AccountTypes.Neblio, Guid.Empty, Guid.Empty, "My Account", sender, 0);
```

If you dont use wallet and owners classes for managing more complex account structures, you will just fill Guid.Empty in parameters for owner and wallet.

Then you need to load private key (I recommend to add it with password too. This password will encrypt the private key with use of AES).

```csharp
   // load account key
   account.AccountKey = new VEDrivers.Security.EncryptionKey(senderPrivateKey, mypass);
   account.AccountKey.Type = VEDrivers.Security.EncryptionKeyType.AccountKey;
```

After this step you can save account to common account dictionary. This is important because class NeblioTransactionHelpers work with this dictionary when it sends transactions. Key must be address.

```csharp
   // add account to common list
   EconomyMainContext.Accounts.TryAdd(account.Address, account);
```

If you want to send token transaction you need to create instance of SendTokenTxData class and fill data into it. To any token transaction you can also add metadata fields. It is common dictionary with string,string key-value pair:

```csharp
   // create token metadata
   var metadata = new Dictionary<string, string>();
   metadata.Add("Data", "My first metadata in token with VEFramework");
   // fill input data for sending tx
   var dto = new SendTokenTxData() // please check SendTokenTxData for another properties such as specify source UTXOs
   {
       Amount = 1,
       Id = "La58e9EeXUMx41uyfqk6kgVWAQq9yBs44nuQW8", // id of token
       Symbol = "VENFT", // symbol of token
       Metadata = metadata,
       Password = mypass,
       SenderAddress = account.Address,
       ReceiverAddress = receiver
   };
```

If you use different tokens, please change tokenId and token Symbol in dto object!

You can also specify UTXOs (unspended transactions) for this transaction. If you will not specify it VEDrivers will find suitable UTXOs by itself. Specification of UTXOs is separated for Neblio and Tokens:

```csharp
    dto.NeblUtxo = "NeblUtxoTxId", // here place TxId of Neblio UTXO
    dto.SendEvenNeblUtxoNotFound = true, // if this is set and specified Neblio UTXO will be already spent. VEDrivers will try to find another UTXO
    dto.sendUtxo = new List<string>() { "TokenUtxo1TxId", "TokenUtxo2TxId" } // here you can place one or multiple Neblio NTP1 token UTXOs
```

Then you can pass dto object into NeblioTransactionHelper.SendNTP1TokenAPI function:

```csharp
   var txid = string.Empty;
   try
   {
      // send tx
      txid = await NeblioTransactionHelpers.SendNTP1TokenAPI(dto);
   }
   catch (Exception ex)
   {
      Console.WriteLine("Cannot send neblio transaction: " + ex.Message);
   }
   Console.WriteLine($"Tx sended with txId {txid}");
```

I recommend to use try catch block. The functions will throw exceptions if it can find or verify suitable UTXOs or it can sign the transactions. You can then sort these exceptions and provide correct information to the user of the application.

If you will compile it, run it you will see this output:

![consoleAppRunning](https://ik.imagekit.io/7d3qwn8it/VEF/ConsoleAppExample/consoleApp__dmjvNHakT.PNG)

You can ignore the message about setting connection address for RPC. If you dont use it, it will not try to connect. It is just info message.

- If you have any error please check if you input correct addresses and private key for sender address. 
- If yes, please check if you have enough Neblio and tokens. 
- If you use different tokens, please change tokenId and token Symbol in dto object.

[Here](https://explorer.nebl.io/tx/26fb14daf33ea196914729dd79d84f4ca9f1c35bce2145f8dc727e446ac3d714) you can check example transaction what was send with this sample code.


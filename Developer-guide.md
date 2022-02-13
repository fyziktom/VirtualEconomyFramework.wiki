## 1. Class Diagram
![class diagram](https://ipfs.infura.io/ipfs/QmNMRnzbZvjJJjvm9SNoPCsBr9LZj219A4QfPyZmFtwNG8)

## 2. Find TotalBalance (TotalUnConfirmedBalance + TotalSpendableBalance) for a given address
## 3. Find UTXOs for a given address
### File: NeblioAccountBase.cs
```
        public async Task ReloadUtxos()
        {
            var ux = await NeblioTransactionHelpers.GetAddressUtxosObjects(Address);
            var ouxox = ux.OrderBy(u => u.Blocktime).Reverse().ToList();

            if (ouxox.Count > 0)
            {
                lock (_lock)
                {
                    Utxos.Clear();
                    TotalBalance = 0.0;
                    TotalUnconfirmedBalance = 0.0;
                    TotalSpendableBalance = 0.0;
                    // add new ones
                    foreach (var u in ouxox)
                    {
                        Utxos.Add(u);
                        if (u.Blockheight <= 0)
                            TotalUnconfirmedBalance += ((double)u.Value / NeblioTransactionHelpers.FromSatToMainRatio);
                        else
                            TotalSpendableBalance += ((double)u.Value / NeblioTransactionHelpers.FromSatToMainRatio);
                    }

                    TotalBalance = TotalSpendableBalance + TotalUnconfirmedBalance;

                    AddressInfoUtxos = new GetAddressInfoResponse()
                    {
                        Utxos = Utxos
                    };
                }
            }
        }

```
### File: NeblioTransactionHelpers.cs
```
        public static async Task<ICollection<Utxos>> GetAddressUtxosObjects(string addr)
        {
            if (string.IsNullOrEmpty(addr))
                return new List<Utxos>();
            try
            {
                var addinfo = await GetClient().GetAddressInfoAsync(addr);
                return addinfo.Utxos;
            }
            catch (Exception ex)
            {
                Console.WriteLine("Cannot load address utxos. " + ex.Message);
                return new List<Utxos>();
            }
        }

```
### File: NeblioRestApi.cs
```
        public System.Threading.Tasks.Task<GetAddressInfoResponse> GetAddressInfoAsync(string address)
        {
            return GetAddressInfoAsync(address, System.Threading.CancellationToken.None);
        }

```
URL: https://ntp1node.nebl.io/ntp1/addressinfo/NhWcPXoaG4QntLWJMmtAN3q1mPBBrFHqNV
```
{
	"address": "NhWcPXoaG4QntLWJMmtAN3q1mPBBrFHqNV",
	"utxos": [
		{
			"index": 0,
			"txid": "2e8dd7f48903152d073bca039d5881d59b5deecb3b1a999b8af7049e2518b71e",
			"blockheight": 3681164,
			"blocktime": 1642431774000,
			"scriptPubKey": {
				"asm": "OP_DUP OP_HASH160 ece7d6f5d70c1f7c18f69d1580d08a3831edcc67 OP_EQUALVERIFY OP_CHECKSIG",
				"hex": "76a914ece7d6f5d70c1f7c18f69d1580d08a3831edcc6788ac",
				"reqSigs": 1,
				"type": "pubkeyhash",
				"addresses": [
					"NhWcPXoaG4QntLWJMmtAN3q1mPBBrFHqNV"
				]
			},
			"used": false,
			"value": 100000000,
			"tokens": []
		},
		{
			"index": 0,
			"txid": "7a885337305949d0ec63dae17d5e41376b5c69fdc362b1566fd163b9c2770a6a",
			"blockheight": 3681163,
			"blocktime": 1642431730000,
			"scriptPubKey": {
				"asm": "OP_DUP OP_HASH160 ece7d6f5d70c1f7c18f69d1580d08a3831edcc67 OP_EQUALVERIFY OP_CHECKSIG",
				"hex": "76a914ece7d6f5d70c1f7c18f69d1580d08a3831edcc6788ac",
				"reqSigs": 1,
				"type": "pubkeyhash",
				"addresses": [
					"NhWcPXoaG4QntLWJMmtAN3q1mPBBrFHqNV"
				]
			},
			"used": false,
			"value": 10000,
			"tokens": [
				{
					"tokenId": "La58e9EeXUMx41uyfqk6kgVWAQq9yBs44nuQW8",
					"amount": 200,
					"issueTxid": "49ad447c7fc9dc3b8203a42b76f80dd5b79ccaa3cb7e9723e9ac05fb4c70c32c",
					"divisibility": 7,
					"lockStatus": true,
					"aggregationPolicy": "aggregatable"
				}
			]
		}
	]
}
```




## 4. Find Source Tokens Balance for a given address
### File: NeblioAccountBase.cs
```
        /// <summary>
        /// Reload actual VENFT minting supply based on already loaded list of address utxos
        /// </summary>
        /// <returns></returns>
        public async Task ReloadMintingSupply()
        {
            var mintingSupply = await NeblioTransactionHelpers.GetActualMintingSupply(Address, NFTHelpers.TokenId, AddressInfoUtxos);
            SourceTokensBalance = mintingSupply.Item1;

        }
```

### File: NeblioTransactionHelpers.cs
```
        /// <summary>
        /// check actual supply for minting on some address. It is just for VENFT tokens now. 
        /// Function will also load token metadta if it has not loaded yet.
        /// </summary>
        /// <param name="address">address which has utxos</param>
        /// <param name="addressinfo">if you have already loaded address info with utxo list provide it to prevent unnecessary API requests</param>
        /// <returns></returns>
        public static async Task<(double, GetTokenMetadataResponse)> GetActualMintingSupply(string address, string tokenId, GetAddressInfoResponse addressinfo = null)
        {
            var res = await NeblioTransactionHelpers.GetAddressTokensUtxos(address, addressinfo);
            var utxos = new List<Utxos>();
            foreach (var r in res)
            {
                var toks = r.Tokens.ToArray()?[0];
                if (toks != null && toks.Amount > 1)
                    if (toks.TokenId == tokenId)
                        utxos.Add(r);
            }

            var totalAmount = 0.0;
            foreach (var u in utxos)
                **totalAmount += (double)u.Tokens.ToArray()?[0]?.Amount;**

            if (TokensInfo.TryGetValue(tokenId, out var info))
                return (totalAmount, info);
            else
                return (totalAmount, null);
        }

```

## 5. Mint new nft (profile)

### File: NeblioAccountBase.cs
```
 /// <summary>
        /// Mint new NFT. It is automatic function which will decide what NFT to mint based on provided type in the NFT input
        /// </summary>
        /// <param name="tokenId"></param>
        /// <param name="NFT">Input carrier of NFT data. It must specify the type</param>
        /// <returns></returns>
        public async Task<(bool, string)> MintNFT(INFT NFT, string receiver = "")
        {
            var nft = await NFTFactory.CloneNFT(NFT);

            if (IsLocked())
            {
                await InvokeAccountLockedEvent();
                return (false, "Account is locked.");
            }
            var res = await CheckSpendableNeblio(0.001);
            if (res.Item2 == null)
            {
                await InvokeErrorDuringSendEvent(res.Item1, "Not enough spendable Neblio inputs");
                return (false, res.Item1);
            }
            var tres = await CheckSpendableNeblioTokens(NFT.TokenId, 3);
            if (tres.Item2 == null)
            {
                await InvokeErrorDuringSendEvent(tres.Item1, "Not enough spendable Token inputs. You need 3 tokens as minimum input.");
                return (false, tres.Item1);
            }

            try
            {
                var rtxid = await NFTHelpers.MintNFT(Address, AccountKey, nft, res.Item2, tres.Item2, receiver);

                if (rtxid != null)
                {
                    await InvokeSendPaymentSuccessEvent(rtxid, "Neblio NFT Minted");
                    if (NFT.Type == NFTTypes.Profile)
                        Profile = NFT as ProfileNFT;

                    return (true, rtxid);
                }
            }
            catch (Exception ex)
            {
                await InvokeErrorDuringSendEvent(ex.Message, "Unknown Error");
                return (false, ex.Message);
            }

            await InvokeErrorDuringSendEvent("Unknown Error", "Unknown Error");
            return (false, "Unexpected error during send.");
        }
```
## Class Diagram
![class diagram](https://ipfs.infura.io/ipfs/QmNMRnzbZvjJJjvm9SNoPCsBr9LZj219A4QfPyZmFtwNG8)

## How to get Source Tokens Balance for a given address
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

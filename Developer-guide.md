### Class Diagram
***
![class diagram](https://ipfs.infura.io/ipfs/QmNMRnzbZvjJJjvm9SNoPCsBr9LZj219A4QfPyZmFtwNG8)

### Loading Address Info after unlocking account
***
```
	/// <summary>
        /// Return address info object. this object contains list of Utxos.
        /// </summary>
        /// <param name="addr"></param>
        /// <returns></returns>
        public static async Task<GetAddressInfoResponse> AddressInfoUtxosAsync(string addr)
        {
            if (string.IsNullOrEmpty(addr))
                return new GetAddressInfoResponse();
            GetAddressInfoResponse ainfo = null;
            if (AddressInfoCache.TryGetValue(addr, out var info))
            {
                if ((DateTime.UtcNow - info.Item1) < new TimeSpan(0, 0, 1))
                {
                    ainfo = info.Item2;
                    return ainfo;
                }
                else
                {
                    var address = await GetClient().GetAddressInfoAsync(addr);
                    if (address != null)
                    {
                        if (AddressInfoCache.TryRemove(addr, out info))
                            AddressInfoCache.TryAdd(addr, (DateTime.UtcNow, address));
                        return address;
                    }
                }
            }
            else
            {
                var address = await GetClient().GetAddressInfoAsync(addr);
                if (address != null)
                        AddressInfoCache.TryAdd(addr, (DateTime.UtcNow, address));
                return address;
            }
            return new GetAddressInfoResponse();
        }

```
``` 
URL: https://ntp1node.nebl.io/ins/addr/NhWcPXoaG4QntLWJMmtAN3q1mPBBrFHqNV

Response: 
{
	"addrStr": "NhWcPXoaG4QntLWJMmtAN3q1mPBBrFHqNV",
	"balance": 1.0001,
	"balanceSat": 100010000,
	"totalReceived": 1.0001,
	"totalReceivedSat": 100010000,
	"totalSent": 0,
	"totalSentSat": 0,
	"unconfirmedBalance": 0,
	"unconfirmedBalanceSat": 0,
	"unconfirmedTxApperances": 0,
	"txApperances": 2,
	"transactions": [
			"7a885337305949d0ec63dae17d5e41376b5c69fdc362b1566fd163b9c2770a6a",
			"2e8dd7f48903152d073bca039d5881d59b5deecb3b1a999b8af7049e2518b71e"
			]
}
```
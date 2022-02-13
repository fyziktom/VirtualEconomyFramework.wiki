### Class Diagram

![class diagram](https://ipfs.infura.io/ipfs/QmNMRnzbZvjJJjvm9SNoPCsBr9LZj219A4QfPyZmFtwNG8)

### Loading Address Info after unlocking account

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
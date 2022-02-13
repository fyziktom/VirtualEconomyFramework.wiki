## Class Diagram
***
![class diagram](https://ipfs.infura.io/ipfs/QmNMRnzbZvjJJjvm9SNoPCsBr9LZj219A4QfPyZmFtwNG8)

## Unlocking account
### File: VENFTApp-Blazor\Components\Account\UnlockAccount.razor
```
private async Task UnlockAccountConfirm(MouseEventArgs e)
    {
        try
        {
            AppData.Account.FirsLoadingStatus -= FirstLoadingStatusHandler;
            AppData.Account.FirsLoadingStatus += FirstLoadingStatusHandler;
            if (string.IsNullOrEmpty(UnlockPassword))
                return;
            if (UnlockPassword.Length < 5)
                return;

            state = "Unlocking Account...";
            unlockingAccount = true;
            StateHasChanged();

            var pass = UnlockPassword;

            if (string.IsNullOrEmpty(address))
                address = await localStorage.GetItemAsync<string>("address");

            key = await localStorage.GetItemAsync<string>("key");

            AppData.Account.RunningAsVENFTBlazorApp = true;

            await Task.Delay(50);
            var resload = false;
            if (VEDLDataContext.AllowCache)
            {
                try
                {
                    var cch = await localStorage.GetItemAsync<IDictionary<string, VEDriversLite.NFT.Dto.NFTCacheDto>>("nftcache");
                    resload = await AppData.Account.LoadCacheNFTsFromString(cch);
                    if (!resload) Console.WriteLine("Cannot load data from cache.");
                }
                catch (Exception ex)
                {
                    Console.WriteLine("Cannot load data from cache." + ex.Message);
                }
            }

            try
            {
                resload = await AppData.Account.LoadAccount(pass, key, address);
            }
            catch(Exception ex)
            {
                Console.WriteLine("Cannot load the Main Account. " + ex.Message);
            }

            if (resload)
            {
                state = "Loading Bookmarks...";
                await Task.Delay(50);
                StateHasChanged();
                try
                {
                    if (AppData.Account.Bookmarks.Count == 0)
                    {
                        var bookmarks = await localStorage.GetItemAsync<string>("bookmarks");
                        if (bookmarks == "{}" || bookmarks == "[]")
                            bookmarks = string.Empty;

                        if (!string.IsNullOrEmpty(bookmarks))
                            await AppData.Account.LoadBookmarks(bookmarks);
                    }
                }
                catch (Exception ex)
                {
                    Console.WriteLine("Cannot load bookmarks!" + ex.Message);
                }

                state = "Loading SubAccounts...";
                await Task.Delay(50);
                StateHasChanged();

                await LoadSubAccounts();
                await Task.Delay(50);

                if (VEDLDataContext.AllowCache)
                {
                    // save cached NFTs
                    try
                    {
                        var nftcache = await AppData.Account.CacheNFTs();
                        if (!string.IsNullOrEmpty(nftcache))
                            await localStorage.SetItemAsync("nftcache", nftcache);
                    }
                    catch (Exception ex)
                    {
                        Console.WriteLine("Cannot save data to cache." + ex.Message);
                    }
                }

                state = "Unlocking Doge Account...";
                await Task.Delay(50);
                StateHasChanged();
                await LoadDogeAccount();

                await Task.Delay(100);
                unlockAcocuntModalVisible = false;
                unlockingAccount = false;

                accountUnlockingError = false;
                unlockOrClearCashMessage = false;

                StateHasChanged();
                await AccountUnlocked.InvokeAsync("OK");
            }
        }
        catch (Exception ex)
        {
            accountUnlockingError = true;
            Console.WriteLine("Cannot unlock the account. " + ex.Message);
        }
        finally
        {
            UnlockPassword = string.Empty;
            AppData.Account.FirsLoadingStatus -= FirstLoadingStatusHandler;
            unlockingAccount = false;
            StateHasChanged();
        }
    }
```


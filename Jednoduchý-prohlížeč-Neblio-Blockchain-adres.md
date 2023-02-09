Tento článek ukazuje, jak vytvořit jednoduchý prohlížeč blockchainových transakcí, které spadají k určité adrese. Zde je použit Neblio Blockchain jako 1.vrstva. 

![VENeblioExplorer screen](https://ve-framework.com/ipfs/QmRj4yVvJTDXQGENnW3s54JEgcycJpyoz25R6yYk4bmGbX)

Tato aplikace je Blazor WebAssembly. Já ji pojmenoval VENeblioExplorerWASM. Postup jak vytvořit projekt a přidat do něj potřebné reference [je zde](https://github.com/fyziktom/VirtualEconomyFramework/tree/main/VirtualEconomyFramework/VEBlazor). 

Postup nebude potřeba celý, protože pro jednoduchý prohlížeč bude stačit nyní jen jedna stránka Index.razor. Ostatní je možné smazat. Stejně jako menu. 
Aby se nezobrazil defaultní layout aplikace peněženky (například tak jak vypadá nová VENFT app), je potřeba si vybrat v App.razor původní MainLayout.razor. Protože díky Importům balíčků VEBlazoru existují dva MainLayouty, je potřeba připsat správný namespace originálního layoutu. V případě mého jména projektu VENeblioExplorerWASM to bude: 

```csharp
VENeblioExplorerWASM.Shared.MainLayout
```
Celé App.razor této aplikace bude vypadat následovně:

```csharp
@using VEDriversLite
@using VEDriversLite.NFT
@using VEDriversLite.NFT.Dto
@using VEDriversLite.StorageDriver.StorageDrivers
@inject AppData AppData

<ThemeProvider Theme="@theme">
<Router AppAssembly="@typeof(App).Assembly">
    <Found Context="routeData">
        <RouteView RouteData="@routeData" DefaultLayout="@typeof(VENeblioExplorerWASM.Shared.MainLayout)" />
        <FocusOnNavigate RouteData="@routeData" Selector="h1" />
    </Found>
    <NotFound>
        <PageTitle>Not found</PageTitle>
            <LayoutView Layout="@typeof(VENeblioExplorerWASM.Shared.MainLayout)">
            <p role="alert">Sorry, there's nothing at this address.</p>
        </LayoutView>
    </NotFound>
</Router>

    <VEFramework.VEBlazor.Components.VEBlazorServicesComponents />
</ThemeProvider>
@code {
    Theme theme = VEFramework.VEBlazor.Models.Themes.DefaultTheme.GetDefaultTheme();

    protected override async Task OnInitializedAsync()
    {
        AppData.AppName = "VENFT";
        AppData.AppNick = "VENFT";
        AppData.AppHomeWebsiteUrl = "https://about.ve-nft.com/";
        AppData.AppShareNFTUrl = "https://apptest.ve-nft.com/";
        AppData.AllowWorkTabs = false;
        AppData.AllowSend = true;
        AppData.AllowDestroy = true;
        AppData.DisplayGettingStartedMenuItem = true;
        AppData.GettingStartedPageName = "gettingstarted";
        AppData.AppTokenId = VEDriversLite.NFT.NFTHelpers.TokenId;

        VEDriversLite.StorageDriver.Helpers.IPFSHelpers.GatewayURL = "https://ve-framework.com/ipfs/"; //veframework public gateway

        var res = await VEDLDataContext.Storage.AddDriver(new VEDriversLite.StorageDriver.StorageDrivers.Dto.StorageDriverConfigDto()
            {
                Type = "IPFS",
                Name = "VEF",
                Location = "Cloud",
                ID = "VEF",
                IsPublicGateway = true,
                IsLocal = false,
                ConnectionParams = new StorageDriverConnectionParams()
                {
                    APIUrl = "https://ve-framework.com/",
                    APIPort = 443,
                    Secured = false,
                    GatewayURL = "https://ve-framework.com/ipfs/",
                    GatewayPort = 443,
                }
            });

        AppData.AllowedNFTTypes = new List<VEDriversLite.NFT.NFTTypes>()
        {
            VEDriversLite.NFT.NFTTypes.Profile,
            VEDriversLite.NFT.NFTTypes.Image,
            VEDriversLite.NFT.NFTTypes.Post,
            VEDriversLite.NFT.NFTTypes.Ticket,
            VEDriversLite.NFT.NFTTypes.Event,
            VEDriversLite.NFT.NFTTypes.Music,
            VEDriversLite.NFT.NFTTypes.Xray,
            VEDriversLite.NFT.NFTTypes.XrayImage,
            VEDriversLite.NFT.NFTTypes.Product,
            VEDriversLite.NFT.NFTTypes.Invoice,
            VEDriversLite.NFT.NFTTypes.Order,
            VEDriversLite.NFT.NFTTypes.IoTDevice,
            VEDriversLite.NFT.NFTTypes.IoTMessage,
            VEDriversLite.NFT.NFTTypes.CoruzantProfile,
            VEDriversLite.NFT.NFTTypes.CoruzantArticle,
            VEDriversLite.NFT.NFTTypes.App
        };

        await base.OnInitializedAsync();
    }
}
```

Důležitou změnou oproti balíčkům < 0.3.3 je přidání Storage Driveru. Ten umožňuje nyní práci s více IPFS najednou. Má i základní driver pro filesystem, ale to je zatím jen alfa a není integrovaná v API. Postupně bude sjednocovat přístup k souborům, jejich klonování, apod. V tomto příkladu se odkazuje na instanci IPFS na doméně ve-framework.com.

V tomto příkladu jsem dal všechny části jen do Index.razor. Ten vypadá následovně:

```csharp
@using VEFramework.VEBlazor.Components.Account
@using VEFramework.VEBlazor.Components.Account.Transactions
@using VEDriversLite
@using VEDriversLite.NFT
@inject AppData AppData

@page "/"

<PageTitle>Neblio Address Explorer</PageTitle>

<h1>Simple Address Explorer</h1>

<Row Margin="Margin.Is2.FromTop" Width="Width.Is100" Flex="Flex.JustifyContent.Center">
    <Column>
        <NeblioAddressInput @bind-Receiver="@NewTabAddress" WithBookmarksList=false />
    </Column>
</Row>

<Row Margin="Margin.Is2.FromTop" Flex="Flex.JustifyContent.Center">
    <Column>
        <Button Color="Color.Primary" Loading="@LoadingAccount" Clicked="@OpenSearchTabAction" Block><Icon Name="IconName.Search" Block /> Search Address Details</Button>
    </Column>
</Row>

@if (LoadingAccount)
{
    <Row Margin="Margin.Is2.FromTop">
        <Column>
            <Alert Visible Color="Color.Info">
                <AlertMessage>Loading Account Status</AlertMessage>
                <AlertDescription>@state</AlertDescription>
            </Alert>
        </Column>
    </Row>
}

@if (Loaded)
{
    <Row Margin="Margin.Is3.FromBottom.Is3.FromTop" Flex="Flex.JustifyContent.Between">
        <Column>
            <ErrorBoundary>
                <VEFramework.VEBlazor.Components.NFTs.Profile.AccountProfile NFT="@(Account.Profile as INFT)" NFTChanged="@NFTChangedHandler" />
            </ErrorBoundary>
        </Column>
        <Column>
            <AccountBalances NeblioBalance="@Account.TotalSpendableBalance"
                             NeblioBalanceUnconfirmed="@Account.TotalUnconfirmedBalance"
                             TokensBalance="@TokenSupply"
                             BDPBalance="@BDPSupply"
                             WDOGEBalance="@WDOGESupply"
                             NFTsCount="@Account.NFTs.Count" />
        </Column>
    </Row>
    <Row Margin="Margin.Is3.FromBottom.Is3.FromTop" Flex="Flex.JustifyContent.Between">
        <TransactionsList @ref=TxListRef Address="@Account.Address" IsSubAccount="false" />
    </Row>
}

@code {

    [Inject] INotificationService? NotificationService { get; set; }
    [Inject] IPageProgressService? PageProgressService { get; set; }

    TransactionsList? TxListRef;

    public string NewTabAddress { get; set; } = string.Empty;
    public bool Loaded { get; set; } = false;
    public NeblioAccount Account { get; set; } = new NeblioAccount();

    bool LoadingAccount = false;
    string state = "Loading Address...";

    public int TokenSupply
    {
        get
        {
            if (Account.TokensSupplies.TryGetValue(NFTHelpers.TokenId, out var tokens))
                return Convert.ToInt32(tokens.Amount);
            else
                return 0;
        }
    }
    public int BDPSupply
    {
        get
        {
            if (Account.TokensSupplies.TryGetValue(NFTHelpers.BDPTokenId, out var tokens))
                return Convert.ToInt32(tokens.Amount);
            else
                return 0;
        }
    }
    public int WDOGESupply
    {
        get
        {
            if (Account.TokensSupplies.TryGetValue(NFTHelpers.WDOGETokenId, out var tokens))
                return Convert.ToInt32(tokens.Amount);
            else
                return 0;
        }
    }

    void NFTChangedHandler(INFT e)
    {
        if (e != null && e.Type == NFTTypes.Profile)
            Account.Profile = e as ProfileNFT;
    }

    async Task OpenSearchTabAction()
    {
        if (!string.IsNullOrEmpty(NewTabAddress))
        {
            LoadingAccount = true;
            Loaded = false;
            if (PageProgressService != null)
                await PageProgressService.Go(null, options => { options.Color = Color.Primary; });

            await InvokeAsync(StateHasChanged);
            await Task.Delay(500);

            Account = new NeblioAccount();
            AppData.Account = new NeblioAccount();

            Account.FirsLoadingStatus -= FirstLoadingStatusHandler;
            Account.FirsLoadingStatus += FirstLoadingStatusHandler;

            if (await Account.LoadAccountWithDummyKey("", NewTabAddress, false))
            {
                AppData.Account = Account;
                Loaded = true;
                await InvokeAsync(StateHasChanged);
                if (TxListRef != null)
                    await TxListRef.Load();
            }
            Account.FirsLoadingStatus -= FirstLoadingStatusHandler;

            if (PageProgressService != null)
                await PageProgressService.Go(-1);
            LoadingAccount = false;
            await InvokeAsync(StateHasChanged);
            await Task.Delay(500);

        }
    }

    async void FirstLoadingStatusHandler(object sender, string e)
    {
        if (!string.IsNullOrEmpty(e)) state = e;
        await InvokeAsync(StateHasChanged);
    }
}
```
Aplikace je celkem jednoduchá. Uživatel jen zadá Neblio adresu a stiskne tlačítko. Poté se adresa načte do Account (jen pro čtení, protože nevíme privátní klíč) a po dokončení načtení se zobrazí seznam transakcí. [Online demo je zde](https://explorer.ve-nft.com/). Pro test si můžete zkusit vyhledat tuto adresu: Nh7712QcTBT49NA7f9sB3WqX5WjbGLUmo8


Pro zadání Neblio adresy je možné použít komponentu NeblioAddressInput. Ta totiž provede validaci adresy jestli se jedná skutečně o platnou Neblio adresu.

```csharp
<Row Margin="Margin.Is2.FromTop" Width="Width.Is100" Flex="Flex.JustifyContent.Center">
    <Column>
        <NeblioAddressInput @bind-Receiver="@NewTabAddress" WithBookmarksList=false />
    </Column>
</Row>
```
Hodnota je napojená na proměnou NewTabAddress.

Po kliknutí na tlačítko se spustí načítání. Nejpodstatnější část je tato:

```csharp
   Account = new NeblioAccount();
   AppData.Account = new NeblioAccount();

   Account.FirsLoadingStatus -= FirstLoadingStatusHandler;
   Account.FirsLoadingStatus += FirstLoadingStatusHandler;

   if (await Account.LoadAccountWithDummyKey("", NewTabAddress, false))
   {
        AppData.Account = Account;
        Loaded = true;
        await InvokeAsync(StateHasChanged);
        if (TxListRef != null)
            await TxListRef.Load();
   }
   Account.FirsLoadingStatus -= FirstLoadingStatusHandler;

```
Tato část vyčistí objekt Account (i sdílený v AppData.Account) a poté načte zadanou adresu funkcí LoadAccountWithDummyKey. Ta si prvně vytvoří nějaký dummy privátní klíč (jen pro správný náběh některých funkcí, ale nejde s nim podepisovat transakce hledané adresy). Poté si načte data zadané adresy. Jedná se o všechny transakce + pokud je poslední parametr "false", tak i všechna NFT. Pokud je poslední parametr "true", tak se NFT nenačtou (nicméně jejich transakce ano, jen se nezpracují do formy instance driveru daného NFT).

Kolem načítací funkce je nastavení handlování eventu procesu prvního načítání adresy. To je užitečné, protože načítání někdy celkem trvá.

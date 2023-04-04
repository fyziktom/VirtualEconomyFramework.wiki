Tento článek vznikl, aby ukázal, jak snadné to je, když jde člověku o využití OpenAI jen pro jeden konkrétní úkol. I když je aktuální verze integrace zatím velmi zjednodušená, stojí za to se tomu věnovat už nyní. V rámci VENFT App se totiž postupně budou funkcionality rozrůstat, což může způsobit menší přehlednost, než jako je tomu ve fázi, kdy píšu tento článek.

V rámci [tohoto článku](https://github.com/fyziktom/VirtualEconomyFramework/wiki/AI---Tvorba-obsahu-NFT-pomoc%C3%AD-OpenAI) bylo popsáno, co jsou základní funkce ```VirtualAssistant.cs``` třídy a jak ji lze použít pro generování obsahu NFT. Článek, který právě čtete, na něj navazuje a ukazuje, jak tyto základní funkce integrovat do [VEBlazor](https://github.com/fyziktom/VirtualEconomyFramework/tree/172-automatic-nft-description-by-ai/VirtualEconomyFramework/VEBlazor) knihovny, tedy i do nové [VENFT App](https://apptest.ve-nft.com/).

V prvním kroku je potřeba doplnit do projektu VEBlazor referenci pro projekt [VEDriversLite.AI.OpenAI](https://github.com/fyziktom/VirtualEconomyFramework/tree/172-automatic-nft-description-by-ai/VirtualEconomyFramework/VEDriversLite.AI.OpenAI). 

![obrazek](https://user-images.githubusercontent.com/78320021/224104333-2b518a13-4f29-4843-9aa2-0cd651e9715b.png)

![obrazek](https://user-images.githubusercontent.com/78320021/224104465-bbaa8f51-6c7a-4f23-8419-81213e8f8676.png)

Následně je potřeba přidat do [AppData.cs](https://github.com/fyziktom/VirtualEconomyFramework/blob/172-automatic-nft-description-by-ai/VirtualEconomyFramework/VEBlazor/Services/AppData.cs) Assistenta a ukládání + načítání klíče.

```csharp
using VEDriversLite.AI.OpenAI;

public VirtualAssistant? Assistant { get; set; } = null;

public async Task<bool> InitAssistant(string apikey = "")
{
    if (!IsAccountLoaded)
        return false;

    if (string.IsNullOrEmpty(apikey))
        apikey = await GetAndDecryptOpenAIApiKey();

    if (!string.IsNullOrEmpty(apikey))
    {
        Assistant = new VirtualAssistant(apikey);
        if ((await Assistant.InitAssistant()).Item1)
        {
            if (await EncryptAndStoreOpenAIApiKey(apikey))
                return true;
        }
        else
            Assistant = null;
    }

    return false;
}
```

Pokud funkci pro inicializaci nezadám ```apikey```, tak zkusí tento příkaz najít v paměti. Pokud funkci tento příkaz zadám, bere ho jako novou aktualizaci klíče, který uloží do paměti.

Funkce pro inicializaci je přidaná ve volání [UnlockAccount funkce](https://github.com/fyziktom/VirtualEconomyFramework/blob/0f2fd2a93820add61bac4965a721ee3953a3c7cb/VirtualEconomyFramework/VEBlazor/Services/AppData.cs#L163). 

Následující funkce obsluhují uložení/načtení API klíče, který je potřeba před uložením zašifrovat. Klíč se v zašifrované podobě ukládá do local paměti browseru.

```csharp
public async Task<bool> EncryptAndStoreOpenAIApiKey(string apikey = "")
{
    if (!IsAccountLoaded)
        return false;

    if (!string.IsNullOrEmpty(apikey))
    {
        var res = SymetricProvider.EncryptString(Account.Secret.ToString(), apikey);
        if (!string.IsNullOrEmpty(res))
        {
            await localStorage.SetItemAsStringAsync("OpenAIapiKey", res);
            return true;
        }
    }

    return false;
}

public async Task<string?> GetAndDecryptOpenAIApiKey()
{
    if (!IsAccountLoaded)
        return null;

    var OAIapikey = await localStorage.GetItemAsync<string>("OpenAIapiKey");
    if (string.IsNullOrEmpty(OAIapikey))
        return null;
    else
    {
        var res = SymetricProvider.DecryptString(Account.Secret.ToString(), OAIapikey);
        if (!string.IsNullOrEmpty(res))
            return res;
        else
            return null;
    }
}
```

Dalším krokem bylo vytvoření komponenty pro nastavení API klíče. Ta se nachází [zde](https://github.com/fyziktom/VirtualEconomyFramework/blob/172-automatic-nft-description-by-ai/VirtualEconomyFramework/VEBlazor/Components/AI/AISettings.razor). V rámci komponenty se volají jednotlivé (výše uvedené) funkce. Po startu se zavolá ```GetAndDecryptOpenAIApiKey``` a v případě, kdy uživatel klikne na Save, se zavolá funkce pro uložení klíče.

Tuto komponentu wrapuje komponenta [AccountSettings.razor](https://github.com/fyziktom/VirtualEconomyFramework/blob/172-automatic-nft-description-by-ai/VirtualEconomyFramework/VEBlazor/Components/Account/AccountSettings.razor), která je vložená do [AccountSider.razor](https://github.com/fyziktom/VirtualEconomyFramework/blob/0f2fd2a93820add61bac4965a721ee3953a3c7cb/VirtualEconomyFramework/VEBlazor/Components/Account/AccountSider.razor#L61).

![obrazek](https://user-images.githubusercontent.com/78320021/224121005-81aadcbf-ccd0-413f-8880-d73b97295003.png)

Další komponenta slouží k vytvoření základního textu pro NFT. Jedná se o komponentu [CreateTextByAIButton.razor](https://github.com/fyziktom/VirtualEconomyFramework/blob/172-automatic-nft-description-by-ai/VirtualEconomyFramework/VEBlazor/Components/AI/CreateTextByAIButton.razor).

V rámci této komponenty uživatel vyplní základní text, podle kterého se vygeneruje texto pro ```NFT.Text``` pole. 

![obrazek](https://user-images.githubusercontent.com/78320021/224121284-1d2b77a4-6528-4b3f-abfa-56ec107aa07f.png)

Volání asistenta obsluhuje funkce ```CreateTextAction```.

```csharp
@inject AppData AppData

async Task CreateTextAction()
{
    Creating = true;
    await InvokeAsync(StateHasChanged);

    if (NotificationService != null)
        await NotificationService.Info("Createing text...", "AI working");

    var baset = "Vytvoř prosím krátký článek o " + BaseText + ". Výstup bude Markdown.";

    if (AppData.Assistant != null)
        Result = await AppData.Assistant.SendSimpleQuestion( baset , 750);

    if (NotificationService != null)
    {
        if (Result.Item1)
            await NotificationService.Success("Text creation was successfull.", "Success");
        else
            await NotificationService.Warning(Result.Item2, "Cannot create text");
    }
    await InvokeAsync(StateHasChanged);

    if (Result.Item1)
        await TextCreated.InvokeAsync(Result.Item2);

    //close automatically after 2 seconds
    await Task.Delay(2000);
    HideModal();

}
```

Funkce pro vygenerování názvu, popisu a tagů NFT je umístěna v rámci komponenty [DataInfoForm.razor](https://github.com/fyziktom/VirtualEconomyFramework/blob/0f2fd2a93820add61bac4965a721ee3953a3c7cb/VirtualEconomyFramework/VEBlazor/Components/Minting/DataInfoForm.razor#L9) a to formou jednoduchého tlačítka s obslužnou funkcí ```CreateDescriptionForNFT```:

![obrazek](https://user-images.githubusercontent.com/78320021/224121727-b7b015e7-d011-4735-b26c-ad0614c5975c.png)

AI potřebuje chvíli na zpracování, nicméně po stisku tohoto tlačítka přijde odpověď a automaticky se vyplní pole pro Name, Tags a Description:

![obrazek](https://user-images.githubusercontent.com/78320021/224122149-fcdeaec6-2b44-430c-9d75-1129bfa638bd.png)

Funkce ```CreateDescriptionForNFT``` je zde:

```csharp

public async Task CreateDescriptionForNFT()
{
    if (string.IsNullOrEmpty(NFT.Text))
    {
        if (NotificationService != null)
            await NotificationService.Error("Cannot create NFT Info without filled Text field.", "Fill the Text field");

        return;
    }

    if (AppData.Assistant != null)
    {
        creatingDescription = true;
        await InvokeAsync(StateHasChanged);

        if (NotificationService != null)
            await NotificationService.Info("Createing NFT Name, Description and Tags...", "AI working");

        var res = await AppData.Assistant.GetNewDataForNFT(NFT.Text);
        if (res.Item1)
        {
            if (NotificationService != null)
                await NotificationService.Success("NFT info created...", "Done");

            NFT.Name = res.Item2.Name;
            NFT.Description = res.Item2.Description;
            NFT.Tags = res.Item2.Tags;
            await InvokeAsync(StateHasChanged);
        }
        else
        {
            if (NotificationService != null)
                await NotificationService.Error("Cannot create NFT Info.", "Error");
        }

        creatingDescription = false;
        await InvokeAsync(StateHasChanged);

    }
    else
    {
        if (NotificationService != null)
            await NotificationService.Warning("Cannot use AI without setup of OpenAI API Key. Please fill it in the profile tab in settings.", "OpenAI API Key missing");
    }
}
```

Funkce zkontroluje, jestli je v NFT.Text nějaký obsah - pokud ano, pošle ho do AI Assistenta, aby se vytvořil pro NFT název, popis a tagy. Ty pak vloží do NFT. Doporučuji prozkoumat i to, jakým způsobem se [VirtualAssistant.cs](https://github.com/fyziktom/VirtualEconomyFramework/blob/172-automatic-nft-description-by-ai/VirtualEconomyFramework/VEDriversLite.AI.OpenAI/VirtualAssistant.cs) baví s ChatGPT. V případě generování info pro NFT je totiž poslán i požadavek na to, aby [ChatGPT vrátil zpět přímo JSON](https://github.com/fyziktom/VirtualEconomyFramework/blob/0f2fd2a93820add61bac4965a721ee3953a3c7cb/VirtualEconomyFramework/VEDriversLite.AI.OpenAI/VirtualAssistant.cs#L349), který se pak celkem jednoduše [rozparsuje](https://github.com/fyziktom/VirtualEconomyFramework/blob/0f2fd2a93820add61bac4965a721ee3953a3c7cb/VirtualEconomyFramework/VEDriversLite.AI.OpenAI/VirtualAssistant.cs#L367).

Poslední část integrace se odehrává v sekci obrázků. OpenAI má k dispozici přes API [DALL-E-2](https://openai.com/product/dall-e-2) modul. Tato AI je využita pro automatické generování obrázků pro NFT. Integrace proběhla do komponenty [UploadData.razor](https://github.com/fyziktom/VirtualEconomyFramework/blob/172-automatic-nft-description-by-ai/VirtualEconomyFramework/VEBlazor/Components/Minting/DataUpload/UploadData.razor). Zde přibylo nové [tlačítko](https://github.com/fyziktom/VirtualEconomyFramework/blob/0f2fd2a93820add61bac4965a721ee3953a3c7cb/VirtualEconomyFramework/VEBlazor/Components/Minting/DataUpload/UploadData.razor#L38) a obslužná funkce [CreateImageForNFT](https://github.com/fyziktom/VirtualEconomyFramework/blob/0f2fd2a93820add61bac4965a721ee3953a3c7cb/VirtualEconomyFramework/VEBlazor/Components/Minting/DataUpload/UploadData.razor#L408). Protože je tato funkce je celkem dlouhá a obsáhlá, v tomto článku ji zkopírovanou nenajdete. Její hlubší popis je ale již v [tomto článku](https://github.com/fyziktom/VirtualEconomyFramework/wiki/AI---Tvorba-obsahu-NFT-pomoc%C3%AD-OpenAI), který si určitě také přečtěte, pokud vás funkce, jako je tato, zajímají.

Generování obrázků potřebuje vyplněný Název, Tagy a nebo Description. Ideálně by mělo být vyplněné vše. Výsledek vypadá následovně:

![obrazek](https://user-images.githubusercontent.com/78320021/224122523-2c8506d3-394e-4162-af38-ce8697641b9a.png)

Vygenerovaný obrázek se po chvíli čekání objeví v galerii:

![obrazek](https://user-images.githubusercontent.com/78320021/224122801-34d3ef05-9a97-4be7-b513-fc055ca50f77.png)

Možná si při generování obrázků všimnete, že má AI trochu smysl pro černý humor. :D Nicméně v případech, kdy se Vám obrázek nelíbí, je možné nechat si vygenerovat více variant a ostatní poté smazat (nebo si můžete nechat všechny). Jen je potřeba zvolit, která varianta bude hlavní. Takto to vypadá, když se vygeneruje víc návrhů obrázků. (Je vidět i celkem dobrý progres.):

![obrazek](https://user-images.githubusercontent.com/78320021/224123397-e05365e3-aa62-4919-a332-dc9ec445aca8.png)

Celé vygenerované NFT pomocí AI vypadá následovně:

![obrazek](https://user-images.githubusercontent.com/78320021/224123536-1a4f5d05-5bdc-4939-aa67-887852e088cc.png)

Pomocí tlačítka "Finish" můžete NFT vymintovat:

![obrazek](https://user-images.githubusercontent.com/78320021/224123828-99a405ea-4405-4934-87ee-6c5b03a1e4be.png)

Po vymintování je již vidět v galerii:

![obrazek](https://user-images.githubusercontent.com/78320021/224123995-5e827965-8786-47fe-948a-3be16895126d.png)

Je možné si prohlédnout i detail včetně všech obrázků:

![obrazek](https://user-images.githubusercontent.com/78320021/224124136-006313b5-edb9-4f02-a2df-f8c8b7780a17.png)

[Zde je odkaz na Blockchain transakci](https://explorer.nebl.io/tx/a65f3b1e951344f335542bb7e9ee092008103025ad1db1b112ceb847312bd9fd). Nelekejte se zobrazní textu - Neblio explorer nepodporuje češtinu. Nicméně jak je vidět výše, v aplikacích kolem VEFramework je možné využívat češtinu bez (známých) problémů.

Postupně budou funkce AI rozšiřovány. :)











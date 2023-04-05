# AI Učitel španělštiny s možností prodeje lekcí formou NFT

V rámci tohoto článku najdete popis jednoduché Blazor Server aplikace, která využívá ChatGPT k vytváření lekcí Španělštiny z různých jazyků a tyto lekce ukládá v podobě NFT na blockchain. Lekce jsou k dispozici zdarama avšak kdokoliv si může koupit i kopie lekcí, které mu přijdou na jeho adresu v rámci jeho VENFT App, kde si je může kdykoliv v budoucnu jednodušeji najít. 

## Demo Aplikace

![obrazek](https://user-images.githubusercontent.com/78320021/230141981-03635119-f8a4-4f30-b4f6-078de3fab22a.png)

Celá demo aplikace je k dispozici [zde](https://github.com/fyziktom/VirtualEconomyFramework/tree/Development/VirtualEconomyFramework/VEBlazor.Demo.AI.LearnLanguageWithAI). 

Aplikace je k dispozici i [Online zde na https://learnlanguagewithai.azurewebsites.net/](https://learnlanguagewithai.azurewebsites.net/)

## Flow aplikace

Flow aplikace je jednoduché:

```mermaid
sequenceDiagram
    participant Student
    participant LearnLanguageWithAI
    participant Blockchain
    participant VENFTApp
    Student->>LearnLanguageWithAI: navštíví aplikaci a zadá téma lekce
    LearnLanguageWithAI->>LearnLanguageWithAI: vygeneruje pomocí AI novou lekci
    LearnLanguageWithAI->>Blockchain: uloží lekci zdarma na blockchain
    Note over Blockchain: lekce přidána do seznamu historie lekcí
    loop Každá lekce
        OtherStudents->>Blockchain: najít lekci v seznamu historie lekcí
        OtherStudents->>VENFTApp: kopit lekci z VENFT Aplikace
    end
    OtherStudents->>LearnLanguageWithAI: platba za verifikaci transakce
    LearnLanguageWithAI->>VENFTApp: odešle kopii lekce po verifikaci transakce s platbou
    OtherStudents->>VENFTApp: najde a přečte si lekci ve své VENFT App kdykoliv potřebuje

```

Nyní ke kódu aplikace. Obecně vychází z apliakce MintFreeForAI, ke které je [k dispozici článek zde](https://github.com/fyziktom/VirtualEconomyFramework/wiki/AI---Blazor-Server-App-pro-tvorbu-NFT-pomoc%C3%AD-AI). Doporučuji si prvně přečíst tento článek než budete pokračovat.

Jádro aplikace je v podstatě stejné. Jedná se o Blazor Server App s API kontrolérem. Aplikace načítá i Neblio blockchain účet, přes který se mintují NFT a ten také zpracovává příchozí platby za články a mintuje kopie článků zákazníkům, kteří si kopii koupí. 

Pro provoz takové aplikace potřebujete ještě OpenAI API klíč. Pro jeho získání je potřeba mít účet na OpenAI.com a vytvořit si nový klíč v nastavení účtu.

Hlavní odlišnosti oproti aplikaci MintFreeForAI je jednak ve zjednodušení všech formulářů. Vyplňuje se v podstatě jen:

- téma lekce
- komentář studenta
- přezdívka

Téma lekce může být například:

- "hotel"
- "návštěva lékaře"
- "nakupování automobilu"
- "pracovní pohovor"

apod. 

Komentář studenta se připojuje na konec textu lekce jako feedback pro budoucí zlepšování a jeho zadání je volitelné.

### Generování textu pomoci ChatGPT

Text generuje ChatGPT pomocí wrapovací třídy [VirtualAssistant.cs](https://github.com/fyziktom/VirtualEconomyFramework/blob/Development/VirtualEconomyFramework/VEDriversLite.AI.OpenAI/VirtualAssistant.cs). Konkrétně k tomu dochází v komponentě [GetText.razor](https://github.com/fyziktom/VirtualEconomyFramework/blob/b053ff2232cf970a05e96dcf1bd75fb10e346d9d/VirtualEconomyFramework/VEBlazor.Demo.AI.LearnLanguageWithAI/Components/GetText.razor#L181). Zde je postup jednoduchý. Podle typu jazyka (ty jsou definovány v rámci [tohoto enumu](https://github.com/fyziktom/VirtualEconomyFramework/blob/b053ff2232cf970a05e96dcf1bd75fb10e346d9d/VirtualEconomyFramework/VEBlazor.Demo.AI.LearnLanguageWithAI/Common/CommonComponentBase.cs#L7)) se sestaví request pro ChatGPT. 

Oproti MintFreeForAI se zde nezadává název článku ani tagy. Toto je vygenerováno automaticky během mintování. Proto bylo potřeba rozšířit funkci v rámci [HomeController.cs](https://github.com/fyziktom/VirtualEconomyFramework/blob/b053ff2232cf970a05e96dcf1bd75fb10e346d9d/VirtualEconomyFramework/VEBlazor.Demo.AI.LearnLanguageWithAI/Controllers/HomeController.cs#L179).

Pro vytvoření Name, Tags a Descriptions bylo potřeba přidat následující část:

```csharp
var tx = nft.Text;
if (tx.Length > 500)
    tx = tx.Substring(0, 500);

var txt = await MainDataContext.Assistant.GetNewDataForNFT(tx);
if (txt.Item1)
{
    nft.Name = txt.Item2.Name;
    nft.Tags = txt.Item2.Tags.Replace("#", string.Empty);
    nft.Description = txt.Item2.Description;
}

var lang = Enum.GetName(typeof(Languages), data.language);
if (!nft.Tags.Contains(lang))
     nft.Tags += $" {lang}";
```

Prvně se upraví Text na maximální délku 500 znaků (předpokládá se, že v rámci toho už bude moci ChatGPT rozpoznat hlavní téma lekce). Poté se zavolá funkce [GetNewDataForNFT](https://github.com/fyziktom/VirtualEconomyFramework/blob/b053ff2232cf970a05e96dcf1bd75fb10e346d9d/VirtualEconomyFramework/VEDriversLite.AI.OpenAI/VirtualAssistant.cs#L344) z vrámci instance VirtualAssistenta. 

Do tagů se ještě přidá typ jazyka, například "cz2es" nebo "en2es", apod.

### Mintování NFT

Aby bylo možné koupit NFT, je potřeba mu nastavit cenu a také nastavit, aby se prodávali jen kopie NFT:

```csharp
nft.Price = 0.5;
nft.SellJustCopy = true;
```

Poté už je možné vymintovat NFT:

```csharp
(bool, string) res = (false, string.Empty);
if (VEDLDataContext.Accounts.TryGetValue(MainDataContext.MainAccount, out var account))
{
    var rcv = NeblioTransactionHelpers.ValidateNeblioAddress(data.receiver);

    res = await account.MintNFT(nft, rcv);
    await Task.Delay(500);
    var tnft = await NFTFactory.GetNFT(NFTHelpers.TokenId, res.Item2, 0, 0, true);
    if (tnft != null)
        MainDataContext.MintedNFTs.TryAdd(tnft.Utxo, tnft);
}
else
    res.Item2 = "Cannot find MainAccount.";

return res.Item2;
```

![obrazek](https://user-images.githubusercontent.com/78320021/230146515-e540cc74-51f1-40d6-80b8-7b27d530cb4d.png)

### Seznam lekcí

Poté je možné lekci najít v seznamu posledních lekcí:

![obrazek](https://user-images.githubusercontent.com/78320021/230151788-567a8fc1-4d81-44f5-8a9d-978c703b4d9e.png)

Případně si otevřít celé znění lekce:

![obrazek](https://user-images.githubusercontent.com/78320021/230151995-e1e6277e-8b62-4afe-8552-054689ced4fd.png)

Senzam se získává z API. Konkrétně se jedná o funkci [GetLastLessons](https://github.com/fyziktom/VirtualEconomyFramework/blob/b053ff2232cf970a05e96dcf1bd75fb10e346d9d/VirtualEconomyFramework/VEBlazor.Demo.AI.LearnLanguageWithAI/Controllers/HomeController.cs#L87).

V rámci této funkce se prvně zjistí jazyk, který se zadává jako parametr GET requestu:

```csharp
try
{
    var l = (Languages)Enum.Parse(typeof(Languages), language);
    if (l != null)
        lang = l;
}
catch (Exception ex)
{
    throw new HttpResponseException((HttpStatusCode)501, $"Wrong language input!");
}
```

A podle jazyka se provede filtrace NFT, které obsahují tag daného jazyka. Ten se přidává před mintováním, jak bylo popsáno výše.

```csharp
if (VEDLDataContext.Accounts.TryGetValue(MainDataContext.MainAccount, out var account))
{
    if (lang == Languages.cz2es)
    {
        var nfts = account.NFTs.Where(n => n.Type == NFTTypes.Post && (n.Tags.Contains(language) || (n.Tags.Contains("lekce") && n.Tags.Contains("španělština") && n.Tags.Contains("čeština")))).ToList();
        if (nfts != null && nfts.Count > 0)
            return nfts;
    }
    else if (lang == Languages.en2es)
    {
        var nfts = account.NFTs.Where(n => n.Type == NFTTypes.Post && (n.Tags.Contains(language) || (n.Tags.Contains("lesson") && n.Tags.Contains("spanish") && n.Tags.Contains("english")))).ToList();
        if (nfts != null && nfts.Count > 0)
            return nfts;
    }
    else
    {
        var nfts = account.NFTs.Where(n => n.Type == NFTTypes.Post && n.Tags.Contains(language)).ToList();
        if (nfts != null && nfts.Count > 0)
            return nfts;
    }
}
```

Kvůli tomu, že jsem první zkušební NFT mintoval bez názvu jazyka, tak jsem musel přidat dva custom filtry pro češtinu a angličtinu. Ty zohlednují i případnou kombinaci několika tagů, které když se vyskytují v NFT, tak se jedná také o lekci. Pokud se bude vycházet jen z tagu názvu jazyka, tak stačí jen poslední filtr:

```csharp
var nfts = account.NFTs.Where(n => n.Type == NFTTypes.Post && n.Tags.Contains(language)).ToList();
if (nfts != null && nfts.Count > 0)
    return nfts;
```

V UI se volá tento API příkaz následovně:

```csharp
private async Task LoadNFT()
{
    await LoadingStatus(true);

    var result = await Http.GetAsync($"/api/GetLastLessons/{Enum.GetName(typeof(Languages),Language)}");
    if (result.StatusCode == System.Net.HttpStatusCode.OK)
    {
        var returnStr = await result.Content.ReadAsStringAsync();

        try
        {
            var nfts = JsonConvert.DeserializeObject<List<PostNFT>>(returnStr);
            if (nfts != null)
                NFTs = nfts;
        }
        catch (Exception ex)
        {
            Console.WriteLine("Cannot deserialize the NFT list: " + ex.Message);
        }
    }

    await LoadingStatus(false);
}
```

## Nákup NFT

Pokud chcete někde v UI zobrazit link na koupení NFT, tak nejjednodušší varianta je následující:

```csharp
@if (NFT.PriceActive)
{
    <Row Margin="Margin.Is2.FromTop">
        <Column Flex="Flex.JustifyContent.Center">
            <Button Color="Color.Secondary" 
                    Block 
                    Type="ButtonType.Link" 
                    To="@("https://apptest.ve-nft.com/buynft?utxo=" + NFT.Utxo + "&index=0")" 
                    Target="Target.Blank">
                        @BuyLesson
                    </Button>
        </Column>
    </Row>
}
```

Pokud je aktivní cena NFT (je větší než 0), tak se zobrazí tlačítko s odkazem na VENFT App, ve které je integrovaná logika pro platební bránu pro nákup NFT. Příklad odkazu na nákup článku je zde:

[https://apptest.ve-nft.com/buynft?utxo=97dea20c7704fa5dd1f04f45831c1eba8144d4d5208bff87e0967b8cf789dd9b&index=0](https://apptest.ve-nft.com/buynft?utxo=97dea20c7704fa5dd1f04f45831c1eba8144d4d5208bff87e0967b8cf789dd9b&index=0)

Pokud máte již vytvořený účet ve VENFT App, pak po otevření odkazu se načte tento screen:

![obrazek](https://user-images.githubusercontent.com/78320021/230152433-d276092b-68e4-4723-a7b2-d2f3d403ce17.png)

Tam je potřeba vyplnit své heslo pro odemčení VENFT App účtu, aby se mohla provést platba. Po odemčení se zobrazí i stav účtu, aby se ověřilo, jestli je k dispozici na adrese dostatečná částka pro nákup NFT. 

![obrazek](https://user-images.githubusercontent.com/78320021/230152594-2eecb25a-8264-4b43-ba54-78508b42b35f.png)

Kromě 0.5 NEBL je potřeba mít i alespoň 10 VENFT tokenů, aby bylo možné poslat tzv. NFT Payment, která obsahuje informace pro zprocesování odeslání NFT. Na blockchainu je totiž možné zkombinovat do jedné transakce platbu i datovou část. Nositelem té datové části jsou právě tokeny (v tomto případě VENFT tokeny). 

Po odeslání transakce vypadá screen následovně:

![obrazek](https://user-images.githubusercontent.com/78320021/230152695-5c9f3af7-bea0-4d46-af9e-9900bfbc1b07.png)

Pod tlačítkem je možné najít odkaz na Neblio explorer, kde se cca do 30-60 sekund objeví záznam o provedené transakci. Vzorová transakce je [zde](https://explorer.nebl.io/tx/da04bfdf98f30fbf3f4496928023e26f6daca4c9037b4ea3534e1e311f2a8f27).

_Pro zjednodušení si můžete v tomto případě představit NFT Payment jako prázdný formulář pro objednávku, který má "vodoznak" VENFT a je na něm rovnou přidělaná bankovka s hodnotou odpovídající přesné výši platby za to co kupujete._

NFT Payment obsahuje následující informace:

| Key | Value |
| --- | --- |
| NFT | true |
| Type | NFT Payment |
| Price | 0.500000 |
| Sender | Nh7712QcTBT49NA7f9sB3WqX5WjbGLUmo8 |
| NFTUtxoTxId | 97dea20c7704fa5dd1f04f45831c1eba8144d4d5208bff87e0967b8cf789dd9b |
| NFTUtxoIndex | 0 |

Kde hlavní je Price (Cena) a NFTUtxoTxId a NFTUtxoIndex, které identifikují konkrétní NFT, které se kupuje.

Na detailu částek v transakci můžete vidět, že na adresu účtu, které vlastní NFT bylo posláno opravdu 0.5 NEBL a 1 VENFT Token:

![obrazek](https://user-images.githubusercontent.com/78320021/230153853-f3cbb2ab-d806-4ff2-9e6f-a2df5215e00f.png)

Po zpracování odbavení NFT, o což se stará logika [NeblioAccountBase.cs](https://github.com/fyziktom/VirtualEconomyFramework/blob/b053ff2232cf970a05e96dcf1bd75fb10e346d9d/VirtualEconomyFramework/VEDriversLite/Neblio/NeblioAccountBase.cs#L2305).

Po zpracování transakce přijde do VENFT App článek. Viz následující pohled do Galerie NFT:

![obrazek](https://user-images.githubusercontent.com/78320021/230153394-749b2491-533b-497b-8689-4f5fb268f833.png)

Transakce odbavení NFT je zde:

[https://explorer.nebl.io/tx/48b9e8268f36bbb0193768745f338792bc5b8a8c458131938da24dc8f01f4890](https://explorer.nebl.io/tx/48b9e8268f36bbb0193768745f338792bc5b8a8c458131938da24dc8f01f4890)

V této transakci dojde opět k několika krokům současně. Pro pochopení je potřeba se podívat na detaily transakce ve formě JSON. Tu je možné najít [zde v rámci Nebio exploreru](https://explorer.nebl.io/api/getrawtransaction?txid=48b9e8268f36bbb0193768745f338792bc5b8a8c458131938da24dc8f01f4890&decrypt=1).

Na transakci je vidět, že má celkem 3 vstupy:

- První vstup č.0 je zdroj pro mintování nového NFT, v tomto případě lot s 487 VENFT tokeny. 
- Druhý vstup č.1, je Neblio pro zaplacení poplatku za provedení transakce. 
- Třetí vstup č.2, je původní token získaný v rámci transakce NFT Payment. 

![obrazek](https://user-images.githubusercontent.com/78320021/230155143-64ff7f57-c493-4338-8e74-f6b67bbc2147.png)

Výstupy jsou:

- První výstup č.0 je [NFT Post](https://github.com/fyziktom/VirtualEconomyFramework/blob/Development/VirtualEconomyFramework/VEDriversLite/NFT/PostNFT.cs), který směřuje k tomu kdo si koupil NFT
- Druhý výstup č.1 je [NFT Receipt](https://github.com/fyziktom/VirtualEconomyFramework/blob/Development/VirtualEconomyFramework/VEDriversLite/NFT/ReceiptNFT.cs), který směřuje k tomu, kdo prodával NFT
- Třetí výstup č.2 je zbytek Neblio po zaplacení poplatku za transakci
- Čtvrtý výstup č.3 je zbytek VENFT tokenů pro mintování (původně vstup č.0)

Zde jsou první dva výstupy:

![obrazek](https://user-images.githubusercontent.com/78320021/230155907-82efcd32-2409-4097-bbd4-b863b0c0ce08.png)

Druhé dva výstupy:

![obrazek](https://user-images.githubusercontent.com/78320021/230156242-deba07fe-06c7-48fd-8a80-41b2b294069e.png)

Pro platbu poplatku je použita přijatá platba 0.5 NEBL. Díky tomu se také dobře propojí v rámci jedné transakce s NFT Receipt.

Tímto způsobem je možné prodat v podstatě jakékoliv NFT. Tedy jedná se o univerzální postup, jehož logika je již vyřešena v rámci knihovny [VEDriversLite](https://www.nuget.org/packages/VEFramework.VEDriversLite/).

NFT Receipts je možné vidět ve VENFT App pod účtem prodejce:

![obrazek](https://user-images.githubusercontent.com/78320021/230158835-b93dfbc7-4d02-49a7-9a5f-32dfda031a03.png)

V tomto je i výhoda kombinace VENFT App a serverové či nějaké konzolové aplikace. Můžou totiž používat stejnou adresu. Tedy například si vytvořím VENFT App účet, provedu backup a backup file použiju jako zdrojový pro serverovou aplikaci. Díky tomu pak vidím ve VENFT App co se děje na "serverovém" účtu. 





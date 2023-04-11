V tomto článku se dočtete, jak lze využít třídu [VirtualAssistant.cs](https://github.com/fyziktom/VirtualEconomyFramework/blob/172-automatic-nft-description-by-ai/VirtualEconomyFramework/VEDriversLite.AI.OpenAI/VirtualAssistant.cs) pro vytvoření Mermaid grafu ze zdrojového textu. To může pomoci v reálném use casu např. při kontrole kvality výrobků.

Tento kód využívá API od [OpenAI](https://openai.com/), takže pokud ještě nemáte účet, je nejvyšší čas si ho vytvořit a získat API klíč. Díky tomu budete moct experimentovat a využívat funkce, které OpenAI nabízí nejen pro vývojáře. Pokud ještě neznáte Mermaid grafy, je to určitě zajímavé téma na prozkoumání. Více o možnostech jazyka [Mermaid zde](https://mermaid.js.org/intro/n00b-syntaxReference.html).

V tomto příkladu si ukážeme, jak prakticky využít spojení NFT, ChatGPT a Mermaid dohromady v případě kontroly kvality výrobku. (Data v příkladu jsou jen simulovaná, nejedná se o reálná data.)

Obecné flow procesu kolem příkladu je následující:

```mermaid
sequenceDiagram
    participant Inspekční_rentgen
    participant Manažer_kvality
    participant Broker

    Inspekční_rentgen->>Manažer_kvality: Pošle snímek produktu
    Manažer_kvality->>Manažer_kvality: Přidá popis k snímku
    Manažer_kvality->>Manažer_kvality: Vygeneruje Mermaid graf
    Manažer_kvality->>Broker: Odešle NFT na centrální adresu
    Broker->>Manažer_kvality: Potvrzení o přijetí NFT
    Note right of Broker: Manažer_kvality<br/> podepíše digitálně transakci<br/> pomocí blockchainu<br/> pro ověření
    Broker-->>Manažer_kvality: Potvrzení o ověření transakce
    Broker->>Ostatní_IS_a_lidé: Poskytne informaci o transakci
    Ostatní_IS_a_lidé->>Ostatní_IS_a_lidé: Ověří informaci a<br/> zpracují příkazy
```

V prvním kroku dorazí NFT, pro které se bude dělat popis. Zde je vzorové NFT:

![obrazek](https://user-images.githubusercontent.com/78320021/224491968-799e59c0-1eff-4259-8579-c2e703e081bd.png)

[Zde je odkaz na vzorové NFT](https://test.basedataplace.com/gallery?utxo=82efc8aaee0b0e542719ea881f2fcaf3e71b5507ae9b3bb50fa6dea0f4017ff5:0)

V aplikaci aktuálně není UI pro jednodušší update NFT (nicméně bude brzo doplněno), to znamená, že by uživatel musel vzít tx hash transakce a použít dané NFT jako šablonu pro nové, což není ideální řešení (ve starší VENFT App je možné vzít stejné NFT a jen provést aktualizaci, díky tomu zůstane možnost trasování záznamu). Naštěstí pro tento případ to není kritické, protože článek je primárně o AI a tvorbě Mermaid grafu.

Řekněme tedy, že quality manager nyní vzal dané NFT a dopíše k němu text ve stylu:

```
Komponentě pro náš produkt, který má problém s porozitou. Jedná se o kus: ProductFinished_VolvoZamek-P@02-05-2022T14_35_01_284. Tento produkt asi neprošel správně procesem lití. Jedná se o kovovou komponentu, která je litá, takže tam můžou vznikat bublinky (voidy). Je to vidět na přiložených snímcích v tomto NFT. Bylo by vhodné přidat Mermaid sekvenční graf pro toto: "je potřeba aby šéf směny odeslal 100 posledních kusů od výše uvedeného kusu k analýze na CT pracoviště. CT pracoviště provede snímek každého kusu a vyhodnotí procentuální množství kusů. Manažer kvality následně připraví report pro vedení společnosti, které po obdržení podkladů rozhodne o investici do pořízení dodatečné kontroly.
```

Tento text se vepíše do parametru ```NFT.Text```. Ten poté používá ```VirtualAssistant``` se svou novou funkcí: [GetMermaidFromText](https://github.com/fyziktom/VirtualEconomyFramework/blob/f608a4f342d63246d6654939d9510fbbfe3d7da3/VirtualEconomyFramework/VEDriversLite.AI.OpenAI/VirtualAssistant.cs#L464). Test této funkce je k dispozici [zde](https://github.com/fyziktom/VirtualEconomyFramework/blob/f608a4f342d63246d6654939d9510fbbfe3d7da3/VirtualEconomyFramework/TestVEDriversLite/AITests.cs#L93).

![obrazek](https://user-images.githubusercontent.com/78320021/224492256-f6d10b35-d81c-40fc-aed0-72f423680942.png)

Tento text se automaticky bere jako defaultní text pro MemoEdit v rámci nové komponenty [CreateMermaidByAIButton.razor](https://github.com/fyziktom/VirtualEconomyFramework/blob/172-automatic-nft-description-by-ai/VirtualEconomyFramework/VEBlazor/Components/AI/CreateMermaidByAIButton.razor) z knihovny [VEBlazor](https://github.com/fyziktom/VirtualEconomyFramework/tree/172-automatic-nft-description-by-ai/VirtualEconomyFramework/VEBlazor).

Tato komponenta je nyní přidaná na [UploadData.razor](https://github.com/fyziktom/VirtualEconomyFramework/blob/f608a4f342d63246d6654939d9510fbbfe3d7da3/VirtualEconomyFramework/VEBlazor/Components/Minting/DataUpload/UploadData.razor#L43), podobně jako při generování obrázku. Takové položky jsou přidávány jako [NFTDataItem](https://github.com/fyziktom/VirtualEconomyFramework/blob/172-automatic-nft-description-by-ai/VirtualEconomyFramework/VEDriversLite/NFT/Dto/NFTDataItem.cs). Ten obsahuje informaci i o typu položky pro její následné správné zobrazení v rámci UI.

![obrazek](https://user-images.githubusercontent.com/78320021/224492449-37b3b382-c5c4-464e-8883-448ae5101850.png)

V rámci komponenty se nejdřív umožní volba typu grafu. Ta je definována novým Enumem [MermaidGraphTypes](https://github.com/fyziktom/VirtualEconomyFramework/blob/172-automatic-nft-description-by-ai/VirtualEconomyFramework/VEDriversLite.Common/Enums/MermaidGraphTypes.cs), který je nově v balíčku [VEDriversLite.Common](https://github.com/fyziktom/VirtualEconomyFramework/tree/172-automatic-nft-description-by-ai/VirtualEconomyFramework/VEDriversLite.Common). V komponentě je volba typu [zde](https://github.com/fyziktom/VirtualEconomyFramework/blob/f608a4f342d63246d6654939d9510fbbfe3d7da3/VirtualEconomyFramework/VEBlazor/Components/AI/CreateMermaidByAIButton.razor#L17).

![obrazek](https://user-images.githubusercontent.com/78320021/224492569-f0daef51-7ee5-4798-8917-cb55dffba073.png)


Následně je potřeba získat základní text pro tvorbu grafu. Defaultně se nabídne text který je v ```NFT.Text```:

![obrazek](https://user-images.githubusercontent.com/78320021/224492619-bbfe717c-6692-4f4b-91b1-0ef5af7e90bd.png)

Default Text se vkládá do komponenty jako [parametr](https://github.com/fyziktom/VirtualEconomyFramework/blob/f608a4f342d63246d6654939d9510fbbfe3d7da3/VirtualEconomyFramework/VEBlazor/Components/Minting/DataUpload/UploadData.razor#L43).

Poté již uživatel může zavolat [žádost o vytvoření grafu](https://github.com/fyziktom/VirtualEconomyFramework/blob/f608a4f342d63246d6654939d9510fbbfe3d7da3/VirtualEconomyFramework/VEBlazor/Components/AI/CreateMermaidByAIButton.razor#L110). Po chvíli se zobrazí graf. Ne vždy se povede, ale většinou ano:

![obrazek](https://user-images.githubusercontent.com/78320021/224492993-e75c00b3-c283-4629-924e-63e9dbcfaac0.png)

Obdržený graf je potřeba následně ukázat uživateli. Na to slouží již dříve vytvořená komponenta [MermaidEditor.razor](https://github.com/fyziktom/VirtualEconomyFramework/blob/172-automatic-nft-description-by-ai/VirtualEconomyFramework/VEBlazor/Components/Display/MermaidEditor.razor). Tato komponenta integruje editor, prohlížeč a také možnost uložení grafu na IPFS, které vrátí hash na soubor. Toho se využívá i zde. Pokud je uživatel s výstupem spokojený, může graf [uložit přes editor](https://github.com/fyziktom/VirtualEconomyFramework/blob/f608a4f342d63246d6654939d9510fbbfe3d7da3/VirtualEconomyFramework/VEBlazor/Components/Display/MermaidEditor.razor#L28):

![obrazek](https://user-images.githubusercontent.com/78320021/224493076-ba496a58-b873-4686-a43c-541e9ac8b0e1.png)

a nebo stisknout tlačítko "Load To The NFT", které zkontroluje uložení a případně požádá editor o opakované uložení:

![obrazek](https://user-images.githubusercontent.com/78320021/224493032-04fbaa46-cca8-4270-b6f1-cc489fb2c952.png)

Funkce pro [uložení Mermaid grafu a nahrání do NFT je zde](https://github.com/fyziktom/VirtualEconomyFramework/blob/f608a4f342d63246d6654939d9510fbbfe3d7da3/VirtualEconomyFramework/VEBlazor/Components/AI/CreateMermaidByAIButton.razor#L174).

Pokud je graf úspěšně vložen, zobrazí se v rámci dataitems na UploadData formuláři:

![obrazek](https://user-images.githubusercontent.com/78320021/224493193-66168c54-8b14-4a0f-b93f-71ecd57d6f09.png)

![obrazek](https://user-images.githubusercontent.com/78320021/224493233-5f568058-2bbb-4fd5-ae34-6d4ca0ee54b9.png)

Poté je již možné ho zobrazit i v rámci náhledu NFT, kde je možné jej i znovu editovat:

![obrazek](https://user-images.githubusercontent.com/78320021/224493294-e7e15937-a193-45ff-ad56-084f5fee194c.png)

Editace je možná i skrze okno pro vytvoření Mermaid grafu pomocí AI, protože okno po zavření obsah nesmaže. Díky tomu je možné vrátit se k editaci i tam.

Výsledné NFT je [zde](https://test.basedataplace.com/gallery?utxo=958d3d3dc814d1f21c3c6aa4a33b1e0653a95b64cdf3c0ba0fdc745075f1a2b1:0).

Jako takové cvičení na závěr je zde jednoduchá konzolová aplikace, která načte dané NFT a vybere z něj Mermaid graf, který vypíše do konzole. Je potřeba si vytvořit konzolovou aplikaci pro .NET 6.0 a do ní přidat [Nuget balíček VEDriversLite](https://www.nuget.org/packages/VEFramework.VEDriversLite). Pozor na verzi 0.3.3 a novější. Nuget ukazuje 0.3.21 jako novější, i když už je vydaná 0.3.3. Po přidání balíčku je již možné napsat tento program. Začneme inicializací storage driveru (ten bude potřeba pro stažení Mermaid souboru z IPFS):

```csharp
using VEDriversLite.NFT;
using VEDriversLite.NFT.Dto;
using VEDriversLite.StorageDriver;
using VEDriversLite.StorageDriver.Helpers;
using VEDriversLite.StorageDriver.StorageDrivers.Dto;
using VEDriversLite.StorageDriver.StorageDrivers;
using System.Text;

Console.WriteLine("Hello, World!");

// set the IPFS gateway URL and init IPFS driver
IPFSHelpers.GatewayURL = "https://ve-framework.com/";

var storageId = "ChatGPT";
var storage = new StorageHandler();
var res = await storage.AddDriver(new StorageDriverConfigDto()
{
    Type = "IPFS",
    Name = "ChatGPTDriver",
    Location = "Cloud",
    ID = storageId,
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
```

Poté načteme NFT. ID transakce je z výše uvedeného příkladu. Při volání NFTFactory je dobré si povšimnout filtru na konkrétní typ NFT a také nastavení funkce čekání na kompletní load NFT. Většina čeká, ale u některých typů s dlouhou historií to trvá dlouho, takže lze nechat "donačtení" na pozadí.

```csharp
var nfttxId = "958d3d3dc814d1f21c3c6aa4a33b1e0653a95b64cdf3c0ba0fdc745075f1a2b1";

var nft = await NFTFactory.GetNFT(NFTHelpers.BDPTokenId, nfttxId, 0, 0, true, true, NFTTypes.XrayImage);

```

Po načtení NFT je možné již přistoupit k jeho obsahu a najít si Mermaid graf, který se stáhne pomocí ```storage``` a vypíše:

```csharp
if (nft != null)
{
    Console.WriteLine("NFT:");

    Console.WriteLine($"NFT Utxo: {nft.Utxo}");
    Console.WriteLine($"NFT Name: {nft.Name}");
    Console.WriteLine($"NFT Description: {nft.Description}");
    Console.WriteLine($"NFT Tags: {nft.Tags}");

    var item = nft.DataItems.FirstOrDefault(i => i.Type == DataItemType.Mermaid);
    if (item != null)
    {
        var content = await storage.GetFileFromIPFS(new ReadFileRequestDto()
        {
            DriverType = StorageDriverType.IPFS,
            Hash = item.Hash,
            StorageId = storageId
        });
        if (content.Item1)
        {
            var cs = Encoding.UTF8.GetString(content.Item2);
            if (!string.IsNullOrEmpty(cs))
            {
                Console.WriteLine("NFT Mermaid Graph:");
                Console.WriteLine(cs);
            }
        }
    }
}
```

Zde je výstup z programu:

![obrazek](https://user-images.githubusercontent.com/78320021/224494220-3a3a536e-3c1c-4a59-a766-62ce41306b33.png)




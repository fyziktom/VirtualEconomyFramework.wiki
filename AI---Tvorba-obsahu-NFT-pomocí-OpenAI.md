V rámci tohoto článku popíšu, jak vytvořit obsah NFT pomocí OpenAI nástrojů.

V době psaní článku jsou dané funkce ve větvi [172-automatic-nft-description-by-ai](https://github.com/fyziktom/VirtualEconomyFramework/tree/172-automatic-nft-description-by-ai).

 Prvně ke generování obecně. Pro tento účel je potřeba využít nějakou pokročilou AI jakou je například ChatGPT od OpenAI. Pro API OpenAI již existuje několik wrapperů. V tuto chvíli byl do VEF integrován balíček [Betalgo](https://github.com/betalgo/openai). Jeho jednoduchý wrap mezi byznys logikou a tímto balíčkem zajišťuje třída [VirtualAssistant.cs](https://github.com/fyziktom/VirtualEconomyFramework/blob/172-automatic-nft-description-by-ai/VirtualEconomyFramework/VEDriversLite.AI.OpenAI/VirtualAssistant.cs).

Tento asistent je velmi zjednodušený a obsahuje jen několik příkazů. Prvně je potřeba získat svůj API klíč od OpenAI. Pokud jej nemáte, tak je potřeba si vytvořit účet u OpenAI a v nastavení si vytvořit nový API klíč:

![obrazek](https://user-images.githubusercontent.com/78320021/224035904-dc754d61-2131-4fe0-854c-2309c4ae56d3.png)

Pokud již máte klíč, tak je možné vytvořit instanci VirtualAssistant třídy a provést jeho inicializaci.

```csharp
var assistant = new VirtualAssistant(apiKey);
var init = await assistant.InitAssistant();
if (init.Item1)
    await Console.Out.WriteLineAsync("AI Assistant Initialized.");
```

Po tomto kroku je již možné poslat konkrétní příkazy, jako je například možnost nechat vytvořit přivítací frázi pro uživatele:

```csharp
var welcome = await assistant.GetWelcome();
if (welcome.Item1)
{
    Console.WriteLine("--------------Assistant---------------");
    Console.WriteLine(welcome.Item2);
}
```

Celý test je možné najít [zde](https://github.com/fyziktom/VirtualEconomyFramework/blob/172-automatic-nft-description-by-ai/VirtualEconomyFramework/TestVEDriversLite/AITests.cs).

V následujícím příkladu bude ukázáno jak vytvořit NFT Post. K tomu je vhodné vyplnit:

- Text
- Název
- Popis
- Tagy
- Obrázek

V rámci dema jsou dvě možnosti jak začít. Buď máme již k dispozici základní text a nebo i ten je potřeba nechat vytvořit pomocí AI.

Pokud už máme text v nějakém souboru, tak je možné si jej načíst pomocí FileHelpers:

```csharp
var text = FileHelpers.ReadTextFromFile(fileName);
```

Pokud ne, tak se můžeme zeptat ChatGPT následujícím způsobem:

```csharp
var storybase = "efektivní spolupráci lidí.";

Console.WriteLine("Creating base text...");
// create random text by ChatGPT

var baseEn = "Create some short article about how people could treat each other better please. Output will be in Markdown.";
var baseCz = "Vytvoř prosím krátký článek o tom, jak by se k sobě lidé mohli chovat lépe. Výstup bude Markdown.";
if (!string.IsNullOrEmpty(storybase))
{
    baseCz = "Vytvoř prosím krátký článek o " + storybase + ". Výstup bude Markdown.";
}

var story = await assistant.SendSimpleQuestion(baseCz, articleLength);
if (story.Item1)
{
    Console.WriteLine("Text created: ");
    Console.WriteLine("-------------------------");
    Console.WriteLine(story.Item2);
    Console.WriteLine("-------------------------");
    text = story.Item2;
}
```

Tímto jsme získali základní text, který je uložený v proměnné ```text```. Ten můžeme dále použít k vytvoření Názvu, Popisu a tagů NFT:

```csharp
Console.WriteLine("Creating NFT content...");
// Create set of the data for the new NFT based on the input text
var nft = new PostNFT("");
var responseForNFT = await assistant.GetNewDataForNFT(text);
if (responseForNFT.Item1)
{
    var nftInput = responseForNFT.Item2;
    nft.Name = nftInput.Name;
    nft.Description = nftInput.Description;
    nft.Tags = nftInput.Tags;
    nft.Text = text;
    Console.WriteLine("");
    Console.WriteLine("-------------------------");
    Console.WriteLine("Design of NFT:");
    Console.WriteLine($"Name: {nft.Name}");
    Console.WriteLine($"Description: {nft.Description}");
    Console.WriteLine($"Tags: {nft.Tags}");
    Console.WriteLine($"Text: {nft.Text}");
    Console.WriteLine("-------------------------");
}
```

Pokud chceme i nechat vygenerovat obrázek pro NFT, tak je potřeba si prvně inicializovat [StorageDriver](https://www.nuget.org/packages/VEFramework.VEDriversLite.StorageDriver), abychom mohli obrázek uploadnout na IPFS:

```csharp
//init the storage driver
IPFSHelpers.GatewayURL = "https://ve-framework.com/";

var res = await Storage.AddDriver(new StorageDriverConfigDto()
{
    Type = "IPFS",
    Name = "ChatGPTDriver",
    Location = "Cloud",
    ID = "ChatGPT",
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
Poté je možné nechat vytvořit obrázek pomocí AI. To se provede tímto příkazem:

```csharp
var responseForImage = await assistant.GetImageForText($"Název: {nft.Name}, Popis: {nft.Description}, Tagy: {nft.Tags}");
```

Proměnná ```responseForImage``` obsahuje v ```Item1``` výsledek ```true/false``` podle úspěchu requestu. V ```Item2``` je v případě úspěchu obrázek ve formátu Base64 string. Ten je potřeba převést na ```byte[]``` a uploadnout na IPFS:

```csharp
if (responseForImage.Item1 && !string.IsNullOrEmpty(responseForImage.Item2))
{
    var item = new NFTDataItem()
    {
        Storage = DataItemStorageType.IPFS,
        IsMain = true,
        Type = DataItemType.Image
    };
    var link = string.Empty;

    try
    {
        await Console.Out.WriteLineAsync("Uploading image to IPFS...");
        var bytes = Convert.FromBase64String(responseForImage.Item2);
        using (Stream stream = new MemoryStream(bytes))
        {
            //Request IPFS upload with StorageDriver
            var result = await Storage.SaveFileToIPFS(new WriteStreamRequestDto()
            {
                Data = stream,
                Filename = $"{DateTime.UtcNow.ToString("yyyy_MM_ddThh_mm_ss")}-{nft.Name.Replace(' ', '_')}.png",
                DriverType = StorageDriverType.IPFS,
                StorageId = "ChatGPT",
                BackupInLocal = false,
            });

            if (result.Item1)
            {
                await Console.Out.WriteLineAsync("Upload finished.");
                await Console.Out.WriteLineAsync("Image Link: " + result.Item2);

                // store link to image for later use
                link = result.Item2;

                // store IPFS hash of image in DataItem
                var hash = IPFSHelpers.GetHashFromIPFSLink(result.Item2);
                if (!string.IsNullOrEmpty(hash))
                    item.Hash = hash;
            }
            else
                Console.WriteLine("Cannot upload. " + result.Item2);
        }
    }
    catch (Exception ex)
    {
        await Console.Out.WriteLineAsync("Cannot upload Image to IPFS. " + ex.Message);
    }
}
```

Následně je možné vzít proměnné ```link``` i ```item``` a použít je pro vyplnění NFT:

```csharp
Console.WriteLine($"Link to NFT Image: {link}");
nft.ImageLink = link;
nft.DataItems.Add(item);
```

Tím je NFT objekt připravený k mintování. K tomu je potřeba inicializovat účet. Pokud nemáte připravený Backup file z VENFT aplikace, tak si prosím vytvořte adresu v nové [VENFT App](https://apptest.ve-nft.com/). Pokud nemáte k dispozici Neblio a tokeny, můžete požádat o Airdrop na [VENFT About page](https://about.ve-nft.com/#airdrop). Pokud jej máte již k dispozici, tak lze načít účet v kódu následovně:

```csharp
var account = new NeblioAccount();

// load the Neblio Address for minting of NFT
Console.WriteLine("Loading VENFT Backup file.");
account.FirsLoadingStatus += Account_FirsLoadingStatus;
if (await account.LoadAccountFromVENFTBackup(password, "", backupFile))
   Console.WriteLine($"Adresa {account.Address} loaded.");

```
Výpis načítání účtu obsluhuje handler, který jen vypíše příchozí zprávu do konzole:

```csharp
private static void Account_FirsLoadingStatus(object? sender, string e)
{
    Console.WriteLine("Loading of account: " + e);
}
```
Po načtení účtu je možné vymintovat NFT:

```csharp
// Mint the NFT
if (!string.IsNullOrEmpty(link) && !string.IsNullOrEmpty(item.Hash))
{
    nft.Author = $"{account.Profile.Name} {account.Profile.Surname}";

    Console.WriteLine("Minting NFT...");
    var mintres = await account.MintNFT(nft);
    if (mintres.Item1)
    {
        Console.WriteLine("-------------------------");
        Console.WriteLine("NFT minted.");
        Console.WriteLine($"NFT minted. Transaction ID is: {mintres.Item2}");
        Console.WriteLine("-------------------------");
    }
}
else
{
    await Console.Out.WriteLineAsync("Cannot mint without the image.");
}
```

Výstup z programu vypadá následovně:

![OpenAI-test](https://user-images.githubusercontent.com/78320021/224047079-11da7c37-ceec-40d8-a93a-7ee99b79be6e.png)



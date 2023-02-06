Tato jednoduchá konzolová aplikace ukazuje jak lze využít knihovnu VEDriversLite v kombinaci s knihovny [BlazorClippy](https://github.com/fyziktom/BlazorClippy/tree/main/src/BlazorClippyWatson) pro automatickou analýzu obsahu RTG NFT. 

Program má jednoduché flow:

```mermaid
sequenceDiagram
    ConsoleApp->>VEDriversLite: Load Account
    VEDriversLite->>Neblio: Get all Xray NFTs on address
    Neblio->>VEDriversLite: Return blockchain records
    VEDriversLite->>ConsoleApp: Account
    ConsoleApp->>BlazorClippy: analyze account NFTs
    BlazorClippy->>IBMWatsonTranslator: translate NFTs descriptions
    IBMWatsonTranslator->>BlazorClippy: return translated descriptions
    BlazorClippy->>IBMWatson: Analyze description of NFTs
    IBMWatson->>BlazorClippy: Intents and Entities identified in the description of NFTs
    BlazorClippy->>ConsoleApp: results 
```

```csharp
using BlazorClippyWatson.AI;
using VEDriversLite;
using VEDriversLite.NFT;

Console.WriteLine("-------------------------------------------------");
Console.WriteLine("NFT XrayImages analysis with IBM Watson Assistant");
Console.WriteLine("-------------------------------------------------");
Console.WriteLine("");

// Neblio address with XRay NFTs
var address = "NeEHHAWBAgCQKH8hfaXgRZUTiJaF9a3pH1"; // example address

// create account and load address just as readonly
var account = new NeblioAccount();
await account.LoadAccountWithDummyKey("", address);
Console.WriteLine($"Blockchain Address: {address}");
Console.WriteLine($"Count of NFTs: {account.NFTs.Count}");
Console.WriteLine("");

// collect unique tags over the all NFTs
var allTagsList = new List<string>();
foreach (var nft in account.NFTs)
{
    foreach (var tag in nft.TagsList)
        if (!allTagsList.Contains(tag))
            allTagsList.Add(tag);
}

Console.WriteLine($"Count of Unique Tags in NFTs: {allTagsList.Count}");

Console.WriteLine("Tags:");
foreach (var tag in allTagsList)
    Console.Write(tag + ", ");
Console.WriteLine("------------------------------------------");

// load keys for IBM Watson Assistant and translator
var ApiKey = "YOUR_IBM_ASSISTANT_API_KEY";
var InstanceId = "YOUR_IBM_INSTANCE_ID";
var ApiUrlBase = "https://api.eu-gb.assistant.watson.cloud.ibm.com";
var AssistantId = "YOUR_IBM_ASSISTANT_ID";

var TranslatorApiKey = "YOUR_IBM_TRANSLATOR_API_KEY";
var TranslatorUrl = "https://api.eu-de.language-translator.watson.cloud.ibm.com/instances/YOUR_TRANSLATOR_INSTANCE_ID";

var translator = new WatsonTranslator(TranslatorApiKey,
                                      TranslatorUrl);

var wa = new WatsonAssistant();
var resinit = await wa.InitAssistantService(ApiKey,
                                            ApiUrlBase,
                                            InstanceId);

// create session with Watson Assistant
var sessionId = string.Empty;
var loaded = false;
if (resinit.Item1)
{
    var res = await wa.CreateSession(AssistantId);
    if (res.Item1)
    {
        wa.AssistantId = AssistantId;
        if (res.Item1)
        {
            loaded = true;
            sessionId = res.Item2;
        }
    }
}

if (!loaded) return;

// take some NFTs description and match the intents and entities
var translate = true;
var counter = 0;
foreach (var nft in account.NFTs.Take(10))
{
    if (nft.Type == NFTTypes.XrayImage)
    {
        try
        {
            await Task.Delay(1000);
            var question = string.Empty;
            if (!string.IsNullOrEmpty(nft.Description))
            {
                if (translate)
                {
                    var res = await translator.Translate(nft.Description, "en-cs");
                    if (res.Item1)
                        question = res.Item2;
                }
                else
                    question = nft.Description + " " + nft.Tags;
                
                if (!string.IsNullOrEmpty(question))
                {
                    try
                    {
                        await Task.Delay(1000);
                        var answer = await wa.SendMessage(question, AssistantId, sessionId);
                        Console.WriteLine("-----------------------------------------------------------------------------");
                        Console.WriteLine($"NFT {counter} with name: {nft.Name}");
                        Console.WriteLine("-----------------------------------------------------------------------------");
                        Console.WriteLine($"Answer from Watson for NFT description.");
                        Console.WriteLine($"");
                        Console.WriteLine($"Original Description: {nft.Description}");
                        Console.WriteLine($"Translated Question: {question}");
                        //Console.WriteLine($"Answer: {answer.Item2.Item1}");
                        Console.WriteLine("Matched Intents and Entities:");
                        Console.WriteLine("");

                        var matched = new List<string>();
                        if (answer.Item2.Item2 != null)
                        {
                            foreach (var intent in answer.Item2.Item2.Response.Result.Output.Intents)
                            {
                                Console.WriteLine($"#{intent.Intent}");
                                matched.Add($"#{intent.Intent}");
                            }
                            foreach (var entity in answer.Item2.Item2.Response.Result.Output.Entities)
                            {
                                Console.WriteLine($"@{entity.Entity}:{entity.Value}");
                                matched.Add($"@{entity.Entity}:{entity.Value}");
                            }
                        }

                        Console.WriteLine("");
                        Console.WriteLine("----------------------------------------------------------------------------");
                        counter++;
                    }
                    catch (Exception ex)
                    {
                        Console.WriteLine(ex.ToString());
                    }
                }
            }
        }
        catch(Exception ex)
        {
            Console.WriteLine(ex.ToString());
        }
    }
}
```
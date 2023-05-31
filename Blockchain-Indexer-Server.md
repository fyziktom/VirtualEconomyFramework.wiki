# Blockchain Indexer Server

V rámci zajištění určité nezávislosti projektu jsem se rozhodl napsat základní server, který umožní indexaci Utxo based blockchainu. Kdo neví co je Utxo, doporučuji si prvně přečíst [tento článek o Utxo protokolu](https://github.com/fyziktom/VirtualEconomyFramework/wiki/Co-je-to-Utxo-Protokol). 

## Proč potřebuji server na indexování blockchainu? 

Blockchain může obsahovat velmi dlouhou historii, kde můžou být stále platné použitelné Utxa pro nové transakce. Pokud provozuji vlastní blockchainový node na kterém mám danou adresu, se kterou chci dělat transakce, tak většinou nemám problém, protože node si v pozadí pro danou adresu Utxa zjišťuje. Také má k dipsozici naindexovanou databázi transakcí a tedy si může i hledat použitelná Utxa jiných adres, protože to potřebuje i při validacích nových transakcí, aby ověřil, že výstup stuktečně ještě nebyl utracený. Pokud však chci poslat transakci z nějaké klientské aplikace, která nemá k dispozici celý blockchain, tak již potřebuji k dispozici indexační server. Ten dopředu projde všechny bloky a transakce, zaznamená si Utxa použité i nepoužité (podle toho jak je nastvený) a jejich vlastníky (adresy) a vystaví je na API. Klientská aplikace pak může jednoduše zavolat jen API a nemusí se "tahat" s celým blockchainem. 

Základní příkazy které bývají na takovém API k dispozici jsou:

- GetBlockInfo
- GetTransactionInfo
- GetAddressTransactions
- GetAddressUtxos
- BroadcastTransaction

Dá se říct, že toto pro praktické použití již stačí. Samozřejmě lze doplnit i řadu dalších příkazů, které klientům zjednodušší operaci. Nicméně určitá krása je i v tom, že stačí jen pár příkazů na staně API serveru a zbytek si už počítá/zpracovává klient a tedy nezatěžuje server. Klient je také v tomto případě závislý jen na získání informací, které si ještě může i cashovat, pokud se jedná třeba o historické záznamy na blockchainu, které by stejně byly neměnné. 

![obrazek](https://github.com/fyziktom/VirtualEconomyFramework/assets/78320021/0ea8d4b5-35da-4e0f-8a7f-560e644414c2)


## Jak funguje základní server pro indexování blockchainu

Základní princip je velmi jednoduchý. Server se připojí na blockchain node. To se děje ve většině případů přes RPC. Následně si začne procházet všechny bloky, z nich vezme všechny transakace a ty prozkoumá. Pokud najde výstupy (Utxos), tak si je poznamená a to stejné pokud uvidí, že v nějakém inputu se utratil výstup, který má zatím jako neutracený. Následně je potřeba ještě umožnit několik filtrů, aby se daly získat Utxa konkrétní adresy, apod. A nakonec broadcast příkaz, který umožní klientovi odeslat skrze server do blockchain nodu novou transakci. Tu by měl ideálně server zkontrolovat a uložit si nové výstupy, aby je hned mohl nabídnout na API. Nová Utxa budou sice ještě jako neověřené/nepotvrzené, ale očekávané, čímž se zrychlí optická odezva pro klienta. 

## Vhodné doplňky serveru

Procházení blockchainu trvá celkem dlouho. I když budou obě aplikace na stejném PC (na lokále = localhost), tak pořád může být komunikační čas na jeden příkaz kolem 2ms (a to se týká každého dotazu na info o bloku či transakci), tak při milionech bloků se to celkem protáhne. Proto je vhodné uvažovat o způsobu jak si uložit nějaká data, které zrychlí příští procházení blockchainu, kdyby došlo k restartu serveru. Jeden z možných základních způsobů je mít nějakou databázi, kde jsou záznamy uložené. Je to clekem robustní řešení, takže ne vždy je nutné. Pokud provozuji aplikaci v cloudu, tak je možné zajistit, že poběží dlouhodobě stabilně. Je pak možnost mít většinu informací v RAM a zaznamenat si třeba jen transakce, které obsahují jen nepotřebná Utxa a nebo bloky, které mají v sobě jen takovéto transakce a nemá smysl je načítat a lze je přeskočit. Samozřejmě tím může dojít k omezení některých funkcí jako plné zobrazení historie transakcí adresy, apod. Pokud nám však jde primárně o rychlé nastartování pro používání (tedy dělání transakcí a tedy potřeby vědět použitelná utxa), tak to lze využít celkem efektivně. 

Dalším doplňkem může být cashování. To lze provést na hodně úrovních. Nejpodstatnější je u seznamu Utxos dané adresy. Pokud by se měly procházet všechna utxa pokaždé, když se uživatel ptá na stav adresy, tak by to zbytečně zatěžovalo server. Tyto seznamy je možné předpočítat.

Podobnou optimalizaci si zaslouží i příkazy, které jsou přeposílány na blockchain node. Pokud například 10 uživatelů chce vědet info stejné transakce ve velmi krátkém čase, lze tyto požadavky zagregovat, poslat jen jeden dotaz na node a pak jim distribuovat všem najednou. Toto nyní v současné verzi serveru ještě není, ale přidám to tam, protože je to celkem užitečná feature v C#. 

Dalším doplňkem, je limitace počtu requestů. Pokud je API vystaveno veřejně, tak je vhodné jej omezit. To se dá udělat jak na úrovni kódu a nebo na úrovni proxy, která zakrývá danou službu. To z praxe považuji za mnohem efektivnější variantu a ukážu postupně jak na to.

## Start serveru

Konkrétní nastavení a spuštění serveru je možné najít v [readme projektu serveru](https://github.com/fyziktom/VirtualEconomyFramework/blob/182-blockchain-indexer/VirtualEconomyFramework/VEFramework.BlockchainIndexerServer/README.md).

Ke startu toho není moc co více napsat, než najdete v readme. Jedná se o klasickou Blazor Server App pod .NET 7.0.

## Inicializace serveru 

Hlavní služba v serveru se jmenuje [VECoreService.cs](https://github.com/fyziktom/VirtualEconomyFramework/blob/182-blockchain-indexer/VirtualEconomyFramework/VEFramework.BlockchainIndexerServer/VECoreService.cs). Tato služba zajišťuje inicializaci třídy [VirtualNode.cs](https://github.com/fyziktom/VirtualEconomyFramework/blob/182-blockchain-indexer/VirtualEconomyFramework/VEDriversLite/Indexer/VirtualNode.cs), která zajišťuje spojení s nodem a indexaci. 

Inicializační rutina probíhá následovně: 
- [Zde probíhá inicializace RPC klienta ve VirtualNode](https://github.com/fyziktom/VirtualEconomyFramework/blob/47e72c1e6a4680a4725311048c83865af19fde9f/VirtualEconomyFramework/VEFramework.BlockchainIndexerServer/VECoreService.cs#L51)
- [Zde je inicializace Storage Driveru pro IPFS](https://github.com/fyziktom/VirtualEconomyFramework/blob/47e72c1e6a4680a4725311048c83865af19fde9f/VirtualEconomyFramework/VEFramework.BlockchainIndexerServer/VECoreService.cs#L62)
- [Zde se načte soubor s bloky, které již dříve byly identifikovány jako nepotřebné pro indexaci a lze je přeskočit (například bloky které v sobě mají jen PoS transakce)](https://github.com/fyziktom/VirtualEconomyFramework/blob/47e72c1e6a4680a4725311048c83865af19fde9f/VirtualEconomyFramework/VEFramework.BlockchainIndexerServer/VECoreService.cs#L82)
- [Zde je již načtení požadovaného inicializačního množství bloků](https://github.com/fyziktom/VirtualEconomyFramework/blob/47e72c1e6a4680a4725311048c83865af19fde9f/VirtualEconomyFramework/VEFramework.BlockchainIndexerServer/VECoreService.cs#L102)
- [A zde jejich transakcí](https://github.com/fyziktom/VirtualEconomyFramework/blob/47e72c1e6a4680a4725311048c83865af19fde9f/VirtualEconomyFramework/VEFramework.BlockchainIndexerServer/VECoreService.cs#L110)
- [Poté již následuje jen takový orientační výpis adress a jejich refresh](https://github.com/fyziktom/VirtualEconomyFramework/blob/47e72c1e6a4680a4725311048c83865af19fde9f/VirtualEconomyFramework/VEFramework.BlockchainIndexerServer/VECoreService.cs#L113)
- [A pak se přejde do hlavní rutiny](https://github.com/fyziktom/VirtualEconomyFramework/blob/47e72c1e6a4680a4725311048c83865af19fde9f/VirtualEconomyFramework/VEFramework.BlockchainIndexerServer/VECoreService.cs#L140)

## Hlavní rutina

V rámci hlavní rutiny probíhají dvě základní operace:

- Načítání bloků zpět do historie
- Načítání nových bloků

Nyní server počítá s tím, že bude indexovat od nejnovějšího bloku zpět až k nule, pokud v rámci nastavení není nastaven nějaký dřívější blok, kde se má zpětné donačítání bloků zastavit. 
[Tomu se věnuje tato část](https://github.com/fyziktom/VirtualEconomyFramework/blob/47e72c1e6a4680a4725311048c83865af19fde9f/VirtualEconomyFramework/VEFramework.BlockchainIndexerServer/VECoreService.cs#L146).

Následuje druhá část a to načtání nových bloků, pokud se nějaký objeví. Tato část začíná [zde](https://github.com/fyziktom/VirtualEconomyFramework/blob/47e72c1e6a4680a4725311048c83865af19fde9f/VirtualEconomyFramework/VEFramework.BlockchainIndexerServer/VECoreService.cs#L184).

Všiměte si, že pro načítání bloků a jejich transakcí je potřeba zavolat dvě funkce ve VirtualNode. To je kvůli lepší testovatelnosti a i případnému spuštění funkce pro načítání transakcí v pozadí. Ta totiž kontroluje, jestli jsou ve slovníku [Blocks](https://github.com/fyziktom/VirtualEconomyFramework/blob/47e72c1e6a4680a4725311048c83865af19fde9f/VirtualEconomyFramework/VEDriversLite/Indexer/VirtualNode.cs#L1006) nějaké bloky, které nejsou naindexované a pokud ano tak zkusí načíst jejich transakce. Tato funkce může běžet v pozadí protože Blocks je typu ConcurrentDictionary, takže do něj můžu celkem bezpečně i z jiných procesů přihodit blok, který se postupně projde v rámci funkce LoadAllBlocksTransactions až na něj přijde řada. Nicméně v rámci současného serveru je volána funkce LoadAllBlocksTransactions z hlavní rutiny.

## API kontrolér

API kontrolér je v souboru [HomeController.cs](https://github.com/fyziktom/VirtualEconomyFramework/blob/182-blockchain-indexer/VirtualEconomyFramework/VEFramework.BlockchainIndexerServer/Controllers/HomeController.cs). Nebudu rozebírat jednotlivé příkazy API, protože to je lepší si projít v kódu přímo, kde jsou u každé funkce k dispozici i komentáře co která funkce dělá. 

Jediné příkazy, které asi stojí za zmínku jsou příkazy 
- [CreateNotSignedTokenTransaction](https://github.com/fyziktom/VirtualEconomyFramework/blob/47e72c1e6a4680a4725311048c83865af19fde9f/VirtualEconomyFramework/VEFramework.BlockchainIndexerServer/Controllers/HomeController.cs#LL500C49-L500C80)
- [CreateNotSignedIssueTransaction](https://github.com/fyziktom/VirtualEconomyFramework/blob/47e72c1e6a4680a4725311048c83865af19fde9f/VirtualEconomyFramework/VEFramework.BlockchainIndexerServer/Controllers/HomeController.cs#LL589C49-L589C80)

Tyto příkazy dokážou složit nepodepsanou transakci pro Neblio síť. Dokáží dohledat vhodné Utxo které může sloužit jako vstup a také vytvoří NTP1 skript do kterého zakomponuje poskytnutá metadata. Toto může pomoci některým aplikacím jednodušeji posílat transakce. Nicméně většina těchto funkcí je dostupná ve VEDriversLite v [NeblioTransactionHelpers.cs](https://github.com/fyziktom/VirtualEconomyFramework/blob/182-blockchain-indexer/VirtualEconomyFramework/VEDriversLite/Neblio/NeblioTransactionHelpers.cs), které nyní již nepotřebují externí API, jak tomu bylo dříve, ale pracují již přímo s vlastní třídou pro NTP1 protokol, která je k dispozici [zde](https://github.com/fyziktom/VirtualEconomyFramework/blob/182-blockchain-indexer/VirtualEconomyFramework/VEDriversLite/Neblio/NTP1ScriptHelpers.cs).

## Demo server

Demo server s tímto API pro testování je spuštěný [zde](https://ve-framework.com/swagger/index.html).

*Poznámka: Pořád probíhá vývoj, takže služba nyní nemusí být stabilní*


Konkrétní funkce pro zpracování vstupů a výstupů transakcí, apod. jsou již nad rámec tohoto článku a budou doplněny asi jako samostatné články. Zatím doporučuji si projít [testy k VirtualNode.cs třídě](https://github.com/fyziktom/VirtualEconomyFramework/blob/182-blockchain-indexer/VirtualEconomyFramework/VEFrameworkUnitTest/Neblio/VirtualNodeTests.cs), které i vysvětlují možnosti této třídy.



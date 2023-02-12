Tento článek ukáže několik způsobů jak vytvořit bloky, které se dají následně vložit do entit. Pokud nevíte co jsou to entity, tak doporučuji přečíst si [tento článek](https://github.com/fyziktom/VirtualEconomyFramework/wiki/EntitiesBlocks---Z%C3%A1kladn%C3%AD-%C3%BAvod-do-knihovny-VEDriversLite.EntitiesBlocks).

Prvně něco o blocích. Jedná se o reprezentaci hodnoty, která byla naplněna v daném časovém intervalu. Hodnotu lze vnímat abstraktně, nicméně v příkladech je uváděna jako energie v kWh, apod. 

Každý blok musí obsahovat datum začátku a dobu trvání. Z té je vypočítán konečný datum. Pro vygenerování bloku lze použít připravené funkce pro přepočet z výkonu, pokud máme například nějaké zařízení se známou spotřebou (elektrikářsky by výpočty měly ještě projít revizí, protože není řešeno zadávání zdánlivého vs. jalového výkonu, apod). Příkladem je toto vytvoření bloku:

```csharp

var Block = new BaseBlock();

IBlock block = Block.GetBlockByPower(BlockType.Simulated,
                                     BlockDirection.Consumed,
                                     starttime,
                                     timeframe,
                                     1,
                                     egth.sourceName,
                                     egth.device2Id));
```

Výsledkem funkce je blok, který lze vložit do nějaké entity. Každý blok má definovaný typ a tzv. směr. Tedy jestli se jedná o spotřebu, uložení nebo výrobu energie.
Typů bloku je mnoho. Jejich specifikace je v [tomto enumu](https://github.com/fyziktom/VirtualEconomyFramework/blob/a334ab84e05c80430347447f8f36c678316d1544/VirtualEconomyFramework/VEDriversLite.EntitiesBlocks/Blocks/IBlock.cs#L21). Typy lze použít při výpočtu spotřeby entity. Lze filtrovat pro výpočet jen některé typy. Díky tomu si lze ponechat v rámci entity "kopii" o výskytu nějakého bloku (například při jeho převodu pod jinou entity), jako záznam, ale přitom nebude uvážený ve výpočtu, pokud se například zjišťuje nějaký aktuální stav entity. Během výpočtu si lze takto například zjistit, kolik která entita měla "energie nad rámec" a předala je některým jiným entitám ve společné síti. 

Použití filtrace typu entit ve výpočtu spotřeby je vidět v následujícím příkladu:

```csharp
var res = entity.GetSummedValues(BlockTimeframe.Hour,
                                 starttime,
                                 starttime.AddHours(hours),
                                 false,
                                 new List<BlockDirection>(),
                                 new List<BlockType>() { BlockType.Simulated, BlockType.Forwarded });
```

Celý kód testu, který testuje filtraci podle typů je [zde](https://github.com/fyziktom/VirtualEconomyFramework/blob/a334ab84e05c80430347447f8f36c678316d1544/VirtualEconomyFramework/VEFrameworkUnitTest/BlockEntities/EntitiesTests.cs#L829).

Konkrétní použití je možné si prohlédnout v tomto komplexním příkladu výpočtu složitější struktury energetické sítě. [V této části kódu](https://github.com/fyziktom/VirtualEconomyFramework/blob/a334ab84e05c80430347447f8f36c678316d1544/VirtualEconomyFramework/TestVEDriversLite/EntitiesBlocksTests.cs#L236) se vytváří kopie bloků, které se posílají jiné entitě a všechny kopie jsou nastavené na typ "Forwarded". [V nasledujících částech výpočtu](https://github.com/fyziktom/VirtualEconomyFramework/blob/a334ab84e05c80430347447f8f36c678316d1544/VirtualEconomyFramework/TestVEDriversLite/EntitiesBlocksTests.cs#L341) se používá filtrace jen na typ "Simulated", takže kopie bloků ponechané v entitě nejsou ve výpočtu uváženy.



Kromě manuální tvorby bloků, je možné využít i třídu BlocksHelpers, kde jsou různé funkce pro tvorbu například repetitivních bloků. 

Příkladem je třeba volání funkce CreateRepetitiveDayBlock:


```csharp

// device which runs each day from 3rd of January for 10 days since 9am for 5 hours with consumption 1kW.
// it will create consumption 50kWh in total
var st = new DateTime(2022, 1, 3, 9, 0, 0);

var blck = BlockHelpers.CreateRepetitiveDayBlock(st,
						 st.AddDays(10),
						 st,
						 st.AddHours(5),
						 1,
					         ebth.sourceId,
					         ebth.device2Id,
					         BlockDirection.Consumed,
					         BlockType.Simulated);
```

V tomto volání se vytváří blok pro každý den od zadaného start data, a to v rámci specifické denní doby, která je definovana od start času (zde od 9:00am) po dobu 5 hodin (tedy do 2:00pm). 

Výhodou tzv. repetitivních bloků, je to, že obsahují propojení, které umožňuje identifikovat celou řadu později ať již behem výpočtu nebo v UI. Například pokud chci vymazat všechny bloky, z repetitivní řady, tak lze v každém bloku, který je součástí řady najít referenci na ID prvního výskytu v řadě a dle toho vyfiltrovat všechny souvisejcící bloky v celé řadě. Tu pak hromadně editovat, smazat, apod. Repetitivní bloky umožňují také efektivnější výpočet spotřeby, protože umožňují určité optimalizace behěm výpočtu.

Další z možností jak získat bloky je jejich načtení pomocí DataProfilu. DataProfil je třída, která obaluje list dvojice hodnota a čas. Lze si pod tím představit například záznam měření elektroměru, který každých 15 minut zapíše hodnotu rozdílu spotřeby, apod. 

Pro načítání DataProfilů a jejich konverzi slouží Helper třída [DataProfileHelpers](https://github.com/fyziktom/VirtualEconomyFramework/blob/main/VirtualEconomyFramework/VEDriversLite.EntitiesBlocks/Blocks/DataProfileHelpers.cs). 

- Příklad načtení DataProfilu z raw záznamů [je zde](https://github.com/fyziktom/VirtualEconomyFramework/blob/a334ab84e05c80430347447f8f36c678316d1544/VirtualEconomyFramework/VEFrameworkUnitTest/BlockEntities/DataProfileBlocksTests.cs#L209).
- Příklad konverze DataProfilu do bloků je v [tomto testu](https://github.com/fyziktom/VirtualEconomyFramework/blob/a334ab84e05c80430347447f8f36c678316d1544/VirtualEconomyFramework/VEFrameworkUnitTest/BlockEntities/DataProfileBlocksTests.cs#L293).

Za poznámku ještě zde stojí serializace. Pokud je potřeba serializovat nějakou entitu do json a zpět, tak je potřeba si pohlídat vytvoření repetitivních bloků. Příklad serializace je v rámci [EntitiesHandleru](https://github.com/fyziktom/VirtualEconomyFramework/blob/a334ab84e05c80430347447f8f36c678316d1544/VirtualEconomyFramework/VEDriversLite.EntitiesBlocks/Handlers/CommonEntitiesHandler.cs#L69), který pro [vytvoření](https://github.com/fyziktom/VirtualEconomyFramework/blob/a334ab84e05c80430347447f8f36c678316d1544/VirtualEconomyFramework/VEDriversLite.EntitiesBlocks/Handlers/CommonEntitiesHandler.cs#L177)/[načtení](https://github.com/fyziktom/VirtualEconomyFramework/blob/a334ab84e05c80430347447f8f36c678316d1544/VirtualEconomyFramework/VEDriversLite.EntitiesBlocks/Handlers/CommonEntitiesHandler.cs#L51) json konfigu má již připravené funkce..

Pro přidávání bloků z úrovně UI je již připravená základní komponenta [AddBlock.razor](https://github.com/fyziktom/VirtualEconomyFramework/blob/main/VirtualEconomyFramework/VEFramework.VEBlazor.EntitiesBlocks/Blocks/AddBlock.razor), která je součástí [VEFramework.VEBlazor.EntitiesBlocks](https://github.com/fyziktom/VirtualEconomyFramework/tree/main/VirtualEconomyFramework/VEFramework.VEBlazor.EntitiesBlocks).

V UI příkladu [VEBlazor.EntitiesBlocks.Demo.Energy](https://github.com/fyziktom/VirtualEconomyFramework/tree/main/VirtualEconomyFramework/VEBlazor.EntitiesBlocks.Demo.Energy), vypadá přidání bloku následovně:

![přidání standardního bloku](https://ve-framework.com/ipfs/QmNN1mkS4BBXduxvoY6HZjAVKnCNSHH9qouaHzQDRD4jjQ)

![ Přidání repetitivního bloku](https://ve-framework.com/ipfs/QmSGA794ipt77CgVEBV963CVzfaMRJRQVuVYDjxm71nuef)


Příklad je možné si otestovat na [této stránce](https://energy.ve-nft.com/).


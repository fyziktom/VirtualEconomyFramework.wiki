Knihovna EntitiesBlocks umožňuje přidat do jakékoliv Entity simulátory. Jedním z důležitých typů je DeviceSimulator. V rámci jeho vytvoření je definován hodinový profil spotřeby pro jeden den spolu s píkovou spotřebou zařízení. Tím lze nadefinovat jak se zařízení chová v průběhu dne. V případě poptání spotřeby entity se použije tento simulátor pro výpočet bloků. 

Definování simulátoru probíhá následovně:

Prvně se nadefinuje profil spotřeby:

```csharp
        double[] acRun = new double[24]
        {
		0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 0.5, 0.5, 0.5, 0.5
	 //  00,  01,  02,  03,  04,  05, 06,  07,  08,  09,  10,  11,  12,  13,  14,  15,  16,  17,  18,  19,  20,  21,  22,  23 
	};
```

Poté se vytvoří [objekt simulátoru zařízení](https://github.com/fyziktom/VirtualEconomyFramework/blob/151-EntitiesBlocks-driver/VirtualEconomyFramework/VEDriversLite.EntitiesBlocks/Consumers/DeviceSimulator.cs) ve kterém se přiřadí profil a píková spotřeba. Následně se přiřadí do entity:

```csharp
var deviceSim = new DeviceSimulator(acRun, 2);

var entity = new BaseEntity();
var addsimres = entity.AddSimulator(deviceSim);
```

Jakmile je simulátor v entitě, je možné poptat spotřebu:

```csharp
if (addsimres.Item1)
{
	var consumption = entity.GetSummedValues(BlockTimeframe.Hour, start, end, true, null, null, true);
	Assert.Equal(24 * days, consumption.Count);

	var total = 0.0;
	foreach (var cons in consumption)
		total += cons.Amount;

	Assert.Equal(-consumptionPerHour * 36 * days, total);
}
```
Celý test je možné si projít [zde](https://github.com/fyziktom/VirtualEconomyFramework/blob/4b253892d6de172afa4f7ba4e2667b9f95fa2242/VirtualEconomyFramework/VEFrameworkUnitTest/BlockEntities/EntitiesSimulators.cs#L296).

Při vytváření simulátoru je možné zadat i dny v týdnu, ve kterém zařízení bude aktivní. To se provede v konstruktoru. Mezi jednotlivými enumy je možné dělat logické součiny pro výběr více dnů, tak jak je vidět na následujícím příkladu:

```csharp
var deviceSim = new DeviceSimulator(acRun, 2, Week.Monday | Week.Tuesday | Week.Weekedn);
```

Snad jsem vypsal hlavní kombinace pro konverzi enumů správně. Pokud by test vracel při nějaké kombinaci dnů nulové bloky, tak je potřeba zkontrolovat, jestli náhodou nechybí varianta převod enumu [zde](https://github.com/fyziktom/VirtualEconomyFramework/blob/4b253892d6de172afa4f7ba4e2667b9f95fa2242/VirtualEconomyFramework/VEDriversLite.Common/Calendar/Week.cs#L26).

Test který ověřuje funkci výběru dnů pro běh simulátoru je [zde](https://github.com/fyziktom/VirtualEconomyFramework/blob/4b253892d6de172afa4f7ba4e2667b9f95fa2242/VirtualEconomyFramework/VEFrameworkUnitTest/BlockEntities/EntitiesSimulators.cs#L346).

Podle příkladu třídy [DeviceSimulator](https://github.com/fyziktom/VirtualEconomyFramework/blob/151-EntitiesBlocks-driver/VirtualEconomyFramework/VEDriversLite.EntitiesBlocks/Consumers/DeviceSimulator.cs) je možné si vytvořit i vlastní simulátor. Je potřeba jen dodržet [interface simulátorů](https://github.com/fyziktom/VirtualEconomyFramework/blob/151-EntitiesBlocks-driver/VirtualEconomyFramework/VEDriversLite.EntitiesBlocks/Entities/ISimulator.cs) jehož základ abstraktně implementuje [CommonSimulator](https://github.com/fyziktom/VirtualEconomyFramework/blob/151-EntitiesBlocks-driver/VirtualEconomyFramework/VEDriversLite.EntitiesBlocks/Entities/CommonSimulator.cs). Klíčová je implementovat funkci [GetBlocks](https://github.com/fyziktom/VirtualEconomyFramework/blob/4b253892d6de172afa4f7ba4e2667b9f95fa2242/VirtualEconomyFramework/VEDriversLite.EntitiesBlocks/Entities/CommonSimulator.cs#L46). Tato funkce se volá v rámci výpočtu v [Entitě zde](https://github.com/fyziktom/VirtualEconomyFramework/blob/4b253892d6de172afa4f7ba4e2667b9f95fa2242/VirtualEconomyFramework/VEDriversLite.EntitiesBlocks/Entities/CommonEntity.cs#L332), která je volána z funkce [GetResultBlocks](https://github.com/fyziktom/VirtualEconomyFramework/blob/4b253892d6de172afa4f7ba4e2667b9f95fa2242/VirtualEconomyFramework/VEDriversLite.EntitiesBlocks/Entities/CommonEntity.cs#L363). Ta musí obdržet jako parametr ``` addSimulators = true```, aby zahrnula bloky ze simulátorů. Pro simulátory je i předpřipravena varianta jak do nich nahrát [specifické parametry](https://github.com/fyziktom/VirtualEconomyFramework/blob/4b253892d6de172afa4f7ba4e2667b9f95fa2242/VirtualEconomyFramework/VEDriversLite.EntitiesBlocks/Entities/CommonEntity.cs#L342). Nicméně není to zatím doimplementováno.


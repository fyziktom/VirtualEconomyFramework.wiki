Knihovna [`EntitiesBlocks`](https://github.com/fyziktom/VirtualEconomyFramework/tree/main/VirtualEconomyFramework/VEDriversLite.EntitiesBlocks) nabízí možnost simulace fotovoltaické elektrárny.

Hlavní třídy jsou [definovány zde](https://github.com/fyziktom/VirtualEconomyFramework/tree/main/VirtualEconomyFramework/VEDriversLite.EntitiesBlocks/PVECalculations). 

Základním objektem je [PVPanel.cs](https://github.com/fyziktom/VirtualEconomyFramework/blob/main/VirtualEconomyFramework/VEDriversLite.EntitiesBlocks/PVECalculations/PVPanel.cs). Ten umožňuje zadání výkonu, rozměru, geografické lokace apod. Panely je možné sdružit do skupiny panelů pomocí [PVPanelsGroup.cs](https://github.com/fyziktom/VirtualEconomyFramework/blob/main/VirtualEconomyFramework/VEDriversLite.EntitiesBlocks/PVECalculations/PVPanelsGroup.cs) třídy. Skupina panelů může reprezentovat například panely na jedné sekci střechy, která je orientovaná jedním směrem. Skupiny panelů se společně spravují přes třídu [PVPanelsGroupsHandler.cs](https://github.com/fyziktom/VirtualEconomyFramework/blob/main/VirtualEconomyFramework/VEDriversLite.EntitiesBlocks/PVECalculations/PVPanelsGroupsHandler.cs).

Funkce simulátoru si můžete vyzkoušet v [online demo aplikaci](https:/energy.ve-nft.com/). Jde o [tento projekt](https://github.com/fyziktom/VirtualEconomyFramework/tree/main/VirtualEconomyFramework/VEBlazor.EntitiesBlocks.Demo.Energy). Simulátor je v aplikaci pod menu položkou **FVE**.

Demo aplikace je poskládané z komponent, které jsou součástí [VEFramework.VEBlazor.EntitiesBlocks](https://github.com/fyziktom/VirtualEconomyFramework/tree/main/VirtualEconomyFramework/VEFramework.VEBlazor.EntitiesBlocks) knihovny. Konkrétní [komponenty jsou k dispozici zde](https://github.com/fyziktom/VirtualEconomyFramework/tree/main/VirtualEconomyFramework/VEFramework.VEBlazor.EntitiesBlocks/PVE).
Stránka v demu, která tyto komponenty používá je [zde](https://github.com/fyziktom/VirtualEconomyFramework/blob/main/VirtualEconomyFramework/VEBlazor.EntitiesBlocks.Demo.Energy/Pages/PVESimulation.razor).

![PVE Simulace](https://ve-framework.com/ipfs/QmQAPAvt92PCJQ1owZwPJXSzkqMC4phUnRrNh5imCGYmRb)

Z pohledu kódu je dobré si prohlédnout testy pro tuto část knihovny. Ty jsou [zde](https://github.com/fyziktom/VirtualEconomyFramework/blob/main/VirtualEconomyFramework/VEFrameworkUnitTest/Energy/PVESimulator/PVESimulation.cs).

Hned [první testy](https://github.com/fyziktom/VirtualEconomyFramework/blob/a334ab84e05c80430347447f8f36c678316d1544/VirtualEconomyFramework/VEFrameworkUnitTest/Energy/PVESimulator/PVESimulation.cs#L18) řeší kontrolu výpočtu časů východu a západu slunce. Proto je potřeba u panelů zadat lokaci pomocí zeměpisné šířky a délky. 

Pro výpočet se používá OpenSource knihovna od [VPKSoft](http://www.vpksoft.net), která provádí přepis z JavaScript knihovny [SunCalc](https://github.com/mourner/suncalc). Doplnili jsme do ní funkci pro [výpočet slunečního svazku vůči ploše panelu](https://github.com/fyziktom/VirtualEconomyFramework/blob/a334ab84e05c80430347447f8f36c678316d1544/VirtualEconomyFramework/VEDriversLite.Common/Calendar/SunMoonCalcs.cs#L198) a nyní je součástí knihovny [VEDriversLite.Common](https://github.com/fyziktom/VirtualEconomyFramework/blob/main/VirtualEconomyFramework/VEDriversLite.Common/Calendar/SunMoonCalcs.cs) (se souhlasem VPKSoft).

Při vytváření panelů, je vhodné si naplnit tzv. `CommonPanel`, který je součástí `PVPanelsGroupsHandler` třídy. Jde o šablonu, která zajistí jednodušší přidávání dalších panelů - často jsou totiž při jedné instalaci stejného typu. Nastavení Common panelu lze provést následovně:

```csharp

private PVPanelsGroupsHandler PVEGrid = new PVPanelsGroupsHandler();
private Coordinates coord = new Coordinates(49.194103, 16.608998);

private void SetCommonPanel()
{
	if (PVEGrid != null)
	{
		var panel = new PVPanel()
		{
			Name = "test",
			Azimuth = 0,
			BaseAngle = MathHelpers.DegreeToRadians(23),
			DirtRatio = 0.05 / 365,
			Efficiency = 1,
			Height = 2000,
			Width = 1000,
			Latitude = coord.Latitude,
			Longitude = coord.Longitude,
			PeakPower = 0.3,
			PanelPeakAngle = MathHelpers.DegreeToRadians(90)
		};
		PVEGrid.SetCommonPanel(panel);
	}
}
```

Pro přidání panelů je potřeba přidat do handleru skupiny.


```csharp

var eastPanelsId = PVEGrid.AddGroup("East");
var southPanelsId = PVEGrid.AddGroup("South");
var westPanelsId = PVEGrid.AddGroup("West");

```

Jakmile jsou přidané skupiny a jsou známá jejich ID, lze přidat panely. V následujícícm příkladu se přidají tři typy, panelů s rozdílným azimutem (odklon od jižní osy země). Pro převod mezi stupni a radiány, lze využít funkce v [MathHelpers](https://github.com/fyziktom/VirtualEconomyFramework/blob/main/VirtualEconomyFramework/VEDriversLite.Common/MathHelpers.cs).

Poslední parametr ve funkci `AddPanelToGroup` říká, kolik kopií panelu se má přidat. V tomto případě se přidá 5 panelů v každém kroku, celkem tedy 15 panelů v celé PVE.

```csharp

SetCommonPanel();

var panelAzimuthE = MathHelpers.DegreeToRadians(-40);
var panelAzimuthS = MathHelpers.DegreeToRadians(0);
var panelAzimuthW = MathHelpers.DegreeToRadians(40);

// set template panel in this PVE
AddPanelToGroup(eastPanelsId, panelAzimuthE, true, 5);
AddPanelToGroup(southPanelsId, panelAzimuthS, true, 5);
AddPanelToGroup(westPanelsId, panelAzimuthW, true, 5);
```

Nastavení simulátoru je možné exportovat do JSON a importovat zpět. Příklad je [zde](https://github.com/fyziktom/VirtualEconomyFramework/blob/a334ab84e05c80430347447f8f36c678316d1544/VirtualEconomyFramework/VEFrameworkUnitTest/Energy/PVESimulator/PVESimulation.cs#L142).

V UI vypadá přidání panelu následovně:

![přidání panelu do pve](https://ve-framework.com/ipfs/QmcNGnvost2Uhyn1c8jp1VDTfd6NTyv4gXHrj5pXyzacEj)

V rámci [komplexního příkladu](https://github.com/fyziktom/VirtualEconomyFramework/blob/main/VirtualEconomyFramework/TestVEDriversLite/EntitiesBlocksTests.cs) je možné vidět i způsob, jak načíst konfiguraci ze souboru a přiřadit simulátor pod určitou entitu. V tu chvíli není potřeba generovat bloky ze simulátoru a vkládat je do entity ručně, ale pokud má entita PVE simulátor, tak si v průběhu výpočtu získává potřebné bloky ze simulátoru automaticky.


```csharp
// Create object
var eGrid = new BaseEntitiesHandler();
var PVESim = new PVPanelsGroupsHandler();

// Load eGrid and PVE configs json file text
var cpve = FileHelpers.ReadTextFromFile(pve);
var cgrid = FileHelpers.ReadTextFromFile(grid);

// Load eGrid and PVE simulator
if (!eGrid.LoadFromConfig(cgrid).Item1) return;
if (!PVESim.ImportConfig(cpve).Item1) return;

// Find PVE prepared (in eGrid config) entity based on Name
var pvesource = eGrid.FindEntityByName("mainPVE");

// add PVE simulator to entity
eGrid.AddSimulatorToEntity(pvesource.Id, PVESim);

```

Nyní eGrid obsahuje simulátor. Konkrétní příklad JSON konfigurace pro eGrid je [zde](https://github.com/fyziktom/VirtualEconomyFramework/blob/main/VirtualEconomyFramework/VEBlazor.EntitiesBlocks.Demo.Energy/wwwroot/sampledata.json). Příklad configu PVE je [zde](https://github.com/fyziktom/VirtualEconomyFramework/blob/main/VirtualEconomyFramework/VEBlazor.EntitiesBlocks.Demo.Energy/wwwroot/samplepve.json).

Po této konfiguraci je možné získat bloky či konkrétní hodnotu ze simulátoru. Například takto:

```csharp
var start = new DateTime(2022, 1, 1);
Coordinates coord = new Coordinates(49.194103, 16.608998);

// simulate production for each hour of day
// note: produce blocks from PVE just for precise output at the end of script
// note: For case of internal calc it is added as simulator to "pvesource" entity
var productionblocks = PVESim.GetTotalPeakPowerInHourTimeframeBlocks(start, 
								     start.AddDays(1), 
							             coord, 1.0, 
								     pvesource.Id).ToList();
```

Pokud je potřeba roční produkce, tak lze zavolat příkaz `GetGroupPeakPowerInYearBlock`, i když je název trochu zavádějící, tak funkce vrátí jako výsledek `IEnumerable` bloků, kdy pro každý den je jeden blok, který záčíná po východu slunce a končí před západem slunce. Funkce se nachází [zde](https://github.com/fyziktom/VirtualEconomyFramework/blob/a334ab84e05c80430347447f8f36c678316d1544/VirtualEconomyFramework/VEDriversLite.EntitiesBlocks/PVECalculations/PVPanelsGroupsHandler.cs#L415).


```csharp

IEnumerable<IBlock> data = new List<IBlock>();
data = PVEGrid.GetGroupPeakPowerInYearBlock(group.Item1, start.Year, coord, 1);

```

Takto vygenerované bloky ze simulátoru je možné přidat do eGridu pod konkrétní entitu. V demo aplikaci je to ta, kterou si uživatel zaklikne v hlavním stromu entit na první stránce. Příklad kódu je v demo [aplikaci zde](https://github.com/fyziktom/VirtualEconomyFramework/blob/a334ab84e05c80430347447f8f36c678316d1544/VirtualEconomyFramework/VEFramework.VEBlazor.EntitiesBlocks/PVE/PVEYearGraph.razor#L232).

![přidání bloků ze simulátoru do entity](https://ve-framework.com/ipfs/QmVdDT6vt45P6HPp1omZ1rgQL5wE4nedn8aLq2V4K2EW1z)

Předpřipravené jsou i další funkce. Ideální je projít si jejich popis v souboru [PVPanelsGoupsHandler.cs](https://github.com/fyziktom/VirtualEconomyFramework/blob/main/VirtualEconomyFramework/VEDriversLite.EntitiesBlocks/PVECalculations/PVPanelsGroupsHandler.cs).


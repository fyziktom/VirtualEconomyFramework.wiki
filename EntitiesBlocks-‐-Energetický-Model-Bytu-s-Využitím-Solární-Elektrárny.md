# Energetický Model Bytu s Využitím Solární Elektrárny

V tomto článku se dozvíte, jak vytvořit energetický model bytu s využitím solární elektrárny pomocí knihovny VEDriversLite.EntitiesBlocks. Tento model vám umožní simulovat spotřebu energie v bytě a výkon solární elektrárny za určité období.
## 1. Inicializace proměnných

Před začátkem simulace je nutné definovat několik klíčových proměnných:

### Souřadnice solární elektrárny (PVE):

```csharp
Coordinates coord = new Coordinates(12.1295883,-68.9587827);
```

### Začátek simulace:

```csharp
var start = new DateTime(2023, 9, 21);
```

### Počet dní simulace:

```csharp
var daysOfSimulation = 1;
```

### Časový rámec výstupu:

```csharp
var outputTimeframe = BlockTimeframe.Hour;
```

## 2. Vytvoření simulátorů

Pro simulaci je nutné vytvořit dvě hlavní instance - eGrid a PVESim, které reprezentují energetickou síť a solární elektrárnu:

```csharp
var eGrid = new BaseEntitiesHandler();
var PVESim = new PVPanelsGroupsHandler();
```

## 3. Definice spotřebičů

Model zahrnuje několik základních spotřebičů a jejich spotřebu:

### Klimatizace:

```csharp
var powerOfAC = 2.0;
```

### Lednice:

```csharp
var powerOfFridge = 0.25;
```

### Světla:

```csharp
var powerOfLights = 0.1;
```

### Vařič:

```csharp
var powerOfCooktop = 3.0;
```

## 4. Vytvoření hlavní entity

Pro modelování energetické sítě je nutné vytvořit hlavní entitu:

```csharp
var network = new GroupNetwork() { Type = EntityType.Consumer, Name = name, ParentId = owner };
```

## 5. Přidání místností a simulátorů

Poté, co je vytvořena hlavní entita, aplikace začíná proces přidávání místností a simulátorů do energetického modelu.

### 4.1 Přidání místnosti

V kódu je definována místnost s názvem myroom, která je reprezentována třídou GroupNetwork. Tato místnost je poté přidána do hlavní entity:

```csharp
name = "myroom";
var roomGroupId = string.Empty;
var roomEntity = new GroupNetwork() { Type = EntityType.Consumer, Name = name, ParentId = networkId };
res = eGrid.AddEntity(roomEntity, name, owner);
if (res.Item1)
    roomGroupId = res.Item2.Item2;
```

Entitu myroom je potřeba ještě přidat do hlavní entity celé sítě a to takto:

```csharp
eGrid.AddSubEntityToEntity(networkId, roomGroupId);
```

### 4.2 Přidání simulátorů

Simulátory reprezentují různé spotřebiče a jejich spotřebu energie v průběhu dne. Například klimatizace má následující hodnoty běhu pro jednotlivé hodiny:

```csharp
double[] acRun = new double[24]
{
       0.2, 0.2, 0.2, 0.2, 0.2, 0.3, 0.3, 0.4, 0.4, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.4, 0.4, 0.3, 0.3, 0.2, 0.2, 0.2, 0.2
    //  00,  01,  02,  03,  04,  05, 06,  07,  08,  09,  10,  11,  12,  13,  14,  15,  16,  17,  18,  19,  20,  21,  22,  23 
};

double[] fridgeRun = new double[24]
{
       0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.4, 0.4, 0.4, 0.5, 0.4, 0.3, 0.3, 0.3, 0.3, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2
    //  00,  01,  02,  03,  04,  05, 06,  07,  08,  09,  10,  11,  12,  13,  14,  15,  16,  17,  18,  19,  20,  21,  22,  23 
};

double[] lightsRun = new double[24]
{
       0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.5, 1.0, 1.0, 1.0, 0.0
    //  00,  01,  02,  03,  04,  05, 06,  07,  08,  09,  10,  11,  12,  13,  14,  15,  16,  17,  18,  19,  20,  21,  22,  23 
};

double[] cooktopRun = new double[24]
{
       0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.1, 0.0, 0.0, 0.0, 0.2, 0.0, 0.0, 0.0, 0.3, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0
    //  00,  01,  02,  03,  04,  05, 06,  07,  08,  09,  10,  11,  12,  13,  14,  15,  16,  17,  18,  19,  20,  21,  22,  23 
};

_ = roomEntity.AddSimulator(new DeviceSimulator(acRun, powerOfAC));
_ = roomEntity.AddSimulator(new DeviceSimulator(fridgeRun, powerOfFridge));
_ = roomEntity.AddSimulator(new DeviceSimulator(lightsRun, powerOfLights));
_ = roomEntity.AddSimulator(new DeviceSimulator(cooktopRun, powerOfCooktop));

```

Tyto hodnoty reprezentují procentní výkon klimatizace v průběhu dne. Podobné simulátory a hodnoty běhu jsou definovány i pro další spotřebiče.


## 5. Přidání solární elektrárny (FVE) do modelu

### 5.1 Vytvoření zdroje FVE

V kódu je definován zdroj FVE s názvem pvesource, který je reprezentován třídou PVESource. Tento zdroj je poté přidán do hlavní entity:

```csharp
name = "pvesource";
var pvesourceId = string.Empty;
var pvesource = new PVESource() { Type = EntityType.Source, Name = name, ParentId = networkId };
res = eGrid.AddEntity(pvesource, name, owner);
if (res.Item1)
    pvesourceId = res.Item2.Item2;
eGrid.AddSubEntityToEntity(networkId, pvesourceId);
```

### 5.2 Definice solárních panelů

Pro simulaci solární elektrárny je definován společný solární panel s určitými charakteristikami, jako je azimut, úhel, špína, efektivita, rozměry, výkon a další. Tyto charakteristiky jsou následně použity pro vytvoření skupin panelů orientovaných na východ, jih a západ:

```csharp
var panel = new PVPanel()
{
    Name = "test",
    Azimuth = 0,
    BaseAngle = MathHelpers.DegreeToRadians(15),
    DirtRatio = 0.05 / 365,
    Efficiency = 1,
    Height = 2000,
    Width = 1000,
    Latitude = coord.Latitude,
    Longitude = coord.Longitude,
    PeakPower = 0.35,
    PanelPeakAngle = MathHelpers.DegreeToRadians(90)
};
PVESim.SetCommonPanel(panel);
```

Poté jsou panely přidány do skupin:

```csharp
PVESim.CommonPanel.Azimuth = panelAzimuthE;
_ = PVESim.AddPanelToGroup(eastPanelsId, PVESim.CommonPanel, numOfPanelsInString).ToList();
PVESim.CommonPanel.Azimuth = panelAzimuthS;
_ = PVESim.AddPanelToGroup(southPanelsId, PVESim.CommonPanel, numOfPanelsInString).ToList();
PVESim.CommonPanel.Azimuth = panelAzimuthW;
_ = PVESim.AddPanelToGroup(westPanelsId, PVESim.CommonPanel, numOfPanelsInString).ToList();
```

### 5.3 Přidání simulátoru FVE do entity

Po definici panelů a jejich skupin je simulátor FVE přidán do zdrojové entity:

```csharp
eGrid.AddSimulatorToEntity(pvesourceId, PVESim);
```

Tímto způsobem je solární elektrárna přidána do energetického modelu, což umožňuje simulovat výrobu energie z solárních panelů a její interakci s ostatními složkami modelu.

## 6. Žádosti o výpočet

Po přidání všech entit a konfiguraci simulátorů aplikace začíná proces žádostí o výpočet bilancí.

### 6.1 Výpočet energetické bilance

V kódu je definována žádost o výpočet celkové energetické bilance:

```csharp
var bilance = eGrid.GetBilanceOfEntity(networkId, 
                                       outputTimeframe, 
                                       start, 
                                       start.AddDays(daysOfSimulation), 
                                       true, 
                                       false, 
                                       new List<BlockDirection>() { BlockDirection.Created }, 
                                       new List<BlockType>() { BlockType.Simulated });
```

### 6.2 Výpočet produkce energie

V kódu je definována žádost o výpočet celkové produkce energie:

```csharp
var production = eGrid.GetProductionOfEntity(networkId, 
                                             outputTimeframe, 
                                             start, 
                                             start.AddDays(daysOfSimulation), 
                                             true, 
                                             false, 
                                             new List<BlockDirection>() { BlockDirection.Created }, 
                                             new List<BlockType>() { BlockType.Simulated });
```

### 6.3 Výpočet spotřeby místností

V kódu je definována žádost o výpočet spotřeby energie v místnostech:

```csharp
var consumptionOfRooms = eGrid.GetConsumptionOfEntity(roomGroupId, 
                                                      outputTimeframe, 
                                                      start, 
                                                      start.AddDays(daysOfSimulation), 
                                                      true, 
                                                      true, 
                                                      new List<BlockDirection>() { BlockDirection.Consumed }, 
                                                      new List<BlockType>() { BlockType.Simulated });
```

V těchto žádostech je vždy specifikován identifikátor entity (např. networkId nebo roomGroupId), časový rámec, začátek a konec časového období, a další parametry specifikující typ bilance (produkce, spotřeba atd.).

V následující kapitole můžeme prozkoumat, jak jsou výsledky těchto výpočtů uloženy do souborů a jak je model rozšířen o další funkce, jako je výpis stromu entit.

## 7. Ukládání výsledků a výpisy

Po dokončení všech výpočtů aplikace začne proces ukládání výsledků a výpisů pro kontrolu a analýzu.

### 7.1 Ukládání výsledků do souboru

Výsledky výpočtů jsou formátovány a uloženy do CSV souboru. Pro každou hodnotu bilance, spotřeby a produkce je vytvořen záznam:

```csharp
var header = "Date\t" +
             "Start\t" +
             "End\t" +
             "Bilance\t" +
             "Consumption\t" +
             "Production\t" +
             "Rooms";
FileHelpers.AppendLineToTextFile(header, filename);

for (var i = 0; i < bilance.Count; i++)
{
    var line = $"{bilance[i].StartTime.ToString("yyyy:MM:dd")}\t" +
               $"{bilance[i].StartTime.ToString("hh:mm:ss")}\t" +
               $"{bilance[i].EndTime.ToString("hh:mm:ss")}\t" +
               $"{Math.Round(bilance[i].Amount, 2)}\t" +
               $"{Math.Round(consumption[i].Amount, 2)}\t" +
               $"{Math.Round(production[i].Amount, 2)}\t" +
               $"{Math.Round(consumptionOfRooms[i].Amount, 2)}";
    FileHelpers.AppendLineToTextFile(line, filename);
}
```

### 7.2 Exportování konfigurace

Celá konfigurace energetického modelu a simulátoru FVE je exportována do JSON souborů pro pozdější použití nebo analýzu:

```csharp
var export = eGrid.ExportToConfig();
if (export.Item1)
    FileHelpers.WriteTextToFile($"eGrid-{fileNote}-{case_calculation}.json", export.Item2);

var exportpve = PVESim.ExportConfig();
if (exportpve.Item1)
    FileHelpers.WriteTextToFile($"PVESim-{fileNote}-{case_calculation}.json", exportpve.Item2);
```

### 7.3 Výpis stromu entit

Aby uživatelé mohli lépe porozumět struktuře a hierarchii energetického modelu, aplikace také poskytuje funkci pro výpis stromu entit. Tato funkce umožňuje vizuální kontrolu všech entit, jejich vztahů a hierarchie v modelu.

```csharp
await Console.Out.WriteLineAsync("-------------------Entities Tree------------------------");
var tree = eGrid.GetTree(networkId);
TreeViewHelpers.PrintTree(tree, "\n", false);
```

## 8. Zhodnocení

Na základě simulovaných dat z modelu můžeme provést důkladné zhodnocení energetické efektivity obou typů solárních elektráren.

### 8.1 Menší elektrárna (18 350W panelů)

![obrazek](https://github.com/fyziktom/VirtualEconomyFramework/assets/78320021/0559d1a7-d4ab-490d-9458-f26964197ed1)

![obrazek](https://github.com/fyziktom/VirtualEconomyFramework/assets/78320021/f0bbd3da-9ae8-4ba3-8c08-a4ef30ee6c8c)


Z obrázku výše lze vidět, že menší elektrárna generuje určité množství energie, které pokrývá část celkové spotřeby. Zde můžete doplnit další informace a komentáře k výsledkům menší elektrárny na základě screenshotu a vašich pozorování.

### 8.2 Větší elektrárna (27 350W panelů)

![obrazek](https://github.com/fyziktom/VirtualEconomyFramework/assets/78320021/8040c5e7-1679-4cbd-a641-ec18cf0276e8)
![obrazek](https://github.com/fyziktom/VirtualEconomyFramework/assets/78320021/6d6659cd-5dbc-4421-943b-90371fb4c012)


Z obrázku výše lze vidět, že větší elektrárna generuje více energie než menší elektrárna a může pokrývat větší část celkové spotřeby. Zde můžete doplnit další informace a komentáře k výsledkům větší elektrárny na základě screenshotu a vašich pozorování.


## 9. Celý kód aplikace

Vytvoření vlastní konzolové aplikace pro simulaci energetického modelu je jednoduchý proces, který může být dokončen v několika krocích.

### 9.1 Vytvoření nového projektu

    Otevřete Visual Studio (nebo jiné vývojové prostředí pro C#).
    Vytvořte nový projekt a vyberte typ projektu "Konzolová aplikace".

### 9.2 Instalace potřebných knihoven

    Otevřete správce balíčků NuGet (v Visual Studiu: Nástroje -> Správce balíčků NuGet -> Spravovat balíčky NuGet pro řešení).
    Vyhledejte a nainstalujte balíček VEDriversLite.EntitiesBlocks.
    Pokud váš kód vyžaduje další knihovny, nainstalujte je stejným způsobem.

### 9.3 Přidání třídy pro výpočet

Poté je vhodné přidat samostatnou třídu (například EnergeticsModel.cs), kde bude funkce statická funkce Calculate. V ní bude kód který je popsaný výše. 
Tato funkce se poté může zavolat z hlavního souboru Program.cs následovně:

```csharp
using EnergeticModel;

Console.WriteLine("Welcome in energetic model calculation demo");

await EnergeticsModel.Calculate();
Console.WriteLine("End of the program. Press Enter to exit...");
Console.ReadLine();
```

### 9.4 Celý příklad skriptu pro soubor EnergeticsModel.cs

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using VEDriversLite.Common;
using VEDriversLite.Common.Calendar;
using VEDriversLite.EntitiesBlocks;
using VEDriversLite.EntitiesBlocks.Blocks;
using VEDriversLite.EntitiesBlocks.Consumers;
using VEDriversLite.EntitiesBlocks.Entities;
using VEDriversLite.EntitiesBlocks.Handlers;
using VEDriversLite.EntitiesBlocks.PVECalculations;
using VEDriversLite.EntitiesBlocks.Sources;
using VEDriversLite.EntitiesBlocks.Tree;

namespace EnergeticModel
{
    internal static class EnergeticsModel
    {
        public static async Task Calculate(string ownerName = "house", string fileNote = "house", int case_calculation = 0)
        {
            // SET Coordinates of PVE
            Coordinates coord = new Coordinates(12.1295883,-68.9587827);
            // SET Start of the simulation
            var start = new DateTime(2023, 9, 21);
            // SET Number of days which you want to simulate
            var daysOfSimulation = 1;
            // SET output timeframe which will be calculated as step
            var outputTimeframe = BlockTimeframe.Hour;
            // create simulator objects
            var eGrid = new BaseEntitiesHandler();
            var PVESim = new PVPanelsGroupsHandler();

            var owner = ownerName;

            var filename = $"{DateTime.UtcNow.ToString("yyyy_MM_ddThh_mm_ss")}-{owner}-{fileNote}-{case_calculation}-blocks.csv";

            var powerOfAC = 2.0;
            var powerOfFridge = 0.25;
            var powerOfLights = 0.1;
            var powerOfCooktop = 3.0;

            ////////////////////////////////////////////////
            #region MainEntity
            var name = "network";
            var networkId = string.Empty;
            var network = new GroupNetwork() { Type = EntityType.Consumer, Name = name, ParentId = owner };
            var res = eGrid.AddEntity(network, name, owner);
            if (res.Item1)
                networkId = res.Item2.Item2;

            #endregion
            ////////////////////////////////////////////////
            #region Rooms

            name = "myroom";
            var roomGroupId = string.Empty;
            var roomEntity = new GroupNetwork() { Type = EntityType.Consumer, Name = name, ParentId = networkId };
            res = eGrid.AddEntity(roomEntity, name, owner);
            if (res.Item1)
                roomGroupId = res.Item2.Item2;

            eGrid.AddSubEntityToEntity(networkId, roomGroupId);

            double[] acRun = new double[24]
            {
                0.2, 0.2, 0.2, 0.2, 0.2, 0.3, 0.3, 0.4, 0.4, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.4, 0.4, 0.3, 0.3, 0.2, 0.2, 0.2, 0.2
             //  00,  01,  02,  03,  04,  05, 06,  07,  08,  09,  10,  11,  12,  13,  14,  15,  16,  17,  18,  19,  20,  21,  22,  23 
            };

            double[] fridgeRun = new double[24]
            {
                0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.4, 0.4, 0.4, 0.5, 0.4, 0.3, 0.3, 0.3, 0.3, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2
             //  00,  01,  02,  03,  04,  05, 06,  07,  08,  09,  10,  11,  12,  13,  14,  15,  16,  17,  18,  19,  20,  21,  22,  23 
            };

            double[] lightsRun = new double[24]
            {
                0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.5, 1.0, 1.0, 1.0, 0.0
             //  00,  01,  02,  03,  04,  05, 06,  07,  08,  09,  10,  11,  12,  13,  14,  15,  16,  17,  18,  19,  20,  21,  22,  23 
            };

            double[] cooktopRun = new double[24]
            {
                0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.1, 0.0, 0.0, 0.0, 0.2, 0.0, 0.0, 0.0, 0.3, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0
             //  00,  01,  02,  03,  04,  05, 06,  07,  08,  09,  10,  11,  12,  13,  14,  15,  16,  17,  18,  19,  20,  21,  22,  23 
            };

            _ = roomEntity.AddSimulator(new DeviceSimulator(acRun, powerOfAC));
            _ = roomEntity.AddSimulator(new DeviceSimulator(fridgeRun, powerOfFridge));
            _ = roomEntity.AddSimulator(new DeviceSimulator(lightsRun, powerOfLights));
            _ = roomEntity.AddSimulator(new DeviceSimulator(cooktopRun, powerOfCooktop));

            #endregion
            ////////////////////////////////////////////////

            ////////////////////////////////////////////////
            #region PVESource

            name = "pvesource";
            var pvesourceId = string.Empty;
            var pvesource = new PVESource() { Type = EntityType.Source, Name = name, ParentId = networkId };
            res = eGrid.AddEntity(pvesource, name, owner);
            if (res.Item1)
                pvesourceId = res.Item2.Item2;

            eGrid.AddSubEntityToEntity(networkId, pvesourceId);

            var panelAzimuthE = MathHelpers.DegreeToRadians(-45);
            var panelAzimuthS = MathHelpers.DegreeToRadians(0);
            var panelAzimuthW = MathHelpers.DegreeToRadians(45);

            var eastPanelsId = PVESim.AddGroup("East");
            var southPanelsId = PVESim.AddGroup("South");
            var westPanelsId = PVESim.AddGroup("West");

            // setup common panel parameters
            if (PVESim != null)
            {
                var panel = new PVPanel()
                {
                    Name = "test",
                    Azimuth = 0,
                    BaseAngle = MathHelpers.DegreeToRadians(15),
                    DirtRatio = 0.05 / 365,
                    Efficiency = 1,
                    Height = 2000,
                    Width = 1000,
                    Latitude = coord.Latitude,
                    Longitude = coord.Longitude,
                    PeakPower = 0.35,
                    PanelPeakAngle = MathHelpers.DegreeToRadians(90)
                };
                PVESim.SetCommonPanel(panel);
            }

            var numOfPanelsInString = 9;

            // add panels in this PVE Simulator
            PVESim.CommonPanel.Azimuth = panelAzimuthE;
            _ = PVESim.AddPanelToGroup(eastPanelsId, PVESim.CommonPanel, numOfPanelsInString).ToList();
            PVESim.CommonPanel.Azimuth = panelAzimuthS;
            _ = PVESim.AddPanelToGroup(southPanelsId, PVESim.CommonPanel, numOfPanelsInString).ToList();
            PVESim.CommonPanel.Azimuth = panelAzimuthW;
            _ = PVESim.AddPanelToGroup(westPanelsId, PVESim.CommonPanel, numOfPanelsInString).ToList();

            // add PVE simulator to entity
            eGrid.AddSimulatorToEntity(pvesourceId, PVESim);

            #endregion
            ////////////////////////////////////////////////

            // print Entities tree

            await Console.Out.WriteLineAsync("-------------------Entities Tree------------------------");
            var tree = eGrid.GetTree(networkId);
            TreeViewHelpers.PrintTree(tree, "\n", false);

            await Console.Out.WriteLineAsync("--------------------------------------------------------");
            // print PVE info

            await Console.Out.WriteLineAsync("---------------------PVE Info------------------------");
            await Console.Out.WriteLineAsync($"Total Peak Power of PVE: {Math.Round(PVESim.TotalPeakPower, 2)} kWp");
            await Console.Out.WriteLineAsync($"Total Number Of panels: {PVESim.PanelCount}");
            await Console.Out.WriteLineAsync($"Dimension of one common panel: Width: {Math.Round((PVESim.CommonPanel.Width / 1000), 3)} m, Height: {Math.Round((PVESim.CommonPanel.Height / 1000), 3)} m");
            await Console.Out.WriteLineAsync($"Area of one common panel: {Math.Round((PVESim.CommonPanel.Width / 1000) * (PVESim.CommonPanel.Height / 1000), 3)} m2");
            await Console.Out.WriteLineAsync($"Total Panels Area: {Math.Round(PVESim.PanelCount * (PVESim.CommonPanel.Width / 1000) * (PVESim.CommonPanel.Height / 1000), 3)} m2");
            await Console.Out.WriteLineAsync("--------------------------------------------------------");

            // calculate bilance in specific range
            var bilance = eGrid.GetConsumptionOfEntity(networkId,
                                                       outputTimeframe,
                                                       start,
                                                       start.AddDays(daysOfSimulation),
                                                       true,
                                                       true,
                                                       new List<BlockDirection>() { BlockDirection.Created, BlockDirection.Consumed },
                                                       new List<BlockType>() { BlockType.Simulated });

            await DrawBlocks("Bilance", bilance, start, start.AddDays(daysOfSimulation));

            var bilanceProfile = DataProfileHelpers.ConvertBlocksToDataProfile(bilance);

            // calculate consumption in specific range
            var consumption = eGrid.GetConsumptionOfEntity(networkId,
                                                           outputTimeframe,
                                                           start,
                                                           start.AddDays(daysOfSimulation),
                                                           true,
                                                           true,
                                                           new List<BlockDirection>() { BlockDirection.Consumed },
                                                           new List<BlockType>() { BlockType.Simulated });

            await DrawBlocks("Consumption", consumption, start, start.AddDays(daysOfSimulation));

            // calculate production in specific range
            var production = eGrid.GetConsumptionOfEntity(networkId,
                                                          outputTimeframe,
                                                          start,
                                                          start.AddDays(daysOfSimulation),
                                                          true,
                                                          false,
                                                          new List<BlockDirection>() { BlockDirection.Created },
                                                          new List<BlockType>() { BlockType.Simulated });

            await DrawBlocks("Production", production, start, start.AddDays(daysOfSimulation));

            // calculate consumption of rooms in specific range
            var consumptionOfRooms = eGrid.GetConsumptionOfEntity(roomGroupId,
                                                                  outputTimeframe,
                                                                  start,
                                                                  start.AddDays(daysOfSimulation),
                                                                  true,
                                                                  true,
                                                                  new List<BlockDirection>() { BlockDirection.Consumed },
                                                                  new List<BlockType>() { BlockType.Simulated });

            await DrawBlocks("Consumption Of Rooms", consumptionOfRooms, start, start.AddDays(daysOfSimulation));


            /////////////////////////////////////////
            // Save values to the file
            #region SaveValues

            var header = "Date\t" +
                         "Start\t" +
                         "End\t" +
                         "Bilance\t" +
                         "Consumption\t" +
                         "Production\t" +
                         "Rooms";

            FileHelpers.AppendLineToTextFile(header, filename);
            for (var i = 0; i < bilance.Count; i++)
            {
                var line = $"{bilance[i].StartTime.ToString("yyyy:MM:dd")}\t" +
                           $"{bilance[i].StartTime.ToString("hh:mm:ss")}\t" +
                           $"{bilance[i].EndTime.ToString("hh:mm:ss")}\t" +
                           $"{Math.Round(bilance[i].Amount, 2)}\t" +
                           $"{Math.Round(consumption[i].Amount, 2)}\t" +
                           $"{Math.Round(production[i].Amount, 2)}\t" +
                           $"{Math.Round(consumptionOfRooms[i].Amount, 2)}";

                FileHelpers.AppendLineToTextFile(line, filename);
            }

            var export = eGrid.ExportToConfig();
            if (export.Item1)
                FileHelpers.WriteTextToFile($"eGrid-{fileNote}-{case_calculation}.json", export.Item2);
            var exportpve = PVESim.ExportConfig();
            if (exportpve.Item1)
                FileHelpers.WriteTextToFile($"PVESim-{fileNote}-{case_calculation}.json", exportpve.Item2);

            #endregion
            /////////////////////////////////////////////////////
        }

        private static async Task DrawBlocks(string heading, List<IBlock> blocks, DateTime start, DateTime end)
        {
            await Console.Out.WriteLineAsync($"-------------------{heading}--------------------:");
            await Console.Out.WriteLineAsync("Results:");
            await Console.Out.WriteLineAsync($"StartTime: {start}");
            await Console.Out.WriteLineAsync($"EndTime: {end}");
            await Console.Out.WriteLineAsync($"Calculated Data:");
            var total = 0.0;
            foreach (var block in blocks)
            {
                await Console.Out.WriteLineAsync($"\t{block.StartTime.ToString("yyyy_MM_dd-hh:mm")} - {block.EndTime.ToString("yyyy_MM_dd-hh:mm")}, Amount: {Math.Round(block.Amount, 2)} kWh.");
                total += block.Amount;
            }
            await Console.Out.WriteLineAsync($"Total Bilance: {total} kWh");
            await Console.Out.WriteLineAsync("--------------------END------------------:");

        }
    }
}


```
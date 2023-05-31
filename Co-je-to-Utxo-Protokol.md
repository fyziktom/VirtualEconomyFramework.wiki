# Utxo protokol

Abych mohl začít psát o novém Blockchain Indexer Serveru, tak jsem se rozhodl prvně napsat něco málo o Utxo protokolu. To je protokol používaný například u Bitcoin, Litecoin, Neblio a dalších veřejných blockchainů/kryptoměn. Nicméně ten princip je obecně přenositelný i mimo oblast blockchainu. Definice Utxo protokolu by byla hodně blízká definici blockchainu jako takového. Nicméně slovo blockchain zároveň často vyvolává v lidech pocit, že musí být decentralizovaně ukládaný a celá síť musí být decentraliozvaná. Není tomu tak. Utxo protokol lze provozovat i samostatně třeba na úrovni databáze či IoT protokolu. Tedy lze říci, že Utxo protokol lze použít v jakémkoliv Unified Namespace. 

## Co to znamená Utxo?
Utxo je zkratka pro Unspended Transaction Output. V překladu neutracený výstup transakce. Utxo přišlo spolu s blockchainem, takže je v tom určitý ekvivalent ke klasickým penězům na kterém se to dobře vysvětlje. Představme si, že každé Utxo (neutracený výstup) je bankovka v naší peněžence nebo něčí peněžence. Peněženka je pak ekvivalentem k Adrese kompatibilní s daným Utxo protokolem. V peněžence může mít Alice několik bankovek, třeba:

- 100 CZK - Utxo 1
- 1000 CZK - Utxo 2
- 5000 CZK - Utxo 3

A Bob:

- 1000 CZK - Utxo 4

Každá bankovka má unikátní číslo, stejně tak každé Utxo má unikátní identifikátor. Ten je složen s ID transakce, kde vzniknul tento výstup (zbytek co mě někdo vrátil, když jsem mu posledně platil) a také Index výstupu. U Utxo protokolu totiž v transakci je přesně zapsané pořadí výstupů, které při transakci vznikly. Proto se na ně můžu v budoucnu odkázat. 
Nyní už k transakci. Řekněme, že Alice chce poslat bobovi 500 CZK. Tedy bude potřebovat vybrat si kterou "bankovku"/Utxo chce použít, například 1000 CZK. 

```mermaid
sequenceDiagram
    Alice->>Bob: Alice chce odeslat Bobovi 500 CZK pomocí Utxo2
    Note over Alice: Alice používá Utxo2 jako vstup transakce. <br/> Celý Utxo2 (1000 CZK) je vstupem.
    Alice->>Bob: Alice vytváří transakci s výstupy 500 CZK pro Boba a 500 CZK pro sebe
    Note over Alice: Transakce je nyní:<br/> Vstup: Utxo2 (1000 CZK)<br/> Výstupy: 500 CZK pro Boba (Utxo5), 500 CZK pro Alice (Utxo6)
    Alice-->>Bob: Bob obdrží 500 CZK (Utxo5)
    Alice-->>Alice: Alice obdrží zpět 500 CZK (Utxo6)
    Note over Alice, Bob: Bobova "peněženka" nyní obsahuje Utxo4 a Utxo5. <br/>Alice má Utxo1, Utxo3 a Utxo6.

```

Tyto výstupy se stávají novými Utxo, které mohou být použity v budoucích transakcích. Bobovo Utxo je nově vytvořených 500 CZK (Utxo5) a Alice dostane zpět 500 CZK jako Utxo6.

Bobova "peněženka" bude poté obsahovat Utxo4 a Utxo5, zatímco Alice bude mít Utxo1, Utxo3 a Utxo6. Každé Utxo může být použito pouze jednou, takže jakmile je Utxo použito jako vstup pro transakci, nemůže být znovu použito.

Důležité je také poznamenat, že při odesílání transakce musí být digitálně podepsána osobou, která odesílá mince. To znamená, že Alice musí podepsat transakci, kterou odesílá Bobovi, aby bylo jasné, že ona je skutečnou osobou odesílající mince.

Tento model Utxo přináší několik výhod pro blockchainové sítě, včetně zvýšení bezpečnosti a transparentnosti transakcí. Výsledkem je, že každá mince (nebo v našem případě koruna) má jasnou historii transakcí a nemůže být dvakrát utracena.

V praxi je Utxo transakce většinou zapsaná jako JSON. Příklad reálné transakce je zde:

```json
{
  "hash": "137eaf40550d499675d0aacb1cfc91ac1da7d804fac27908a782281e374eeb53",
  "ver": 1,
  "vin_sz": 1,
  "vout_sz": 2,
  "lock_time": 0,
  "size": 229,
  "in": [
    {
      "prev_out": {
        "hash": "2b9927545d879204178951e078a1a085fa00f21e2486bfb1d3c8f24dbd9cfb18",
        "n": 1
      },
      "scriptSig": "304402207754ca0d054e3a9ea9b755087e024514dc415d4a130385c80b03e8e31d19193602202702ea0f27a285f3b75d59ad35ad29b47f7f6fcf1f7256889902daa3cd71256b01 032a9a9c67dff3f9ab1f37b5e428f6fccd575781cdf9f89f14930d0412289dc96c"
    }
  ],
  "out": [
    {
      "value": "25.00000000",
      "scriptPubKey": "OP_DUP OP_HASH160 e875bd9be3588ddb0ca5fbab1999419418bde9f9 OP_EQUALVERIFY OP_CHECKSIG"
    },
    {
      "value": "4.98940000",
      "scriptPubKey": "OP_DUP OP_HASH160 53006ef740df3e2975845abb3bbc0ff4f8479fd0 OP_EQUALVERIFY OP_CHECKSIG"
    }
  ]
}
```
V této transakci je také jen jeden vstup a dva výstupy. Pro vysvětlení:

- Vstupy:
	- Hash je ID transakce. U vstupu říká, v jaké transakci tento výstup vzniknul. 
	- N je index výstupu. Tedy pořadí výstupu v transakci na kterou odkazuje Hash
	- ScriptSig obsahuje podpis transakce a veřejný klíč (jsou odděleny mezerou). Pomocí veřejného klíče musí být možné ověřit podpis transakce. Protože každý výstup obsahuje určitou formu veřejného klíče, tak se dá ověřit, jestli to podepsal skutečný vlastník výstupu.
- Výstupy:
	- Value: hodnota výstupu. Nějaká abstraktní hodnota, kde suma všech výstupů musí odpovídat součtu všech vstupů transakce mínus poplatek za transakci, pokud se nějaký platí.
	- scriptPubKey: je sestava příkazů + hashe veřejného klíče, který říká, který veřejný klíč (v podstatě adresa) vlastní daný výstup.

Mezi výstupy jde u většiny běžných blockchainů také vložit zprávu. Ta se vkládá jako výstup bez výstupní hodnoty, nebo s hodnotou minimální možnou u daného blockchainu a v jejím scriptPubKey se nachází příkaz "OP_RETURN" a za ním data převedená do hexadecimální podoby. U většiny blockchainů je velikost limitována. Například u Bitcoin nebo Dogecoin je to jen 83 bytů. U Neblio blockchainu je to až 4kB. Nicméně pokud používám vlastní implementaci Utxo protokolu nezávislou na blockchainu je možné si definovat vlastní velikost. Stejně tak i případně další vlastnosti u vstupů či výstupů. Obecný princip odkazování na výstupy ve vstupech a jejich podepisování zůstane zachován. To je taky ta hlavní z myšlenek Utxo protokolu. 

Pokud mám zprávu včetně nějakého datového výstupu může to vypadat následovně:

```json 
{
	"size": 618,
	"txid": "2c4507b2b516b166663826d59e0cc1a9c22f3fbd2e4b2af0ae1695e22036d689",
	"version": 1,
	"time": 1685035926,
	"locktime": 0,
	"ntp1": true,
	"vin": [
		{
			"txid": "315fbe7b7e8a5345c55fcad0de5e30c25adcd8ca77faab01ab9092d8ad432d39",
			"vout": 0,
			"scriptSig": {
				"asm": "3044022071812c420ec638d924a626e557355455b84769dd0911f6801ca1da8163cc19440220015ce79247236f209d406bbded6a9cfe2c9aa415a865626714f6631deec04efa01 023e333150345a4211c172754f39616a55e3eb817bfde6abd5f6503e9ff77e9cee"
			}
		},
		{
			"txid": "d051a50169eabd91bdd044eb4b06471a631d309ae54df28e6586a0abe52529b6",
			"vout": 0,
			"scriptSig": {
				"asm": "3044022051899d44a168623c7fb8593e560a2b78f82dd90bda1f61ad124d7367ac31b63502207c3f9b64a6a7be5ec3ed13cf487ac74de96a544ca073e03deb0ab41fdec381d201 023e333150345a4211c172754f39616a55e3eb817bfde6abd5f6503e9ff77e9cee"
			}
			
		},
		{
			"txid": "329aa2480a69850d2a9b47311552f3dead3edcae3a72160b39d3cd91dacffb1c",
			"vout": 2,
			"scriptSig": {
				"asm": "3044022019c1e303ed647df1fac62bf86d45867575053b01da3c15559a63d3e6d2c631e9022006c0b6e4e419676a8c764a2bc90f3caec297d849d75af0089aa49bd380c4e7e601 023e333150345a4211c172754f39616a55e3eb817bfde6abd5f6503e9ff77e9cee"
			}
		}
	],
	"vout": [
		{
			"value": 0.0001,
			"n": 0,
			"scriptPubKey": {
				"asm": "OP_DUP OP_HASH160 e875bd9be3588ddb0ca5fbab1999419418bde9f9 OP_EQUALVERIFY OP_CHECKSIG",
			}
		},
		{
			"value": 0.0001,
			"n": 1,
			"scriptPubKey": {
				"asm": "OP_RETURN 4e54031001002c6000000047789cab562a2d4e2d72492c4954b2aa56ca4d05d1d1d54a7e6e214a564a698939c5a94ab53ad54a8ec92599f979402197d4e292a2fc4a85fc3405a09a62a5dad8da5a000af416d0",
				"type": "nulldata"
			}
		},
		{
			"value": 14.9904,
			"n": 2,
			"scriptPubKey": {
				"asm": "OP_DUP OP_HASH160 e875bd9be3588ddb0ca5fbab1999419418bde9f9 OP_EQUALVERIFY OP_CHECKSIG",
			}
		}
	],
	"blockhash": "f72ced93e61a77928b852fe128e31d7c67d4d82d2a9ae702a7772b66610b2f63",
	"confirmations": 16683,
	"blocktime": 1685035926
}
```

Toto je transakce, kde dochází k práci i s tzv. NFT. což je zkratka pro "Non-Fungible Token". Což je určitá nádstavba protokolu Utxo, kdy se do pole OP_RETURN přidávají data, která říkají, že určitý výstup s sebou ponese i další virtuální hodnotu definovanou v tom protokolu. Tedy například zde je použit protokol NTP1 vytvořený týmem Neblio. Jedná se o začátek dat ve výstupu OP_RETURN. Konkrétně jde o tuto část:

4e54031001002c6000000047

Protokol začíná hlavičkou "4e54" a následuje verze protokolu a poté typ příkazu (například "vytvoření" nebo "přenos") a poté instrukce pro mapování výstupů a konkrétní hodnoty, tzv. Transfer Instructions. To co porkačuje v OP_RETURN od "789c" jsou uživatelská data, která jsou zkomprimovaná a převedená na hexacedcimální hodnoty/zobrazení jako string.

Za zmínku ještě stojí hodnota výstupů, které mají mít v sobě nějaké tokeny. Konkrétně u Neblio blockchainu je to řešeno tak, že má výstup hodnotu, která je rovna minimální možné na tomto blockchainu, tedy 0.0001 NEBL. To je také hodnota minimálního poplatku za transakci. Tím se zvyšuje i přehlednost transakce a zrychluje možnost hledání tokenových Utxos. A samozřejmě při vlastní implementaci lze i s touto hodnotou pracovat v širším rozsahu a vytvořit si například různé kategorie, které budou odlišeny hodnotou. Toto už je víceméně na konkrétním usecase a fantazii.

Kdyby někoho zajímalo více detailů ohledně tohoto protokolu, tak je možné si projít třídu [NTP1ScriptHelpers.cs](https://github.com/fyziktom/VirtualEconomyFramework/blob/182-blockchain-indexer/VirtualEconomyFramework/VEDriversLite/Neblio/NTP1ScriptHelpers.cs), kde je řešena tvorba a parsování tohoto protokolu a případně i [testy](https://github.com/fyziktom/VirtualEconomyFramework/blob/182-blockchain-indexer/VirtualEconomyFramework/VEFrameworkUnitTest/Neblio/SendNeblioNTP1TransactionTests.cs).

V obecném případě zkoumání Utxos doporučuji projít si třídu [NeblioTransactionHelpers.cs](https://github.com/fyziktom/VirtualEconomyFramework/blob/182-blockchain-indexer/VirtualEconomyFramework/VEDriversLite/Neblio/NeblioTransactionHelpers.cs), kde je vidět, jak se skládají různé typy transakcí jak klasických, tak tokenových. Utxo protokol totiž umožňuje v transakci v podstatě sdružovat/rozdělovat jednotlivé hodnoty vstupů, takže je možné s tím vyřešit správu řady důležitých procesů v oblasti správy dat.

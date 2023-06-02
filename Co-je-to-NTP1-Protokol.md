# Co je to NTP1 Protkol

Již ve článku [Co je to Utxo Protokol](https://github.com/fyziktom/VirtualEconomyFramework/wiki/Co-je-to-Utxo-Protokol) jsem se zmínil o NTP1 protokolu. Jedná se o "Neblio Token Protokol 1". Je to způsob jak zakódovat informace o přenosu tokenů mezi adresama v rámci blockchainové transakce. Originálně byl prezentován poprvé týmem Neblio blockchainu. Jeho podstatou je, že se nachází jakoby na úrovni 2 vrstvy, ale je přímo provázaný s logikou vstupů/výstupů Utxo protokolu nebo obecně nějakých vstupů či výstupů, protože NTP1 protokol lze v podstatě použít i mimo oblast blockchainu. 

První asi bude dobré ještě znovu zopakovat co je to ten token. Obecně je to v podstatě jen pojmenování pro nějakou unifikovanou jednotku. Příkladem jsou totiž nejen tokeny v blockchainech, ale i tokeny v rámci AI, kde se token používá pro vyjádření určité části slova/věty a podle toho se určuje strojová délka vět. Je to také jen abstraktní pojmenování stejně jako u blockchainu. U blockchainů token vyjadřuje, že mám na své adrese záznam provázaný s nějakým protokolem (jako například NTP1), který říká, že mám něčeho jednotku. Pokud jich mám více, mám více tokenů. S tím že například u NTP1 protokolu mám možnost mít pod jedním záznamem i více tokenů sdružených dohromady (tedy ne 1, 1 a 1 samostatně...ale 3). Lépe to bude pochopitelné na následujících příkladech transakcí.

Když bychom to nyní vstáhli na případ NTP1 protokolu, tak ten slouží k tomu, aby se zakódovalo který vstup má přiřazeno kolik tokenů a jestli jsou to tokeny nově vytvořené, nebo jestli došlo k transferu z nějakého vstupu. Zároveň tento protokol umožňuje rozlišovat typy tokenů a každá tokenová transakce s sebou může nést uživatelská data.

Jak bylo žmíněno již ve článku o Utxo protokolu, tak v Neblio blockchainu se tokenové výstupy/Utxa vyznačují tím, že mají hodnotu 0.0001 NEBL neboli 10000 NEBL Satoshi. Jedná se o stejnou částku jaká je pro poplatek za transakci a zároveň je to minimální poslatelná částka. Tím je celkem dobře zajištěno filtrování výstupů, protože je hned na první "if" jasné, jestli by to mohlo být tokenové Utxo nebo ne. 

Nyní již k příkladu transakce:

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
Data NTP1 protokolu se v transakci nachází ve výstupu se scriptem "OP_RETURN". Jedná se primárně o začátek dat ve výstupu OP_RETURN. Klíčové je pro rozpoznání počtu tokenů a výstupů tato část:

4e54031001002c6000000047

Zbytek od "789c" jsou uživatelská metadata v komprimované podobě. K tomu se vrátím za chvíli. Nyní k NTP1 protokolu. 

## Formát dat

Důležité je na začátek poznamenat, že data jsou převedená do hexadecimální reprezentace bytů a jsou zobrazené jako string. Tedy první dva znaky tvoří jeden byte. Tedy pokud se bavíme například o prvních dvou bytech, tak se jedná o 

"4e54"

Tedy o "4e" jako první byte a "54" jako druhý byte. Jejich decimální reprezentace by tedy byla "78" a "84". Ve VEFramework je funkce pro [převod hex string na byte array k dispozici zde](https://github.com/fyziktom/VirtualEconomyFramework/blob/47e72c1e6a4680a4725311048c83865af19fde9f/VirtualEconomyFramework/VEDriversLite/Neblio/NTP1ScriptHelpers.cs#L78) a inverzní funkce je [zde](https://github.com/fyziktom/VirtualEconomyFramework/blob/47e72c1e6a4680a4725311048c83865af19fde9f/VirtualEconomyFramework/VEDriversLite/Neblio/NTP1ScriptHelpers.cs#L597)

Nyní k částem protokolu.

## Hlavička a typ příkazu/transakce

První dva byty "4e54" jsou hlavička protokolu. Tak se pozná, že je to NTP1 protokol. Nebo alespoň měl by být.

Následuje verze protokolu "03". Protokol je aktuálně verze 3, tak jak je v tomto příkladu. 

Další byte idenfitikuje typ transakce. Celkem jsou nyní tři typy transakcí:

- 00 hex = 0 dec => Issuance - vytvoření tokenů
- 10 hex = 16 dec => Transfer - přesun tokenů
- 20 hex = 32 dec => Burn - zničení tokenů

Po tuto část se provádí parsování protokolu v rámci [této funkce](https://github.com/fyziktom/VirtualEconomyFramework/blob/47e72c1e6a4680a4725311048c83865af19fde9f/VirtualEconomyFramework/VEDriversLite/Neblio/NTP1ScriptHelpers.cs#L266).

Za touto částí se protokol liší podle typu transakce. Prvně popíšu transfer, který je jednodušší (a v podstatě stejný jako Burn).

## Transfer transakce

Při transfer transakci jsou za typem transakce tzv. ["Transfer Instructions"](https://github.com/fyziktom/VirtualEconomyFramework/blob/47e72c1e6a4680a4725311048c83865af19fde9f/VirtualEconomyFramework/VEDriversLite/Neblio/NTP1ScriptHelpers.cs#L59). Tedy přesněji první byte za typem transakce je počet Transfer Instrukcí a až poté následují samotné instrukce. Ty obsahují:

- amount = počet tokenů
- vout_num = číslo výstupu ke kterému tokeny náleží
- first_byte and skipinput = ty slouží k oddělení jednotlivých instrukcí

Parsování transfer instrukcí se věnuje [tato část kódu](https://github.com/fyziktom/VirtualEconomyFramework/blob/47e72c1e6a4680a4725311048c83865af19fde9f/VirtualEconomyFramework/VEDriversLite/Neblio/NTP1ScriptHelpers.cs#L299)

Za transfer instrukcemi následují 4 byty, které určují velikost metadat a zbytek už jsou samotná metadata, která jsou zkomprimovaná. Pro komprimaci se používá deflation metoda (Zlib). Ve VEFramework lze použít pro dekompresi [tuto funkci](https://github.com/fyziktom/VirtualEconomyFramework/blob/47e72c1e6a4680a4725311048c83865af19fde9f/VirtualEconomyFramework/VEDriversLite.Common/FileHelpers.cs#L88) a tuto pro [kompresi](https://github.com/fyziktom/VirtualEconomyFramework/blob/47e72c1e6a4680a4725311048c83865af19fde9f/VirtualEconomyFramework/VEDriversLite.Common/FileHelpers.cs#L71). Výstupem dekomprese je pole bytů, takže pro zobrazení jako string je ještě potřeba převést pomocí ```Encoding.UTF8.GetString()``` funkce.

Například ve výše uvedené transakci bychom po rozparsování získali tyto data:

- Počet transfer insturkcí: 1
- Transfer 198 tokenů které patří k výstupu 0
- Uživatelská metadata: "{\"userData\":{\"meta\":[{\"NFT\":\"false\"},{\"Action\":\"Destroy of NFTs\"}]}}"

Test, který ověřuje tuto funkci je možné si prohlédnout [zde](https://github.com/fyziktom/VirtualEconomyFramework/blob/47e72c1e6a4680a4725311048c83865af19fde9f/VirtualEconomyFramework/VEFrameworkUnitTest/NFT/NTP1Tests.cs#L50).

## Issuance transakce

Při issuance/vytvoření zcela nových tokenů je princip následující:

Prvně je dobré poznamenat, že vstup nemůže mít nějaké tokeny, protože by se měly vytvářen nové. Nicméně třeba u Neblio sítě je definované, že pro vytvoření tokenů je potřeba mít vstup minimálně 10 NEBL, které se tou transakcí jakoby spálí a dojde namísto toho k vytvoření výstupu o hodnotě 0.0001 NEBL, který už v sobě nese vázané nově vytvořené tokeny. Hodnota 10 NEBL je nastavena v rámci kódu nodů, takže je to přenastavitelná hodnota podle jaké jsou požadavky na danou síť. 

U NTP1 protokolu následuje u tohoto typu transakce po typu transakce:
- 5 bytů, ve kterých je uložený symbol nově vytvořených tokenů, například "VENFT". K parsování dochází [zde](https://github.com/fyziktom/VirtualEconomyFramework/blob/47e72c1e6a4680a4725311048c83865af19fde9f/VirtualEconomyFramework/VEDriversLite/Neblio/NTP1ScriptHelpers.cs#L357). 
- Následuje [celkový počet tokenů](https://github.com/fyziktom/VirtualEconomyFramework/blob/47e72c1e6a4680a4725311048c83865af19fde9f/VirtualEconomyFramework/VEDriversLite/Neblio/NTP1ScriptHelpers.cs#L364).
- Poté proběhne parsování transfer instrukcí stejně jako u transfer transakce.
- Po nich následuje [parsování tzv. Issuance flag](https://github.com/fyziktom/VirtualEconomyFramework/blob/47e72c1e6a4680a4725311048c83865af19fde9f/VirtualEconomyFramework/VEDriversLite/Neblio/NTP1ScriptHelpers.cs#L402), který specifikuje ještě detailnější vlastonsti nových tokenů, jako je dělitelnost, apod.
- A poté již následují metadata k vytvoření tokenů. Například na Neblio síti mají specifický tvar (data jsou jako JSON) a definují například popis tokenů, ikonu, apod. To jsou však už nádstavbové "protokoly".

Test, který testuje tuto funkci si můžete projít [zde](https://github.com/fyziktom/VirtualEconomyFramework/blob/47e72c1e6a4680a4725311048c83865af19fde9f/VirtualEconomyFramework/VEFrameworkUnitTest/NFT/NTP1Tests.cs#L17).

## Burn transakce

V tuto chvíli není burn transakce zapracovaná a bude doplněna. Když jsem se díval do historie Neblio sítě, tak ji asi ani nikdo moc nepoužíval a spíše se použil princip, kdy ty tokeny byly přeposlány na "burn" adresu Neblio. Nicméně myslím, že bude vhodné ji v budoucnu přidat, protože při oficiální "burn" transakci si můžu zpět vrátit 0.0001 NEBL nicméně při burnu metodou přeposlání na burn adresu převedu těchto 0.0001 NEBL pryč a už je nikdy neuvidím. Protokolová verze burn transakce "zničí" totiž jen token a ne blockchain vstup/výstup jako takový.

## Závěrem

NTP1 protokol je celkem základní jednoduchý protokol. Jde celkem jednoduše rozšířit a ta nejsložitější část jako je zakódování BigIntegers, apod. jsou již funkce které je možné "recyklovat" i pro další rozšíření protokolu. Tento protokol je navíc nezávislý na konkrétním blockchainu. Co se týká Utxo protokol blockchainů, tak nevidím zatím důvod, proč by neměl fungovat na jakémkoliv z nich (samozřejmě metadata v rozsahu jen toho co dovolí jejich OP_RETURN, u Dogecoin je to třeba jen 83 byte a u Neblio 4kB). Věřím, že NTP1 může dobře posloužit i pro Account based blockchainy, protože ty mají v podstatě jeden vstup a vícero výstupů takže se dá protokol celkem dobře použít také na určení toho kolik tokenů má jít v rámci transakce na který "výstup", které by bylo svázano s pořadím adres příjemců. S tím že by třeba bylo vhodné ještě přidat další transfer instrukci a to je "zůstatek". Poté by měl protokol fungovat jako užitečná další vrstva i u account based blockchainů. 

Tento první článek o NTP1 protokolu se zaměřuje jen na vysvětlení protokolu jako takového ne na jeho praktické použití. To bude vysvětleno v dalších článcích a souvisí hodně s principem NFT. Toho jak vytvářet jednotkové tokeny, jak je opět spojit se skupinou tokenů, apod. Tyto konkrétní principy jsou použity v rámci VEFramework a prakticky si je můžete vyzkoušet například ve [VENFT Aplikaci](https://ve-nft.com). 


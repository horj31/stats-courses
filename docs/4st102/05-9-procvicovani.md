---
chapter: 5. Časové řady
---

# Procvičování ke kapitole 5

## Teoretické otázky

**T5.1** Čím se liší okamžiková a intervalová časová řada? Jak je od sebe poznáte? Zařaďte: denní uzavírací cena akcie, počet cestujících za měsíc, počet zaměstnanců k prvnímu dni měsíce, roční výdaje na vědu.

**T5.2** Kterým průměrem se shrnuje intervalová a kterým okamžiková řada? Proč mají v chronologickém průměru krajní hodnoty poloviční váhu?

**T5.3** Vysvětlete pojmy absolutní přírůstek, koeficient růstu, tempo růstu a relativní přírůstek. Jak spolu souvisejí?

**T5.4** Proč se průměrný koeficient růstu počítá geometrickým průměrem? Kolik koeficientů růstu vznikne z řady o $n$ hodnotách?

**T5.5** Vyjmenujte složky časové řady a u každé řekněte, co popisuje.

**T5.6** Čím se liší aditivní a multiplikativní model? Jak je rozlišíte z grafu a jak číselně?

**T5.7** K čemu slouží klouzavý průměr? Proč se u měsíční řady se sezónností volí délka 12?

**T5.8** Proč se klouzavý průměr sudé délky centruje? Proč na začátku a na konci řady hodnoty klouzavého průměru chybějí?

**T5.9** Co znamená sezónní index 1,24 a co index 0,83? Čemu se rovná průměr všech dvanácti sezónních indexů?

**T5.10** Na jakou otázku odpovídá sezónně očištěná hodnota? Jak se očišťuje v multiplikativním a jak v aditivním modelu? Je očištěná řada totéž co trend?

**T5.11** Proč mezi dvěma řadami s rostoucím trendem vychází vysoký korelační koeficient, i když spolu věcně nesouvisejí?

**T5.12** Proč průměr ani histogram cen akcie s rostoucím trendem nepopisují „typickou cenu“? S jakou veličinou se místo cen pracuje?

**T5.13** Chcete do jednoho spojnicového grafu zakreslit tři řady s velmi rozdílnou úrovní. Jaký problém vznikne a jak ho lze řešit?

## Příklady

### P5.1 Průměrný počet zaměstnanců

Firma měla k 1. lednu 120, k 1. únoru 126, k 1. březnu 130 a k 1. dubnu 124 zaměstnanců.

- **a)** Jde o řadu okamžikovou, nebo intervalovou?
- **b)** Spočítejte průměrný počet zaměstnanců v prvním čtvrtletí.
- **c)** Proč není správně průměr $(120 + 126 + 130 + 124)/4 = 125$?
- **d)** Jak by se počítal měsíční průměr, kdyby čísla znamenala počty nově přijatých zaměstnanců v lednu až dubnu?

### P5.2 Roční průměry cestujících

Průměrný měsíční počet cestujících letecké společnosti v jednotlivých letech (tis.):

| Rok | 1949 | 1950 | 1951 | 1952 | 1953 | 1954 | 1955 | 1956 | 1957 | 1958 | 1959 | 1960 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Průměr | 126,7 | 139,7 | 170,2 | 197,0 | 225,0 | 238,9 | 284,0 | 328,3 | 368,4 | 381,0 | 428,3 | 476,2 |

<small>Zdroj: datová sada AirPassengers; sešit k časovým řadám, list „cestujici_wideFormat“.</small>

- **a)** Pro rok 1950 spočítejte absolutní přírůstek, koeficient růstu, tempo růstu a relativní přírůstek.
- **b)** Spočítejte průměrný absolutní přírůstek za celé období.
- **c)** Spočítejte průměrný koeficient růstu. O kolik procent ročně počet cestujících průměrně rostl?
- **d)** Spolužák v bodě c) odmocňoval dvanáctou odmocninou, protože „hodnot je dvanáct“. Kde udělal chybu?
- **e)** První meziroční přírůstek je 13,0 tis., poslední 47,9 tis. Která z měr z bodů b) a c) popisuje vývoj řady lépe?

### P5.3 Dvě řady se sezónností

![Dva spojnicové grafy: měsíční počty cestujících 1949–1960 a měsíční průměrné teploty 2011–2020](obr-p5-3-dve-rady.png)

**Obrázek P5.3** Měsíční počet cestujících v letech 1949–1960 (A) a průměrná měsíční teplota v Praze-Klementinu v letech 2011–2020 (B). {#obr-p5-3}

- **a)** Popište řadu A: jak se vyvíjí dlouhodobě, co se v ní pravidelně opakuje a jak se mění velikost výkyvů.
- **b)** V roce 1949 letělo v červenci 148 tis. a v listopadu 104 tis. cestujících. V roce 1960 to bylo v červenci 622 tis. a v listopadu 390 tis. Pro oba roky spočítejte rozdíl a podíl červencové a listopadové hodnoty. Odpovídá řadě aditivní, nebo multiplikativní model?
- **c)** Odpovídá řadě B aditivní, nebo multiplikativní model? Zdůvodněte podle grafu.

### P5.4 Klouzavé průměry

![Původní řada cestujících a dva klouzavé průměry různé délky](obr-p5-4-klouzave-prumery.png)

**Obrázek P5.4** Měsíční počet cestujících a dva klouzavé průměry. {#obr-p5-4}

Prvních třináct hodnot řady (leden 1949 až leden 1950): 112, 118, 132, 129, 121, 135, 148, 148, 136, 119, 104, 118, 115.

- **a)** Jeden z průměrů v grafu je tříčlenný a druhý dvanáctičlenný centrovaný. Který je který a podle čeho jste to poznali?
- **b)** Spočítejte první hodnotu tříčlenného klouzavého průměru. Ke kterému měsíci patří?
- **c)** Prostý průměr hodnot leden–prosinec 1949 je 126,67 a průměr hodnot únor 1949–leden 1950 je 126,92. Spočítejte první hodnotu dvanáctičlenného centrovaného průměru. Ke kterému měsíci patří?
- **d)** Proč je pro odhad trendu této řady správná délka 12, a ne 3?
- **e)** Kolik hodnot dvanáctičlenného centrovaného průměru chybí na každém konci řady a proč?

### P5.5 Sezónní indexy

Sezónní indexy počtu cestujících (poměr měsíce k průměru svého roku, zprůměrovaný přes dvanáct let):

| Měsíc | led | úno | bře | dub | kvě | čvn | čvc | srp | zář | říj | lis | pro |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Index | 0,861 | 0,852 | 0,980 | 0,959 | 0,966 | 1,103 | 1,236 | 1,237 | 1,081 | 0,951 | 0,832 | 0,942 |

- **a)** Interpretujte index pro červenec a pro listopad.
- **b)** V roce 1960 letělo v červenci 622 tis. a v listopadu 390 tis. cestujících. Sezónně očistěte obě hodnoty.
- **c)** Před očištěním je rozdíl mezi oběma měsíci 232 tis. Jaký je po očištění? Co z toho plyne?
- **d)** Jak ověříte, že jsou indexy spočítané správně?

### P5.6 Očištění teplot

Průměrná měsíční teplota v Klementinu v letech 2011–2020 má celkový průměr 12,02 °C. Sezónní složka února je −9,03 °C a srpna +9,67 °C. V roce 2020 byla průměrná teplota v únoru 6,88 °C a v srpnu 22,08 °C.

- **a)** Sezónně očistěte obě hodnoty.
- **b)** Který z obou měsíců byl vzhledem k roční době teplejší?
- **c)** Proč se tady sezónní složka odečítá, zatímco u cestujících se sezónním indexem dělí?

### P5.7 Dvě řady, které spolu rostou

Roční výdaje USA na vědu, vesmír a techniku a roční počet sebevražd jedné sledované kategorie v USA v letech 1999–2009.

![Dva spojnicové grafy vývoje obou řad a bodový graf jejich vztahu](obr-p5-7-zdanliva-korelace.png)

**Obrázek P5.7** Vývoj obou řad v čase (A) a jejich bodový graf (B). {#obr-p5-7}

Korelační koeficient obou řad je 0,992. Korelace výdajů s letopočtem je 0,979 a korelace počtu sebevražd s letopočtem 0,990.

<small>Zdroj: tylervigen.com; sešit k časovým řadám, list „US_science_spending_suicides“.</small>

- **a)** Plyne z hodnoty 0,992, že jedna veličina ovlivňuje druhou?
- **b)** Co mají obě řady společného? Jak se tomuto jevu říká?
- **c)** K čemu v tomto příkladu slouží korelace každé řady s letopočtem?
- **d)** Korelace meziročních přírůstků obou řad je 0,76 při deseti pozorováních. Dokazuje to souvislost?

### P5.8 Teplota za 250 let

![Roční průměrná teplota v Klementinu 1775–2021 a její jedenáctiletý klouzavý průměr](obr-p5-8-klementinum-roky.png)

**Obrázek P5.8** Průměrná roční teplota v Praze-Klementinu, 1775–2021. {#obr-p5-8}

| Desetiletí | 1961–1970 | 1971–1980 | 1981–1990 | 1991–2000 | 2001–2010 | 2011–2020 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Průměrná teplota (°C) | 9,68 | 10,05 | 10,40 | 10,84 | 11,19 | 12,07 |
| Počet tropických dnů | 91 | 63 | 89 | 114 | 163 | 204 |

<small>Tropický den je den s maximální teplotou vzduchu 30 °C a vyšší.</small>

- **a)** Co ukazuje klouzavý průměr, co z ročních hodnot není vidět? Proč nezačíná rokem 1775 a nekončí rokem 2021?
- **b)** Spočítejte průměrný absolutní přírůstek teploty za desetiletí.
- **c)** Spočítejte průměrný koeficient růstu počtu tropických dnů mezi desetiletími.
- **d)** Proč u teploty ve stupních Celsia nemá smysl počítat koeficient růstu, a u počtu tropických dnů ano?

### P5.9 Tři investice na společném základu

Uzavírací ceny na začátku roku 2019 a na konci roku 2025 (USD):

| | Coca-Cola | NVIDIA | Bitcoin |
| :--- | ---: | ---: | ---: |
| 2. 1. 2019 | 37,12 | 3,37 | 3&nbsp;943 |
| 31. 12. 2025 | 68,58 | 186,06 | 87&nbsp;509 |

- **a)** Kolikrát každá cena za sledované období vzrostla?
- **b)** Řady přepočítáme tak, aby všechny začínaly na hodnotě 100. Jakou hodnotu bude mít každá řada na konci?
- **c)** Proč nejde vývoj tří investic porovnat podle absolutní změny ceny v dolarech?
- **d)** Cena akcie NVIDIA měla za celé období průměr 49,84 USD a medián 21,16 USD. Proč ani jedno číslo nepopisuje „typickou cenu“?

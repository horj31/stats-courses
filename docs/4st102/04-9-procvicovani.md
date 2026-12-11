---
chapter: 4. Závislost dvou proměnných
---

# Procvičování ke kapitole 4

Značení: $G$ je statistika $\chi^2$, $r_s$ Spearmanův koeficient $\rho$ a $P^2 = s_{\bar{x}}^2 / s^2$ poměr determinace ([kap. 3.5](/4st102/03-5-rozklad-rozptylu)).

## 4.1 Závislost kvalitativních proměnných: kontingenční tabulka

Otázky a příklady ke [kap. 4.1](/4st102/04-1-kontingencni-tabulka).

**T4.1** Na jakou otázku odpovídají řádková, sloupcová a celková procenta v kontingenční tabulce?

**T4.2** Míra nezaměstnanosti vzrostla ze 4 % na 5 %. Vyjádřete změnu v procentních bodech a v procentech a vysvětlete rozdíl.

**T4.3** Proč při srovnání skupin nestačí porovnat absolutní počty a je třeba počítat míry (podíly)?

**T4.4** (koeficienty kontingence) Co jsou očekávané četnosti v kontingenční tabulce? Co znamená Cramérovo $V = 0$ a $V = 1$? Určuje $V$ směr závislosti?

### P4.1 Doprava na výuku

Dvacet studentů uvedlo pohlaví a převažující způsob dopravy na výuku:

| | MHD | Autem | Celkem |
| :--- | ---: | ---: | ---: |
| Ženy | 8 | 2 | 10 |
| Muži | 4 | 6 | 10 |
| **Celkem** | **12** | **8** | **20** |

Rozhodněte o tvrzeních a) až c), zda z tabulky plynou, a řekněte, která procenta jste použili. Potom odpovězte na otázku d).

- **a)** „80 % žen jezdí MHD.“
- **b)** „Dvě třetiny cestujících MHD jsou ženy.“
- **c)** „Většina mužů jezdí MHD.“
- **d)** O kolik procentních bodů se liší podíl žen a mužů, kteří jezdí MHD? Kolikrát je u žen vyšší?

### P4.2 Pohlaví a vzdělání rodičů

Soubor 200 studentů:

| | ZŠ | SŠ | VŠ | Celkem |
| :--- | ---: | ---: | ---: | ---: |
| Ženy | 2 | 61 | 55 | 118 |
| Muži | 1 | 36 | 45 | 82 |
| **Celkem** | **3** | **97** | **100** | **200** |

- **a)** Kolik procent žen a kolik procent mužů má vysokoškolsky vzdělané rodiče?
- **b)** Kolik procent z těch, kdo mají vysokoškolsky vzdělané rodiče, tvoří ženy?
- **c)** Posuďte tvrzení: „Mezi těmi, kdo mají vysokoškolsky vzdělané rodiče, převažují ženy, takže ženy mají vysokoškolsky vzdělané rodiče častěji než muži.“
- **d)** Spolužák napsal: „Podíl je u mužů o 8,3 % vyšší.“ Opravte ho.

### P4.3 Titanic

Na palubě Titaniku bylo 2&nbsp;201 lidí.

| | Přežili | Nepřežili | Celkem |
| :--- | ---: | ---: | ---: |
| První třída | 203 | 122 | 325 |
| Druhá třída | 118 | 167 | 285 |
| Třetí třída | 178 | 528 | 706 |
| Posádka | 212 | 673 | 885 |
| **Celkem** | **711** | **1&nbsp;490** | **2&nbsp;201** |

| | Přežili | Nepřežili | Celkem |
| :--- | ---: | ---: | ---: |
| Muži | 367 | 1&nbsp;364 | 1&nbsp;731 |
| Ženy | 344 | 126 | 470 |

<small>Zdroj: British Board of Trade (1912); sešit cvičení 02, list „3e Kontingence“.</small>

- **a)** Spočítejte podíl přeživších v první třídě, ve třetí třídě a mezi členy posádky.
- **b)** Posuďte tvrzení: „Nejvíc přeživších bylo z posádky, posádka tedy dopadla nejlépe.“
- **c)** Spočítejte podíl přeživších u mužů a u žen. Rozdíl vyjádřete v procentních bodech i násobkem.
- **d)** Která z obou proměnných (třída, pohlaví) souvisela s přežitím silněji? Opřete se o rozdíly v podílech.

### P4.4 Síla závislosti v kontingenční tabulce (koeficienty kontingence)

Vzdělání rodičů a typ absolvované střední školy u 200 studentů:

| | Gymnázium | Obchodní akademie | Jiná SŠ | Celkem |
| :--- | ---: | ---: | ---: | ---: |
| ZŠ | 0 | 0 | 3 | 3 |
| SŠ | 26 | 39 | 32 | 97 |
| VŠ | 57 | 29 | 14 | 100 |
| **Celkem** | **83** | **68** | **49** | **200** |

- **a)** Spočítejte očekávanou četnost pro kombinaci „rodiče VŠ × gymnázium“ a porovnejte ji se skutečnou.
- **b)** Statistika $G$ pro tuto tabulku je 29,27. Spočítejte Cramérovo $V$.
- **c)** Pro Titanic ([příklad P4.3](#p4-3-titanic)) vyšlo $G = 190{,}4$ pro třídu × přežití a $G = 456{,}9$ pro pohlaví × přežití. Spočítejte obě Cramérova $V$ a rozhodněte, která závislost je silnější.
- **d)** Na co si dát u tabulky vzdělání rodičů pozor při interpretaci?

## 4.2 Závislost kvantitativních proměnných: kovariance a korelace

Otázky a příklady ke [kap. 4.2](/4st102/04-2-korelace).

**T4.5** Co říká znaménko kovariance? Proč se podle její velikosti nedá posoudit síla závislosti?

**T4.6** Co měří Pearsonův korelační koeficient a jakých hodnot nabývá? Co znamenají hodnoty 1, −1 a 0?

**T4.7** Proč se ke korelačnímu koeficientu vždy kreslí bodový graf?

**T4.8** Ve kterých situacích dáte Spearmanovu koeficientu přednost před Pearsonovým?

**T4.9** Co je souhlasná a nesouhlasná dvojice v Kendallově koeficientu? Jak vypadají dvě pořadí, pro která vyjde $\tau = 1$, a jak pro $\tau = -1$?

**T4.10** Dvě proměnné jsou silně korelované. Uveďte tři vysvětlení jiná než „první způsobuje druhou“.

**T4.11** Ke každé dvojici proměnných přiřaďte vhodnou míru závislosti:

- **a)** výška a hmotnost studentů,
- **b)** doba dojíždění a spokojenost se školou (1–5),
- **c)** pohlaví a způsob dopravy na výuku,
- **d)** měsíc v roce a průměrná denní teplota.

**T4.12** Typ střední školy je v datech zakódován čísly 1, 2 a 3. Proč s takovou proměnnou nemá smysl počítat Pearsonův korelační koeficient?

**T4.13** Rozhodněte, zda je tvrzení pravdivé, a zdůvodněte: „Korelační koeficient blízký nule znamená, že spolu proměnné nesouvisejí.“

### P4.5 Čtyři bodové grafy

Ve všech čtyřech souborech vychází stejný korelační koeficient $r_{xy} \approx 0{,}82$ a stejné průměry obou proměnných.

![Čtyři bodové grafy Anscombeho kvartetu označené I až IV](obr-p4-5-anscombe.png)

**Obrázek P4.5** Čtyři soubory se stejným korelačním koeficientem (Anscombeho kvartet). {#obr-p4-5}

- **a)** Ve kterém grafu korelační koeficient dobře shrnuje, co se v datech děje?
- **b)** Popište, co je špatně ve zbylých třech grafech.
- **c)** Co by se stalo s korelačním koeficientem v grafu III, kdybychom vyřadili odlehlý bod? A co v grafu IV po vyřazení bodu vpravo?
- **d)** Jaké pravidlo z toho plyne?

### P4.6 Země Evropské unie

Pro 27 zemí EU (Eurostat, rok 2024) vyšlo:

| Dvojice proměnných | Pearsonův $r_{xy}$ | Spearmanův $r_s$ |
| :--- | ---: | ---: |
| HDP na obyvatele × cenová hladina | 0,76 | – |
| HDP na obyvatele × naděje dožití | 0,50 | 0,67 |
| HDP na obyvatele × naděje dožití, bez Irska a Lucemburska | 0,64 | 0,64 |

Irsko a Lucembursko mají výrazně nejvyšší HDP na obyvatele.

- **a)** Interpretujte hodnotu 0,76.
- **b)** Proč u naděje dožití vyšel Spearmanův koeficient vyšší než Pearsonův?
- **c)** Proč vyřazení dvou zemí změnilo Pearsonův koeficient, a Spearmanův skoro ne?
- **d)** Posuďte titulek: „Vyšší HDP prodlužuje život.“

### P4.7 Studenti

Ze souboru 200 studentů:

| Dvojice proměnných | Pearsonův $r_{xy}$ | Spearmanův $r_s$ |
| :--- | ---: | ---: |
| výška × hmotnost | 0,65 | – |
| doba dojíždění × spokojenost se školou (1–5) | −0,57 | −0,54 |
| měsíční výdaje × spokojenost se školou (1–5) | 0,02 | – |

- **a)** Interpretujte každý ze tří výsledků (směr a síla závislosti).
- **b)** Který koeficient je pro dvojici doba dojíždění × spokojenost vhodnější a proč?
- **c)** Posuďte tvrzení: „Dlouhé dojíždění snižuje spokojenost se školou.“
- **d)** Je hodnota 0,02 neúspěch analýzy?

### P4.8 Šest pizzerií

Petr a Jana seřadili šest pizzerií od nejlepší (1) po nejhorší (6):

| Pizzerie | Petr | Jana |
| :--- | :---: | :---: |
| Pepina | 1 | 2 |
| Bella Vita | 2 | 1 |
| Al Forno | 3 | 3 |
| Quattro | 4 | 5 |
| La Strada | 5 | 4 |
| Mamma Mia | 6 | 6 |

- **a)** Kolik dvojic pizzerií lze sestavit?
- **b)** Určete počet souhlasných a nesouhlasných dvojic a spočítejte Kendallův koeficient $\tau$.
- **c)** Spočítejte Spearmanův koeficient $r_s$.
- **d)** Interpretujte výsledek. Co přesně říká hodnota $\tau$ o dvojicích pizzerií?

### P4.9 Od kovariance ke korelaci

Pro denní minimální a maximální teplotu v Klementinu (1961–2020) vyšla kovariance $s_{xy} = 61{,}45$ a směrodatné odchylky $s_x = 7{,}12$ °C (minimum) a $s_y = 9{,}22$ °C (maximum).

- **a)** Spočítejte Pearsonův korelační koeficient a interpretujte ho.
- **b)** Proč ze samotné hodnoty 61,45 nepoznáte, jak je závislost silná?
- **c)** Teploty převedeme na stupně Fahrenheita (násobení 1,8 a přičtení 32). Změní se kovariance? Změní se korelační koeficient?

### P4.10 Měsíc a teplota

Pro všechny dny let 1961–2020 vyšel korelační koeficient mezi číslem měsíce (1 až 12) a průměrnou denní teplotou $r_{xy} = 0{,}175$. Poměr determinace pro rozdělení dnů podle měsíce je $P^2 = 0{,}762$ ([příklad P3.18](/4st102/03-9-procvicovani#p3-18-rozklad-rozptylu-teplot)).

- **a)** Podle [obrázku P3.18](/4st102/03-9-procvicovani#obr-p3-18) vysvětlete, proč korelační koeficient vyšel tak nízký, přestože teplota na měsíci zjevně závisí.
- **b)** Která z obou měr je pro tuto dvojici proměnných vhodná a proč?

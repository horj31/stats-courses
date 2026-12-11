---
chapter: 1. Od nestrukturované informace ke strukturovaným datům
---

# Procvičování ke kapitole 1

## Teoretické otázky

**T1.1** Vysvětlete rozdíl mezi nestrukturovanými a strukturovanými daty. Na vlastním příkladu popište, jak z nestrukturované informace vznikne datová matice.

**T1.2** Co v datové matici představuje řádek, co sloupec a co buňka? Použijte pojmy statistická jednotka, proměnná (statistický znak) a hodnota.

**T1.3** Čím se liší netříděná, tříděná a agregovaná data? Která z nich umožňují pohled na jednotlivé statistické jednotky?

**T1.4** Vyjmenujte čtyři typy proměnných, se kterými v kurzu pracujeme, a ke každému uveďte příklad. Čím se liší nominální proměnná od ordinální a čím diskrétní od spojité?

**T1.5** Proč u ordinální proměnné nelze říct, o kolik je jedna hodnota větší než druhá? Proč tento problém nevzniká u diskrétní kvantitativní proměnné?

**T1.6** Rozhodněte, zda je tvrzení pravdivé, a případně ho opravte: „Proměnná, jejíž hodnoty jsou zapsané čísly, je vždy kvantitativní.“

**T1.7** Uveďte alespoň čtyři prohřešky proti správné datové tabulce a u každého vysvětlete, proč ztěžuje další zpracování.

## Příklady

### P1.1 Datová matice studentů

Výřez ze souboru 200 studentů prvního ročníku:

| ID | Pohlaví | Kraj bydliště | Vzdělání rodičů | Rok narození | Věk | Výška (cm) | Hmotnost (kg) | Počet sourozenců | Výdaje (Kč/měs.) | Spokojenost (1–5) |
| ---: | :--- | :--- | :---: | :---: | :---: | ---: | ---: | :---: | ---: | :---: |
| 1 | muž | Plzeňský kraj | SŠ | 2006 | 20 | 177 | 65 | 0 | 19&nbsp;400 | 2 |
| 2 | žena | Pardubický kraj | VŠ | 2007 | 19 | 161 | 69 | 2 | 8&nbsp;000 | 4 |
| 3 | žena | Plzeňský kraj | VŠ | 2007 | 19 | 169 | 65 | 1 | 6&nbsp;100 | 4 |
| 4 | žena | Hlavní město Praha | VŠ | 2006 | 20 | 174 | 66 | 2 | 7&nbsp;000 | 3 |
| 5 | muž | Jihočeský kraj | VŠ | 2004 | 22 | 181 | 71 | 2 | 8&nbsp;500 | 4 |
| 6 | žena | Plzeňský kraj | VŠ | 2007 | 19 | 159 | 62 | 3 | 12&nbsp;700 | 5 |

<small>Zdroj: datový soubor kurzu (syntetická data), list „Studenti“.</small>

- **a)** Co je statistickou jednotkou? Kolik proměnných tabulka obsahuje, nepočítáme-li ID?
- **b)** Určete typ každé proměnné.
- **c)** ID je zapsané číslem. Proč z něj nemá smysl počítat průměr?
- **d)** Rok narození a věk nesou tutéž informaci. U které z těchto dvou proměnných má smysl věta „je dvakrát větší“ a proč?

### P1.2 Špatná tabulka

Kolega vám poslal tento přehled:

| Student | Kraj | Výška/hmotnost | Výdaje |
| :--- | :--- | :--- | :--- |
| **ŽENY** | | | |
| student č. 2 | Pardubický | 161/69 | 8 tis. |
| student č. 4 | Praha | 174/66 | 7&nbsp;000 Kč |
| student č. 6 | plzeňský | 159/? | 12&nbsp;700 Kč |
| *Průměr ženy* | | | *9&nbsp;233 Kč* |
| **MUŽI** | | | |
| student č. 1 | Plzeňský kraj | 177/65 | 19&nbsp;400 Kč* |
| student č. 5 | JČ | 181/71 | 8&nbsp;500 |
| *Průměr muži* | | | *13&nbsp;950 Kč* |

<small>* včetně bydlení</small>

- **a)** Najděte alespoň šest prohřešků proti správné datové tabulce.
- **b)** Navrhněte záhlaví sloupců správné datové matice pro tato data a zapište do ní studenty č. 2 a č. 4.

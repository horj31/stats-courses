---
chapter: 5. Časové řady
---

# 5. Časové řady

Dosud jsme popisovali data, u nichž nezáleželo na pořadí pozorování. **Časová řada** je naproti tomu posloupnost hodnot jedné kvantitativní proměnné uspořádaná chronologicky, například měsíční počty nezaměstnaných nebo roční objem vývozu. Popisné statistiky z [kapitoly 3](/4st102/03-0-popis-jedne-promenne) shrnou řadu jako celek, neřeknou ale nic o jejím vývoji v čase. K tomu slouží metody popsané v této kapitole.

## Studijní materiál

Látku probranou na přednášce a cvičení pokrývá text:

- Martina Litschmannová: [Explorační analýza časových řad](https://homel.vsb.cz/~lit40/ZS/CasRady_uvod.pdf) (PDF, 9 stran). VŠB – Technická univerzita Ostrava. Převzato z publikace Horák, J. a kol.: *Průzkumová analýza dat se zaměřením na GIS statistiku*. Ostrava: VŠB – TU Ostrava, 2017.

Text obsahuje tato témata:

- **Základní pojmy** – intervalové a okamžikové řady, roční a krátkodobé řady, řady absolutních ukazatelů a odvozených charakteristik, očištění od kalendářních variací.
- **Grafické zobrazení** – spojnicový graf jedné a více časových řad, graf ročních hodnot sezónních řad.
- **Průměrování časových řad** – aritmetický průměr pro intervalové řady, prostý a vážený chronologický průměr pro okamžikové řady.
- **Míry dynamiky** – absolutní přírůstky, koeficienty růstu (včetně meziročních), relativní přírůstky a jejich průměry.
- **Dekompozice časových řad** – trend, sezónní, cyklická a náhodná složka, aditivní a multiplikativní model, vyrovnání klouzavými průměry a očištění od sezónních vlivů.

## Doplnění k textu

**Tempo růstu** je koeficient růstu vyjádřený v procentech; **relativní přírůstek** je koeficient růstu minus jedna.

Je-li sezónní výkyv stálý v jednotkách, je model aditivní a sezónní složka (v textu „sezónní faktor“) se od hodnoty odečítá. Je-li stálý v procentech, je model multiplikativní: **sezónní index** je průměrný podíl hodnoty období a průměru jeho roku (průměr indexů je 1) a hodnota se jím dělí. Očištěná řada stále obsahuje náhodnou složku, není to tedy trend.

U řady s trendem průměr ani histogram hodnot typickou úroveň nepopisují; popisné charakteristiky se počítají z přírůstků, u cen z relativních přírůstků (výnosností).

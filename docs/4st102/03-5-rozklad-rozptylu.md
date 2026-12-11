---
chapter: 3. Popis jedné proměnné
---

# 3.5 Rozklad rozptylu

Je-li soubor rozdělen do $k$ skupin (poboček, tříd, krajů), lze celkový rozptyl rozložit na dvě části: variabilitu **uvnitř** skupin a variabilitu **mezi** skupinami.

## Značení

Skupina $j = 1, \dots, k$ má rozsah $n_j$, průměr $\bar{x}_j$ a populační rozptyl $s_j^2$. Celkový rozsah je $n = \sum n_j$ a podíl skupiny $p_j = n_j / n$.

## Celkový průměr

$$\bar{x} = \frac{1}{n}\sum_{j=1}^{k} n_j\,\bar{x}_j = \sum_{j=1}^{k} p_j\,\bar{x}_j$$

Průměr celého souboru je vážený průměr skupinových průměrů s vahami $n_j$ (nebo podíly $p_j$).

## Vnitroskupinový rozptyl

$$\overline{s^2} = \frac{1}{n}\sum_{j=1}^{k} n_j\,s_j^2 = \sum_{j=1}^{k} p_j\,s_j^2$$

Vážený průměr rozptylů uvnitř jednotlivých skupin. Měří variabilitu, která by zůstala, i kdyby všechny skupiny měly stejný průměr.

## Meziskupinový rozptyl

$$s_{\bar{x}}^2 = \frac{1}{n}\sum_{j=1}^{k} n_j\,(\bar{x}_j - \bar{x})^2 = \sum_{j=1}^{k} p_j\,(\bar{x}_j - \bar{x})^2$$

Rozptyl skupinových průměrů kolem celkového průměru. Měří variabilitu, která vzniká jen tím, že se skupiny navzájem liší svou úrovní.

## Rozklad

$$s^2 = \overline{s^2} + s_{\bar{x}}^2$$

Celkový rozptyl je součtem vnitroskupinového a meziskupinového rozptylu. Rovnost platí přesně pro populační rozptyly (dělení $n$, resp. $n_j$); pro výběrové rozptyly s $n - 1$ ve jmenovateli platí jen přibližně.

Podíl

$$P^2 = \frac{s_{\bar{x}}^2}{s^2}$$

se nazývá **poměr determinace** a udává, jaká část celkové variability je vysvětlena příslušností ke skupině. Blíží-li se 0, skupiny se svou úrovní prakticky neliší; blíží-li se 1, variabilita uvnitř skupin je zanedbatelná proti rozdílům mezi nimi.

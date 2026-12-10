![Elrendezési vázlat két méretben](minta.png)

## Kártyák sorrendben

| Osztály | Címke | Cím | Szöveg |
|---|---|---|---|
| ut | Útvonal | Erdőspusztai kör | Homokos ösvények és árnyas pihenők egy félnapos túrán. |
| tav | Táv | 12 km | Kényelmes tempóban. |
| ido | Menetidő | 3 óra | A pihenőkkel együtt. |
| lista | Hátizsák | Mit vigyél? | Kulacs, esőkabát, térkép és egy kis harapnivaló. |
| pont | Találkozó | Kilátópont | Indulás szombaton 9 órakor. |
| jegy | Terepjegyzet | Homokos talaj | A nyílt szakaszokon kevés az árnyék. |

## Feladat

1. A címsor alá építsd fel a hat kártyát egy `div.racs` elemben, a táblázat sorrendjében. Használj `article` elemeket `kartya` és egyedi osztállyal. A címke legyen `p.cimke`, a cím `h2`, a leírás `p`.
2. Minden kártyához rendelj nevet a `grid-area` tulajdonsággal. A táblázat első oszlopában szereplő rövid neveket használhatod.
3. Készíts négy egyenlő oszlopot 16 px térközzel. Írd le a mintakép három sorát a `grid-template-areas` tulajdonsággal. Minden sorba négy nevet írj. Egy kártya nevét ismételd meg minden olyan cellában, amelyet el kell foglalnia.
4. 900 px-ig rajzold át az elrendezést két oszlopra a tabletes minta szerint. 600 px-ig minden kártya külön sorba kerüljön a táblázat sorrendjében. Minden nézethez állítsd be az oszlopszámot és a hozzá tartozó területeket.
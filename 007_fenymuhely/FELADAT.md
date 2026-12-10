Szerkeszd az index.html és a style.css fájlokat. A színeket és a tipográfiát az alap.css biztosítja. A mintán az elemek helyét és arányait figyeld.

![Elrendezési vázlat két méretben](minta.png)

## Kártyák sorrendben

| Osztály | Címke | Cím | Szöveg |
|---|---|---|---|
| foto | Műhelynap | Fényfestés | Egy sötét terem, egyetlen fényforrás és nyolc másodperc expozíció. |
| ido | Kezdés | 18.30 | Találkozó a stúdióban. |
| eszkoz | Felszerelés | Állvány | Hozz stabil támaszt a gépedhez. |
| otlet | Kísérlet | Fénycsíkok | Rajzold le a neved egy zseblámpával! |
| terem | Helyszín | B terem | Bejárat az udvar felől. |

## Feladat

1. A címsor alá készíts egy `div.racs` tárolót. Az alábbi öt kártyát a megadott sorrendben helyezd bele. Mindegyik `article` kapja meg a `kartya` osztályt és a táblázatban szereplő saját osztályát. A címke legyen `p.cimke`, a cím `h2`, a leírás `p`.
2. Kapcsold be a Gridet a szülőn. Hozz létre három egyenlő oszlopot 16 px térközzel. Figyeld meg, hová kerülnek a kártyák, amíg mindegyik egy cellát foglal.
3. A Fényfestés kártyán állítsd a `grid-column` és a `grid-row` értékét is `span 2`-re. Nézd meg, melyik két kártya került így egymás alá a jobb szélen.
4. A Fénycsíkok kártyával foglaltass el két oszlopot. A sorok minimális magassága legyen 100 px, hosszabb szövegnél nőhessenek.
5. 900 px-ig készíts két oszlopot. A Fényfestés az egész első sort töltse ki, a többi kártya egycellás legyen. 600 px-ig állíts mindent egy oszlopba. A többcellás elemeken az `auto` értékkel állíthatod vissza az automatikus elhelyezést.
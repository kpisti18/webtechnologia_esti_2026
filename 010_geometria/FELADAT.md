# 10. Geometriai kalkulátor · első JavaScript-óra

Nyisd meg az index.html fájlt a böngészőben és a szerkesztőben. A három kártya és a CSS készen áll. Az index.html-ben az azonosítókat, a script.js-ben a működést készítsd el. A böngésző konzolját az F12 billentyűvel nyithatod meg.

## 1. Adj nevet azoknak az elemeknek, amelyeket el akarsz érni!

Írd be az alábbi értékeket a megfelelő elemek id attribútumába. Egy azonosító egyszer szerepelhet az oldalon. Minden label for attribútumába írd be a hozzá tartozó input azonosítóját is.

| Kártya | Beviteli mező(k) | Gomb | Eredményt mutató output |
|---|---|---|---|
| Téglalap | tegla-a, tegla-b | tegla-gomb | tegla-eredmeny |
| Négyzet | negyzet-a | negyzet-gomb | negyzet-eredmeny |
| Kör | kor-r | kor-gomb | kor-eredmeny |

A téglalap barna próbakimenete a proba azonosítót kapja, a próbák számát tartalmazó span pedig a szamlalo azonosítót.

## 2. Közösen · Mi lesz az eredmény?

A script.js-ben keresd ki a két mezőt és a gombot. A mezőkre mutató hivatkozásokat elég egyszer eltárolni. Az értéküket kattintáskor olvasd ki, hogy a következő próbánál már az új számokkal dolgozz.

```js
const aMezo = document.getElementById("tegla-a");
const bMezo = document.getElementById("tegla-b");
const teglaGomb = document.getElementById("tegla-gomb");

teglaGomb.addEventListener("click", () => {
  const a = aMezo.value;
  const b = bMezo.value;
  console.log(a, typeof a);
  console.log(b, typeof b);
  console.log(a + b);
  console.log((a + b) * 2);
  console.log(a * b);
});
```

Hagyd a mezőkben a 3 és 4 értéket. **Kattintás előtt** írd le, szerinted mit mutat az utolsó három sor! Utána nyisd meg a konzolt. Melyik műveletnél született szöveg? Hol alakult újra számmá? Próbáld ki fordítva, 4 és 3 értékkel is. Megváltozhatna a valódi kerület az oldalak felcserélésétől?

Keresd ki a proba elemet is. A textContent tulajdonságával írd ki a kártyára a nyers összeget, a hibás kerületet és a szorzással kapott területet. Jelöld meg a hibás eredményt, hogy össze lehessen hasonlítani a javítással.

## 3. Javítsd meg a kerületet!

A kattintáskezelőben hozz létre két új const változót. A Number(a) és a Number(b) értékét külön-külön tárold el bennük, majd ezekkel számold ki a kerületet és a területet. A tegla-eredmeny elemben jelenítsd meg mindkettőt, cm és cm² egységgel. Miért késő már a Number(a + b) átalakítás?

## 4. Mikor const, mikor let, és miért kerüljük a var-t?

A const akkor jó választás, ha ugyanannak a változónak később sem adsz új értéket. Az aMezo végig ugyanarra az inputra mutat, miközben a felhasználó átírhatja a tartalmát.

A kattintáskezelő ELŐTT hozd létre a számlálót: `let probakSzama = 0;`. Minden sikeres téglalapszámítás után növeld eggyel, majd írd ki a szamlalo elembe. Mi történne, ha minden kattintás elején újra nulláznád?

Futtasd le ezt a rövid próbát a konzolban:

```js
(() => {
  var meret = 3;
  {
    var meret = 8;
  }
  console.log(meret);
})();
```

Tippeld meg az eredményt, majd futtasd le újra úgy, hogy **mindkét** var helyére let kerül. A var függvényhatókörű, ugyanabban a függvényben újra deklarálható. Így a belső blokkban könnyű véletlenül felülírni a külső értéket. A let és a const blokkhatókörű, a belső meret külön változó. A kalkulátorban const legyen az alapválasztás, az új értéket kapó számlálóhoz használj let-et.

## 5. Önállóan · Négyzet és kör

Mindkét gombhoz írj saját kattintáskezelőt. Kattintáskor olvasd ki a kapcsolódó mezőt, alakítsd számmá, és kizárólag az adott kártya eredményét frissítsd. A körnél a sugarat adjuk meg. Használd a Math.PI értékét, és csak kiíráskor kerekíts két tizedesre a toFixed(2) metódussal.

| Alakzat | Kerület | Terület |
|---|---|---|
| Téglalap | (a + b) · 2 | a · b |
| Négyzet | 4 · a | a · a |
| Kör | 2 · π · r | π · r² |

Minden kártyán csak pozitív mérettel számolj. Ha üres a mező vagy nem pozitív a méret, az előző eredmény helyére írj rövid útmutatást. Ilyenkor a próbaszámláló értéke maradjon meg.

## Önellenőrzés

| Bemenet | Helyes kerület | Helyes terület |
|---|---|---|
| Téglalap, 3 cm és 4 cm | 14 cm | 12 cm² |
| Téglalap, 10 cm és 2 cm | 24 cm | 20 cm² |
| Négyzet, 5 cm | 20 cm | 25 cm² |
| Kör, 3 cm sugár | 18,85 cm | 28,27 cm² |

A toFixed(2) a kiírt szövegben tizedespontot használ. Ellenőrizd azt is, hogy két egymást követő érvényes téglalapszámítás után a számláló 2-t mutat.

# Földrajzi fokhálózat gyakorlása 2.

Böngészőben futó, egyetlen HTML-fájlból álló gyakorlóprogram az égtájak, a földrajzi fokhálózat és a koordináták tanulásához – ez a verzió a **poláris sztereografikus vetületet** dolgozza fel: a Földet az Északi-sark irányából ábrázolja, a szélességi körök koncentrikus körökként, a hosszúsági körök sugárirányú vonalakként jelennek meg, 10°-os osztásban.

## Mit csinál a program?

A gyakorlás **három, egyre nehezedő szintből** áll, szintenként 10 feladattal:

1. **1. szint** – a térképen megjelölt piros pont koordinátáit kell kiválasztani 4 válaszlehetőség közül (2 keleti, 2 nyugati hosszúságú), az Északi-sark (90°) pontja nélkül.
2. **2. szint** – megfordul a feladat: megadott koordináták alapján kell rákattintani a térkép megfelelő pontjára, ez a szint már az Északi-sarkot (90°) is tartalmazhatja.
3. **3. szint** – ugyanaz, mint a 2. szint, de beállítható időkorláttal (5–60 másodperc/feladat, alapértelmezett 20 mp).

Minden szint végén megjelenik az elért pontszám. Ha a felhasználó **mind a három szintet hibátlanul (10/10)** teljesíti, és a 3. szinten **20 másodperces vagy rövidebb** időkorlátot választott, egy egyedi, névvel és választott háttérszínnel (8 szín közül) ellátott, letölthető **igazolás-képet** kap.

## Hogyan működik? (technikai háttér)

- Kliensoldali, önmagában is működő HTML+CSS+JS fájl, nincs szükség szerverre vagy külső könyvtárra.
- A poláris sztereografikus vetület és az igazolás-kép is közvetlenül HTML canvas elemre rajzolódik: a szélesség a középponttól való távolságot, a hosszúság a körüli szöget határozza meg.
- A koordináták véletlenszerűen generálódnak (10°-onkénti osztásban), ismétlődés-elkerüléssel egy szinten belül.

---

Készítette: Havassy András

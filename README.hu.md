[English](README.md) · **Magyar**

# AWK-beadandó

Egyetemi beadandóként írt rövid AWK-szkriptek gyűjteménye. A tároló 2017. július 1-jén került fel referenciamásolatként. A kurzus neve és az egyetem nem szerepel a tárolóban.

## A feladat

Minden számozott mappa egy feladatot tartalmaz: egy AWK-szkriptet és – ahol kellett – a tesztadatokat, amelyeken futott. A mappák száma a kurzus feladatlistájának sorszáma. A megjegyzések és a kimenetek magyar nyelvűek.

## Tartalom

| Mappa | Szkript | Mit csinál |
| :-- | :-- | :-- |
| `67/` | `aktktalktfeb.awk` | Lefuttatja az `ls -lR` parancsot, és kiírja azokat a könyvtárakat, amelyeknél a hónap oszlopa `febr` (magyar locale-ban február). A tesztmappák `touch -a -m -t` paranccsal készültek. |
| `71/` | `lslminmaxatlag.awk` | Az `ls -l` kimenetéből kiírja a legkisebb és a legnagyobb fájlt a nevével, majd egy átlagos méretet. Az `a.txt` … `h.txt` tesztfájlok. |
| `72/` | `forditva.awk` | Az `ls -l` kimenetét a `lista` nevű fájlba menti, majd a páratlan sorokat változatlanul, a páros sorokat a `rev` paranccsal megfordítva írja ki. A `szerver.txt` egy mintakimenet. |
| `74/` | `gyakorisag.awk` | Kiírja a fájl nevét, majd a bemenet leggyakoribb sorát és annak előfordulási számát. |
| `80/` | `osszesteli.awk` | Beolvassa az `otos.csv` fájlt (pontosvesszővel tagolt ötöslottó-eredmények), és kiírja azoknak a húzásoknak az évét, hetét és dátumát, amelyeken volt telitalálat. |
| `91/` | `csvbolhtmltablazat.awk` | Vesszővel tagolt fájlt (`adat.csv`: tőzsdei rövidítések és cégnevek) HTML-táblázattá alakít. Az `adat.html` és a `szerver.html` mintakimenetek. |

## Technológia

- AWK (`#!/usr/bin/awk -f`), AWK-ból hívott shellparancsokkal (`ls`, `rev`).
- Egyes szkriptek magyar locale-os `ls`-kimenetet várnak (például `febr` hónapnév).

## Futtatás

```sh
awk -f 74/gyakorisag.awk 74/adat.txt
awk -f 80/osszesteli.awk 80/otos.csv
awk -f 91/csvbolhtmltablazat.awk 91/adat.csv > table.html
ls -l | awk -f 71/lslminmaxatlag.awk
(cd 72 && awk -f forditva.awk)   # a 72/ mappában létrehozza a "lista" fájlt
(cd 67 && awk -f aktktalktfeb.awk)
```

## Állapot

Archivált beadandó. Referenciának megőrizve, nem karbantartott.

## Licenc

Licencfájl nincs mellékelve. Minden jog fenntartva.

## Szerző

Bozsik Armand Viktor

# CAFF Parser

## Általános

A parser C++ nyelven lett implementálva és egy .lib-et generál. Egy külső könyvtárat alkalmazva (SWIG) ebből a .lib-ből elkészíti az ehhez tartozó Wrapper dll-t. Az Api az így elkészített dll-t fogja használni. A C# alapú Api kódba berakja még a legenerált Caff_parser_Wrapper.cs-t, ami a dll-lel komunikál. Így az unmanaged objektumokból managed objektumok lesznek.

A fordítása Visual Studion keresztül működik (.proj).

## Használat

A C# kódban létre kell hozni egy Parser példányt. Tőle lehet lekérni a parseCaff(<elérésiútvonal>/<caff-név>.caff) függvényt, ami visszaad egy Caff példányt. Ehhez tartozó függvények:

* getAnimationNumber() - hány Ciff objektumból áll
* getCaffAnimation(int animationIndex) - Ciff objektum, az index ismeretében
* getYear() - létrehozás éve
* getMonth() - létrehozás hónapja
* getDay() - létrehozás napja
* getHour() - létrehozás órája
* getMinute() - létrehozás perce
* getCreator() - aki létrehozta a fájlt

Ciff objektumhoz tartozó függvények:

* getWidth() - kép szélessége
* getHeight() - kép magassága
* getCaption() - kép felirata
* getTags() - kép tagjei
* getDuration() - kép mutatási ideje
* getPixelAt(int x, int y) - kép pixelének lekérése

## Biztonsági megfontolások

Egy CAFF fájl feltöltésénél figyelni kell arra, hogy a támadó átírhatja a különböző bináris adatokat a fájlban. Ezeket a támadásokat próbáltuk a lehető legjobban kivédeni. Ha a fájl szerkezetében, vagy adataiban valami hiba van, abban a pillanatban exception-t dob a parser, így megakadályozva a fájl további beolvasását. Ezekre figyeltünk:

* érvénytelen kiterjesztés
* nem lehet megnyitni a fájlt
* nem lehet bezárni a fájlt
* több mint egy CAFF header blokk
* több mint egy CAFF credit blokk
* érvénytelen fájlméret
* érvénytelen adat méret
* érvénytelen CAFF magic
* érvénytelen CIFF magic
* érvénytelen blokk ID
* érvénytelen blokk sorrend
* érvénytelen header méret
* érvénytelen felirat, nincs vége karakter
* érvénytelen tags, érvénytelen vége karakter
* érvénytelen év (1970-9999)
* érvénytelen hónap
* érvénytelen nap
* érvénytelen óra
* érvénytelen perc
* érvénytelen dátum

## Működés


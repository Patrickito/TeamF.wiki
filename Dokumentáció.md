# CAFF Parser

# Általános

A parser C++ nyelven lett implementálva és egy .libe-et generál. Egy külső könyvtárat alkalmazva (SWIG) ebből a .lib-ből elkészíti az ehhez tartozó Wrapper dll-t. Az Api az így elkészített dll-t fogja használni. A C# alapú Api kódba berakja még a legenerált Caff_parser_Wrapper.cs-t, ami a dll-lel komunikál. Így az unmanaged objektumokból managed objektumok lesznek.

A fordítása Visual Studion keresztül működik (.proj).

# Használat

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


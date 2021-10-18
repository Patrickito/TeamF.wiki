# Tervezési fázis

## Funkcionális követelmények
A feladat egy webalkalmazás elkészítése, amely képes speciális fájlformátumú fájlok (CIFF,CAFF) kezelésére. Az alkalmazás két típusú felhasználóval rendelkezhet, ezek az alap felhasználó illetve az adminisztrációs jogkörrel rendelkezők(továbbiakban admin felhasználó. Előbbiek képesek a már feltöltött fájlokat böngészni, fájlokat letölteni feltölteni, illetve a fájlokhoz különböző hozzászólásokat elhelyezni. Az admin felhasználók képesek az előbbi említett funkciókon kívül más adminisztratív feladatokkal kapcsolatos funkciók használatára, ilyen például fájlok törlése, illetve a felhasználói adatok módosítása és törlése.
* A felhasználó a rendszerben található képeket megtekintheti
* A felhasználó a már feltöltött képekhez képes kommenteket írni.
* A felhasználó regisztrálhat majd regisztráció után beléphet a felületre.
* A felhasználó képes új CAFF fájlokat feltölteni, már meglévőket letölteni illetve adatok alapján fájlokat keresni.
* A rendszer rendelkezik adminisztratív jogkörrel rendelkező felhasználóval, aki a rendszerszintű információkhoz is képes hozzáférni és módosítani azokat.
## Use Case modellek:
![Alapfelhasználó use case diagramja](https://github.com/Patrickito/TeamF/blob/main/Pictures/BaseUserUseCase.png)
![Adminisztrátor use case diagrammja](https://github.com/Patrickito/TeamF/blob/main/Pictures/AdminUseCase.png)

## Biztonsági követelmények és célok

## Threat assessment

A threat assessment két nagyobb elemből áll össze: assetek azonosítása és assetekre leselkedő veszélyek (threat) azonosítása. Az assetek azonosításához iteratívan kell elemeznünk a rendszer use case-eit, figyelembe véve a biztonsági követelményeket. A veszélyek megállapításához a STRIDE keretrendszer nyújt segítséget.

### Assetek megállapítása

Fizikai assetek: Maga a hardver, ahol a CAFF fájlokat, valamint a felhasználói adatokat tároljuk. Ezen fut a webszerver is.
Emberi assetek: felhasználó, admin felhasználó
Logikai assetek: CAFF fájlok és felhasználói adatok

Az asseteket összefoglaló adatfolyam diagram, piros szaggatott vonal jelöli azokat a határokat, ahol bizalmi kérdések merülnek fel:

![Adminisztrátor use case diagrammja](https://github.com/Patrickito/TeamF/blob/main/Pictures/dataflow.png)

### Támadó modell kidolgozása

Lehetséges támadások:
1. Felhasználó által elvégzet olyan műveletek, amikhez csak az adminnak van jogosultsága:
* Saját vagy máshoz tartozó CAFF fájlok törlése.
* Saját vagy máshoz tartozó személyes fájlok módosítása.
* Belép más felhasználó fiókjába és megtekinti másnak a személyes adatait.
2. Egyéb:
* Felhasználó megtámadja az adatbázist és/vagy a webszervert, hogy megakadályozza a rendes működését.
* Felhasználó hozzáférést szerez a rendszerhez és megpróbálja elérhetetlenné tenni mások számára.



## Biztonsági mechanizmusok

A szolgáltatásokhoz csak bejelentkezett felhasználók férhetnek hozzá, a bejelentkezés felhasználónév és jelszó megadásával történik. Amennyiben a megadott név és jelszó érvényes, a felhasználó egy JWT tokent kap, amelyből kiolvasható a felhasználó neve és jogköre. A tokennek lejárati ideje van, ezért abban az esetben, ha egy támadó szert tesz egy érvényes tokenre, nem tud korlátlan ideig hozzáférni a rendszerhez a nevében. A felhasználóknak két jogköre van, a normál felhasználó és az adminisztrátor. Egy adminisztrátornak teljes rálátása van a rendszerre, lehetősége van más felhasználók adatait, vagy a tárolt képeket módosítani.

A felhasználó hitelesítése a hívott művelet végrehajtásának első lépése, amennyiben ez nem sikeres, a hívás végrehajtása félbeszakad és az API a megfelelő HTTP státusz kódú válasszal jelzi a hiba okát. A bejelentkezéshez szükséges jelszavak adatbázisban vannak tárolva, titkosított formában, ezért ha egy illetéktelen személy betekintést nyer az adatbázisba, a jelszavak nem kompromitálódnak. Az API végpontok jogosultsági köröknek megfelelően védve vannak, ezért a felhasználók csak azokat a funkciókat használhatják, amelyekhez valóban joguk van.

## Architektúra

A rendszer kliens-szerver architektúra szerint épül fel. A kliens egy ASP.NET Core keretrendszerben készült webes alkalmazás, a felhasználók ennek segítségével vehetik igénybe a rendszer szolgáltatásait. A backendet egy szintén ASP.NET Core alapú web API jelenti, ennek feladata az adatokhoz való hozzáférés biztosítása, valamint a jogosultságkezeléssel kapcsolatos feladatok intézése. Az authentikációhoz és authorizációhoz szükséges adatok egy SQL Server adatbázisban foglalnak helyet, a tárolt képek, pedig egy erre a célra kijelölt adattároló komponensben helyezekednek el. A képek feldolgozását egy C++ -ban írt parser komponens végzi.

A backend szolgáltatásai REST API-n keresztül érhetők el. Annak érdekében, hogy az adatátvitel biztonságosan történjen, a frontend és backend közti kommunikáció HTTPS protokollal történik. A biztonságos kommunikáció miatt, a felhasználókat nem fenyegeti az a veszély, hogy egy man in the middle típusú támadásból kifolyólag bizalmas adatai (pl authorizációs token) illetéktelen személyekhez kerüljenek.
![Component Diagram](https://github.com/Patrickito/TeamF/blob/main/Pictures/component_diagram.jpg)

## Viselkedés diagramok
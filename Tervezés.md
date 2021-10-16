# Tervezési fázis

## Thread modelling

## Biztonsági követelménylista

## Funkcionális követelmények:
A feladat egy webalkalmazás elkészítése, amely képes speciális fájlformátumú fájlok (CIFF,CAFF) kezelésére. Az alkalmazás két típusú felhasználóval rendelkezhet, ezek az alap felhasználó illetve az adminisztrációs jogkörrel rendelkezők(továbbiakban admin felhasználó. Előbbiek képesek a már feltöltött fájlokat böngészni, fájlokat letölteni feltölteni, illetve a fájlokhoz különböző hozzászólásokat elhelyezni. Az admin felhasználók képesek az előbbi említett funkciókon kívül más adminisztratív feladatokkal kapcsolatos funkciók használatára, ilyen például fájlok törlése, illetve a felhasználói adatok módosítása és törlése.
* A felhasználó a rendszerben található képeket megtekintheti
* A felhasználó a már feltöltött képekhez képes kommenteket írni.
* A felhasználó regisztrálhat majd regisztráció után beléphet a felületre.
* A felhasználó képes új CAFF fájlokat feltölteni, már meglévőket letölteni illetve adatok alapján fájlokat keresni.
* A rendszer rendelkezik adminisztratív jogkörrel rendelkező felhasználóval, aki a rendszerszintű információkhoz is képes hozzáférni és módosítani azokat.

## Architektúra

A rendszer kliens-szerver architektúra szerint épül fel. A kliens egy ASP.NET Core keretrendszerben készült webes alkalmazás, a felhasználók ennek segítségével vehetik igénybe a rendszer szolgáltatásait. A backendet egy szintén ASP.NET Core alapú web API jelenti, ennek feladata az adatokhoz való hozzáférés biztosítása, valamint a jogosultságkezeléssel kapcsolatos feladatok intézése. Az authentikációhoz és authorizációhoz szükséges adatok egy SQL Server adatbázisban foglalnak helyet, a tárolt képek, pedig egy erre a célra kijelölt adattároló komponensben helyezekednek el. A képek feldolgozását egy C++ -ban írt parser komponens végzi.

A backend szolgáltatásai REST API-n keresztül érhetők el. Annak érdekében, hogy az adatátvitel biztonságosan történjen, a frontend és backend közti kommunikáció HTTPS protokollal történik. A biztonságos kommunikáció miatt, a felhasználókat nem fenyegeti az a veszély, hogy egy man in the middle típusú támadásból kifolyólag bizalmas adatai (pl authorizációs token) illetéktelen személyekhez kerüljenek.
![Component Diagram](https://github.com/Patrickito/TeamF/blob/main/Pictures/component_diagram.jpg)
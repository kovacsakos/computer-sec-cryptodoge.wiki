## Backend

### Környezet

A backend ASP.NET Core Web API, a .NET 5 fejlesztéshez Visual Studio 2019-et használtunk.
Az adatbázis MS SQL, fejlesztéshez az MS SQL Server Express LocalDb funkcióját használtunk, amely kezeléséhez a Microsoft SQL Server Management Studio program segítségét vettük igénybe. A teszteléshez In Memory adatbázist használtunk.

### Adatbázis elérés
Az adatbázist C# kódból Entity Framework Core segítségével érjük el. Nem használunk hagyományos SQL query-ket csak LINQ-t az EF-n keresztül. Ezzel a módszerrel az SQL injection támadások elkerülhetők. Az séma kezelésére EF Code First megoldást használunk, azaz az a C# kódon végzett módosításokból migrációs SQL scriptet generálunk és frissítjük az adatbázist, ha szükséges.

### Logolás
A backend oldali logoláshoz az NLog könyvtárat használtuk. Alapvetően fájlba és konzolra logolunk, kivétel esetén minden fontos részletet naplózunk.

### Felhasználókezelés, authentikáció, authorizáció
A felhasználókezelésre a Microsoft.AspNetCore.Identity könyvtárat használjuk. A felhasználó tárolása, jelszavak hashelése a beépített osztálykönyvtárak segítségével történik. A frontend a backend felé JWT segítségével azonosítja a felhasználót és az authorizáció is a benne szereplő role alapján történik.

### Tesztelés
A teszteléshez az NUnit keretrendszert használunk. Külön tesztesetek vannak a projektekhez. A DAL.UnitTests és a BLL.UnitTests, valamint a ParserService.UnitTests projektek a szolgáltatásokhoz (adatlekérés és üzleti logika) tartalmaznak Unit teszteket. A Server.Tests projektbe integrációs tesztek kerültek.

![Sikeres tesztek](https://github.com/kovacsakos/computer-sec-cryptodoge/blob/main/docs/images/backend_tests.png)

## Frontend
Az alkalmazás kliens részét az Angular keretrendszer segítségével készítettük el. A felületen megjelenő vezérlőkhöz, ikonokhoz a PrimeNG könyvtárat használtuk fel. Az API hívásokat automatikusan generált Service osztályokon keresztül végezzük. A generáláshoz az OpenApiTool eszközt használjuk. (Ez alól a CAFF letöltés végpont kivétel, mert az eszköz nem jól generálja).

### Frontend futtatása

Az Angular alkalmazás az _src/frontend/cryptodoge-spa_ mappában található, a következő műveleteket ott kell végrehajtani:
* _npm install_
* Indítsuk el az API-t, hogy szerver publikálja az endpointokat a swagger.json-ben. Ez kell ahhoz, hogy első indításkor az Angular service-k generálódjanak
* Első indításkor _npm start -- --port 4500_ paranccsal indítható az Angular app. Az _npm start_ előtt fut le a generátor parancs, automatikusan, amely létrehozza a _generated/client_ mappát.
* Ha az API nem módosult, akkor további indításhoz már elég az _ng serve --port 4500_ parancs, ekkor a generátor nem fut le. Természetesen az előző pontban említett módon bármikor újragenerálhatóak a service-k. (Például az API változása esetén)


### Felépítés
Minden, a felületen megtalálható oldalhoz külön Angular komponens használtunk. Ezek forráskódja az _src/app/components_ könyvtárban található. Az Openapi által generált állományok az _generated/client_ könyvtárban kaptak helyet.

#### Regisztráció
A felhasználó az alábbi felületen regisztrálhat, a követelményekben leírt módon a form Google Captcha-val védett.

![Regisztációs felület](https://github.com/kovacsakos/computer-sec-cryptodoge/blob/main/docs/images/register.png)

#### Belépés
A belépéshez is szükséges a captcha kitöltése, továbbá 5 sikertelen bejelentkezés után a felhasználó 5 percre kitiltásra kerül.

![Belépés](https://github.com/kovacsakos/computer-sec-cryptodoge/blob/main/docs/images/login.png)

#### Főoldal
A főoldalon jelennek meg a feltöltött CAFF fájlok, amik a tartalmuk szerint animálódnak. A felhasználó kereshet tagek és caption alapján, illetve letöltheti az adott CAFF fájlt. Minden fájlhoz részletes nézet is elérhető a _Details_ gombra kattintva.

![CAFF főoldal](https://github.com/kovacsakos/computer-sec-cryptodoge/blob/main/docs/images/caff_home.png)

#### CAFF részletes nézet

A részletes nézeten láthatóak a CAFF fájl alapadatai, és a hozzá tartozó kommentek is.

![CAFF részletes nézet](https://github.com/kovacsakos/computer-sec-cryptodoge/blob/main/docs/images/caff_detail.png)

#### Admin funkciók

Az adminisztrátor jogkörrel rendelkező felhasználóknak lehetőség van a főoldalon a CAFF listában elemeket törölni, továbbá egy adott CAFF-hoz tartozó részletes nézeten kommentet szerkeszteni, szükség esetén törölni.

![CAFF törlése](https://github.com/kovacsakos/computer-sec-cryptodoge/blob/main/docs/images/admin_caff_delete.png)

![Komment szerkesztése és törlése](https://github.com/kovacsakos/computer-sec-cryptodoge/blob/main/docs/images/admin_comment_edit_delet.png)

## Parser

### Fordítás
A forráskód fordításához szükségesek a forrásfájlok, illetve a makefile. A g++ fordító szükséges a fordításhoz.
A dll fordításához a platform függvényében a következő paracsokat kell kiadni:
* windows: a make dll-windows
* linuxon: a make dll

Végrehajtható fordításhoz a következő parancsokat kell kiadni az egyes platformokon:
* windows: make exe-windows
* linux: make exe
	
### Használat
A parsert dinamikusan csatolt könyvtárként kell importálni az adott technológiához megfelelő módszerrel,
majd meghívni az importCaffAsJsonFromString metódust, amely natív karaktertömböt ad majd vissza, és paraméterül
várja a feldolgozandó bájttömböt, illetve annak hosszát. A visszaadott tömböt fel kell szabadítani az alkalmazás megfelelő freeNativeMem függvényével.
A visszaadott karaktertömb JSON formátumban tartalmazza a beolvasott fájlt.
	
### Architektúra
A program a CaffImport namespace-ben található függvényekkel, és osztályokkal olvassa be a paraméterül kapott bájttömböt. Az alkalmazás
először átolvassa a kapott tömböt egy belső STL tárolóba, majd iterátorok segítségével beolvassa egy belső formátumba, a CAFF fájl
struktúrájának megfelelően, miután JSON-ná alakítja, és visszatér azzal.

### Fuzzing
A parsert AFL fuzzerrel teszteltük:

![fuzzing results](https://github.com/kovacsakos/computer-sec-cryptodoge/blob/main/docs/images/fuzzing_final.PNG)

A fuzzolás során több hibát is kaptunk, azonban ezeket javítottuk miután a std::ifstream helyett az alkalmazás indulásakor már a parser beolvassa a teljes, paraméterben megadott méretű bemenetet egy STL tárolóba, majd iterátorok segítségével dolgozza azt fel.

### Memory leak vizsgálat

A memóriaszivárgás vizsgálatára valgrindet használtunk, amely nem talált memóriaszivárgást:

![valgrind results](https://github.com/kovacsakos/computer-sec-cryptodoge/blob/main/docs/images/valgrind.png)

## CI rendszer

A CI rendszert GitHub Action jobok segítségével valósítottuk meg, ezeknek a yaml leírói a _.github/workflows_ mappában találhatóak. A statikus kód analízishez a SonarCloud-ot vettük igénybe. A különböző komponensekhez tartozó Sonar linkek az alábbiak:
* [API](https://sonarcloud.io/project/overview?id=kovacsakos_computer-sec-cryptodoge_caff_api)
* [Frontend](https://sonarcloud.io/project/overview?id=kovacsakos_computer-sec-cryptodoge_caff_spa)
* [Parser](https://sonarcloud.io/project/overview?id=kovacsakos_computer-sec-cryptodoge_caff_parser)

Ezek az ellenőrzések minden pull request mergelése előtt, majd a merge után is lefutnak a main branchen. A main branch védett, oda csak csapattársak által elfogadott kód mergelhető.
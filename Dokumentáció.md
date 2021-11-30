## Backend

### Környezet

A backend ASP.NET Core web API, a .net 5 A fejlesztéshez Visual Studio 2019-et használunk.
Az adatbázis MS SQL, fejlesztéshez MS SQL Server Express LocalDb funkcióját használtunk, amely kezeléséhez a Microsoft SQL Server Management Studio program segítségét vettük igénybe. A teszteléshez In Memory adatbázist használtunk.

### Adatbázis elérés
Az adatbázist C# kódból Entity Framework Core segítségével érjünk el. Nem használunk hagyományos SQL query-ket csak LINQ-t az EF-n keresztül. Ezzel a módszerrel az SQL injection támadások elkerülhetők. Az séma kezelésére EF Code First megoldást használunk, azaz az a C# kódon végzett módosításokból migrációs SQL scriptet generálunk és frissítjük az adatbázist, ha szükséges.

### Logolás
A backend oldali logoláshoz az NLog könyvtárat használtuk. Alapvetően fájlba és konzolra logolunk, kivétel esetén minden fontos részletet naplózunk.
Felhasználókezelés, authentikáció, authorizáció
A felhasználókezelésre a Microsoft.AspNetCore.Identity könyvtárat használjuk a felhasználó tárolása, jelszavak hashelése a beépített osztálykönyvtárak segítségével történik. A frontend a backend felé JWT segítségével azonosítja a felhasználót és az authorizáció is a benne szereplő role alapján történik.

### Tesztelés
A teszteléshez az NUnit keretrendszert használunk. Külön tesztesetek vannak a projektekhez. A DAL.UnitTests és a BLL.UnitTests, valamint a ParserService.UnitTests projektek a szolgáltatások (adatlekérés és üzleti logika) tartalmaznak Unit teszteket. A Server.Tests projektbe integrációs tesztek kerültek.

## Frontend
Az alkalmazás kliens részét az Angular keretrendszer segítségével készítettük el. A felületen megjelenő vezérlőkhöz, ikonokhoz a Primeng könyvtárat használtuk fel. Az API hívásokat automatikusan generált Service osztályokon keresztül végezzük. A generáláshoz az OpenApiTool eszközt használjuk. (Ez alól a CAFF letöltés végpont kivétel, mert az eszköz nem jól generálja).

### Felépítés
Minden, a felületen megtalálható oldalhoz külön Angular komponens használtunk. Ezek forráskódja az _src/app/components_ könyvtárban található. Az Openapi által generált állományok az _generated/client_ könyvtárban kaptak helyet.

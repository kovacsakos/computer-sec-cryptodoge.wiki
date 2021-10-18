# Architektúra tervek
## Követelmények
### Use Case-ek
A rendszer működését tekintve a következő követelmények kerültek meghatározásra.
Funkcionalitás:
* felhasználóknak kell tudni regisztrálni (e-mail, kellően bonyolult jelszó, felhasználónév + captcha) és belépni (5-szöri sikertelen belépés esetén a felhasználó kitiltásara kerül adott időre) 
* felhasználóknak kell tudni CAFF fájlt feltölteni, letölteni, keresni (keresés Tagek és Caption alapján) 
* felhasználóknak kell tudni CAFF fájlhoz megjegyzést hozzáfűzni 
* a rendszerben legyen adminisztrátor felhasználó, aki tud adatokat módosítani, törölni (megjegyzést törölni, szerkeszteni, fájlt törölni) 

Szerver oldali funkciókövetelmények 
* CAFF feldolgozási képesség 
* teljesítménymegfontolásokból C++ nyelven fogjuk implementálni 
* a CAFF fájlból egy előnézet generálása a webshopban megjelenítéshez 

Kliens oldali követelmények 
* webes Angular klienst készítünk az alkalmazáshoz 

### Use Case diagramok
A rendszer use case-eit felhasználva két use case diagramot lehet konstruálni. Egy mutatja a felhasználók use case-eit, illetve a másik mutatja az adminok use case-eit. Ezek a következő ábrákon láthatóak:

![](https://github.com/kovacsakos/computer-sec-cryptodoge/blob/main/docs/diagrams/useCases/AdminUseCases.svg)
![](https://github.com/kovacsakos/computer-sec-cryptodoge/blob/main/docs/diagrams/useCases/UserUseCases.svg)

## Biztonsági követelmények
A use case-ek elemzéséből fel lehet vázolni a rendszer adatfolyam diagramját, hogy jobban tudjuk a rendszertervet a biztonsági követelmények szempontjából elemezni. A diagram a következő:
![](https://github.com/kovacsakos/computer-sec-cryptodoge/blob/main/docs/diagrams/dataFlow/dataFlow.png)
Az adatfolyam diagram felvázolása után, a STRIDE keretrendszert felhasználva tudunk biztonsági kockázatokat meghatározni. A keretrendszer szerint a következő kockázatok kerültek meghatározásra:
1. Spoofing
    * Támadó felhasználót személyesít meg
    * Támadó adminisztrátort személyesít meg
2.  Tampering
    * Támadó MIM attackot alkalmaz, amikor a felhasználó szerverre tölt fel fájlt, ezzel módosítva az eredeti fájl tartalmát, potenciálisan kártékony szoftvert juttatva annak a felhasználónak az eszközére, amely letölti a fájlt, vagy kártékony szoftvert juttatva a webszerverre. 
3. Repudiation
    * Az adminisztrátor kitöröl egy fájlt, naplózás nélkül
    * Sorozatos sikertelen belépési kísérletek nem kerülnek naplózásra, emiatt nem tudjuk kizárni a felhasználót (adott időre)
    * Az admimisztrátor a teljes hozzáférési jogával visszaélve olyan műveletet hajt végre, amely nem felel meg a rendszer általános szabályzatának
4. Information Leakage
    * Felhasználók e-mail címei kiszivárognak
5. Elevation of privilige
    * Egy felhasználó kihasználja azt, hogy az alkalmazásban van natív komponens, és memória korrupció alapú támadást hajt végre, ezzel megpróbálva adminisztrátori jogokat szerezni, vagy egy új, általa meghatározott jelszóval rendelkező admin fiókot létrehozni.

A biztonsági követelményeket tekintve a következőek kerültek meghatározásra:
1. Bizalmasság (confidentiality)
    * A felhasználók személyes adatait (email cím) csak az adott felhasználók és az admin felhasználók láthassák.
2. Integritás (integrity)
    * Csak az admin felhasználók módosíthatnak vagy törölhetnek kommentet és feltöltött fájlt.
A felhasználók csak CAFF formátumú fájlt tudnak feltölteni.
3. Elérhetőség (availability)
    * A rendszer felhasználói és adminjai bármikor a jogosultságainak megfelelő tevékenységeket végezhetnek, a rendszer működése közben.
4. Autentikáció (authentication)
    * A felhasználók és adminok csak bejelentkezés után használhatják a rendszert.
    * A felhasználói fiókok a regisztráció során jönnek létre. Az admin felhasználók előre definiáltak.
5. Autorizáció (authorization)
    * Az adatok módosítása és törlése adminisztrátori szerepkörhöz kötött tevékenységek. Minden más tevékenység elérhető bejelentkezés után.
6. Auditálás (auditing)

    A felhasználók és adminok tevékenységét naplózni kell:
    * Bejelentkezési próbálkozások
    * Sikeres bejelentkezés
    * Kitiltások
    * Regisztráció
    * Adatműveletek

A biztonsági követelményekből lehet származtatni biztonsági mechanizmusokat:
* Autentikációs megchanizmus: A rendszer összes felhasználójának be kell jelentkeznie ahhoz, hogy műveleteket hajthasson végre. A webböngészőn keresztüli elérést tekintve a rendszer jelszó alapú autentikációt valósít meg.
*  A rendszerben kétféle szerepkör létezik, amelyek meghatározzák azt, hogy mire jogosultak. Az autorizációs mechanizmusnak ellenőriznie kell, hogy az adott felhasználónak milyen akciókhoz van jogosultsága
*  A felhasználók, és a rendszer közti kommunikációt biztonságos kommunikációs csatornán kell megvalósítani, amely ellenálló a különféle spoofing és tampering támadásoknak
*  Az adminisztrátorok elszámoltathatósága végett, minden felhasználó/adminisztrátor minden műveletét naplózni kell
*  A felhasználók és a rendszer közti adatátvitelt titkosítani kell, illetve a felhasználók jelszavait hashelve és sózva kell tárolni, illetve a jelszavak tartalmára is megkötéseket adunk meg: legalább 8 karakter hosszú, illetve tartalmaznia kell kis- és nagybetűt is
*  A natív komponenst úgy kell fordítani, hogy a control flow integritás ellenőrzést belefordítsa a fordító, illetve minél inkább törekedni kell arra, hogy a stack helyett a heap-re allokálódjon a legtöbb változó

## Komponens diagram

A rendszer komponenseit az alábbi ábra szemlélteti.

![](https://github.com/kovacsakos/computer-sec-cryptodoge/blob/main/docs/diagrams/component/CAFF%20port%C3%A1l.svg)

A rendszer által nyújtott interfészek a következzők:
* **Regisztráció**: Ezen az interfészen keresztül bárki regisztrálhat a portálra, a regisztrációt követően felhasználó jogosultságokkal fog rendelkezni.
* **Bejelentkezés**: Ezen az interfészen keresztül lehet belépni a rendszerbe, mind az adminisztrátoroknak és felhasználóknak.
* **CAFF feltöltés**: A felhasználók és adminisztrátorok is ezt az interfész használva tudnak új CAFF fájl feltölteni.
* **CAFF letöltés**: A felhasználók és adminisztrátorok is ezt az interfész használva tudnak új CAFF fájl letölteni.
* **CAFF keresés**: A felhasználók és adminisztrátorok is ezt az interfész használva tudnak a CAFF fájlok között keresni (például tagek alapján).
* **CAFF törlése**: Az adminisztrátorok ezt az interfész használva tudnak a CAFF fájlt törölni. 
* **CAFF fájlhoz megjegyzés írása**: A felhasználók és az adminisztrátorok ezt az interfész használva tudnak adott CAFF fájlhoz megjegyzést fűzni.
* **Megjegyzés módosítása**: Az adminisztrátorok ezt az interfész használva tudnak megjegyzést módosítani.
* **Megjegyzés törlése**: Az adminisztrátorok ezt az interfész használva tudnak megjegyzést törölni.

A felhasználói és személyes adatokat a felhasználói adatbázisban tároljuk. Az adatok kezeléséhez egy különálló logikai komponenst fogunk megvalósítani. A  CAFF fájlokhoz tartozó adatok (tagek, commentek...) tárolása és kezelése ugyanilyen séma szerint lesz implementálva. A CAFF kezelő komponensnek ismernie kell a felhasználó szerepköreit, mert csak ennek tudatában dönthet arról, hogy mely műveletek engedélyezettek az adott felhasználó számára. A szerepköröket a Felhasználói adatkezelőtől kérdezheti le egy interfészen keresztül. Mindkét komponens naplózza is az általa végzett tevékenységeket. A biztonsági követelményeket a diagramon UMLsec segítségével tüntettük fel.

## A rendszer viselkedése

A viselkedés bemutatásához minden use-case-hez külön szekvencia diagramot készítettünk.

![](https://raw.githubusercontent.com/kovacsakos/computer-sec-cryptodoge/main/docs/diagrams/sequence/Regisztr%C3%A1ci%C3%B3.svg)

![](https://raw.githubusercontent.com/kovacsakos/computer-sec-cryptodoge/main/docs/diagrams/sequence/Bel%C3%A9p%C3%A9s.svg)

![](https://raw.githubusercontent.com/kovacsakos/computer-sec-cryptodoge/main/docs/diagrams/sequence/CAFF%20felt%C3%B6lt%C3%A9s.svg)

![](https://raw.githubusercontent.com/kovacsakos/computer-sec-cryptodoge/main/docs/diagrams/sequence/CAFF%20let%C3%B6lt%C3%A9s.svg)

![](https://raw.githubusercontent.com/kovacsakos/computer-sec-cryptodoge/main/docs/diagrams/sequence/CAFF%20keres%C3%A9s.svg)

![](https://raw.githubusercontent.com/kovacsakos/computer-sec-cryptodoge/main/docs/diagrams/sequence/CAFF%20t%C3%B6rl%C3%A9se.svg)

![](https://raw.githubusercontent.com/kovacsakos/computer-sec-cryptodoge/main/docs/diagrams/sequence/CAFF%20megjegyz%C3%A9s%20%C3%ADr%C3%A1sa.svg)

![](https://raw.githubusercontent.com/kovacsakos/computer-sec-cryptodoge/main/docs/diagrams/sequence/Megjegyz%C3%A9s%20m%C3%B3dos%C3%ADt%C3%A1sa.svg)

![](https://raw.githubusercontent.com/kovacsakos/computer-sec-cryptodoge/main/docs/diagrams/sequence/Megjegyz%C3%A9s%20t%C3%B6rl%C3%A9se.svg)

# Tesztelési tervek

## Funkcionalitás
Funkcionális követelményeknek való megfelelést programunk Unit és Integrációs tesztek megvalósításával fogja biztosítani.

Törekszünk a legnagyobb elérhető kódlefedettségre, így biztosítva a minőséget. Illetve a manuális tesztelés is részét fogja képezni az ellenőrzésnek.

## Biztonság
A programunk biztonságát statikus és dinamikus analízist megvalósító eszközök segítségével fogjuk biztosítani. A natív komponensen, a frontenden és a backend rendszerünkön egyaránt futtatni fogjuk a SonarCloud-ot, melyet a CI rendszerbe is integráltunk. Így minden commit után a SonarCloud leellenőrzi a frissen felkerült kódot, biztonsági szempontból is hasznos tanácsokat nyújtva, biztosítva a megfelelő kódminőségét. A natív komponensben [Valgrind](https://www.valgrind.org/)-ot fogunk használni a memóriakezelés ellenőrzésére, és [AFL](https://github.com/google/AFL)-t fuzzolásra.

A biztonság megvalósításához követni fogjuk a különböző keretrendszerek által ajánlott eljárásokat. A frontendet megvalósító Angular keretrendszer és a backendet megvalósító .NET keretrendszer is rendelkezik Security Guideline-okkal. Ezeket követve törekszünk az alkalmazásunk biztonsági szintjének növelésére.
* Angular Security: [https://angular.io/guide/security](https://angular.io/guide/security)
* Microsoft Secure Coding Guidelines: [https://docs.microsoft.com/en-us/dotnet/standard/security/secure-coding-guidelines](https://docs.microsoft.com/en-us/dotnet/standard/security/secure-coding-guidelines)

# Architektúra tervek
## Use Case-ek
### Követelmények: 
A rendszer működését tekintve a következő követelmények kerültek meghatározásra.
Funkcionalitás:
* felhasználóknak kell tudni regisztrálni (email, jelszó (password policy...), felhasználónév+captcha) és belépni (5ször elrontja kitiltja adott időre) 
* felhasználóknak kell tudni CAFF fájlt feltölteni, letölteni, keresni (keresés Tagek és Caption alapján) 
* felhasználóknak kell tudni CAFF fájlhoz megjegyzést hozzáfűzni 
* a rendszerben legyen adminisztrátor felhasználó, aki tud adatokat módosítani, törölni (megjegyzést törölni, szerkeszteni, fájlt törölni) 

Szerver oldali funkciókövetelmények 
* CAFF feldolgozási képesség 
* teljesítménymegfontolásokból C/C++ nyelven kell implementálni 
* feladat: a CAFF fájlból egy előnézet generálása a webshopban megjelenítéshez 

Kliens oldali követelmények 
* vagy egy webes vagy iOS vagy Android implementáció 

## Use Case diagramok
A rendszer use case-eit felhasználva két use case diagramot lehet konstruálni. Egy mutatja a felhasználók use case-eit, illetve a másik mutatja az adminok use case-eit. Ezek a következő ábrákon láthatóak:

![](https://github.com/kovacsakos/computer-sec-cryptodoge/blob/main/docs/diagrams/useCases/AdminUseCases.svg)
![](https://github.com/kovacsakos/computer-sec-cryptodoge/blob/main/docs/diagrams/useCases/UserUseCases.svg)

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

# Architektúra tervek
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
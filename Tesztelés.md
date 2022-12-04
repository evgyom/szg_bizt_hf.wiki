A tervezési fázisban elkészített tesztelési tervet az itt leírt módon valósítottuk meg.
_(Mivel az eredeti tervtől eltérően a felhasználói felület nem Android, hanem Flask alapon valósult meg, az eredeti tervben az Androidra vonatkozó részeket nem szemléltetjük.)_

# Funkcionális tesztelés

## Python backend tesztelése

A backendet egy `pytest` alapú megoldással teszteltük. Háromféle kiinulási állapotot készítettünk:

* Nincs bejelentkezve felhasználó
* "Normál" felhasználó jelentkezett be
* Admin felhasználó jelentkezett be

Az egyes teszteseteknél vizsgáltuk, hogy az egyes route-ok a felhasználótípusnak megfelelő működést váltják-e ki.

## A rendszer manuális tesztelése

# Biztonsági tesztelés

## Code Review

## Google Python Style Guide konvenciók követése

_A PyCharm IDE beépített style guide ellenőrző eszközének használata._ <- Gondolom

## Statikus analízis

### C Parser

### Python backend

## Dinamikus tesztelés

### American Fuzzy Lop tool

?

### Zed Attack Proxy pentest tool (ZAP)

Tesztelést végeztünk a ZAP eszközzel is. Ez kezdetben egy magas és három közepes szintű riasztást adott.
[kép ide (zap_initial.png)]
A problémák elhárításával a riasztási szint szerinti sorrendben haladtunk. Elsődleges volt az _external redirect_ probléma megoldása, mely azt jelzi, hogy egy támadó készíthet olyan linket, mely segítségével a felhasználó a támadó által kívánt weboldalra terelhető. Például ha valaki a "https://127.0.0.1:5000/login?next=http%3A%2F%2Fgoogle.com" hivatkozásra kattint (és még nincs bejelentkezve), akkor bejelentkezés után nem a CAFF Store felületén, hanem a Google-n találja magát. Ez a támadás a ZAP eszköz szerint használható például phising típusú támadásokra.




A tervezési fázisban elkészített tesztelési tervet az itt leírt módon valósítottuk meg.
_(Mivel az eredeti tervtől eltérően a felhasználói felület nem Android, hanem Flask alapon valósult meg, az eredeti tervben az Androidra vonatkozó részeket nem szemléltetjük.)_

# Unit tesztek, funkcionális tesztelés

## C Parser

### Unit tesztek

Az alább vázlatosan leírt unit tesztek mind sikeresen futottak. A /tests mappában található a részletes definíció.

* reader függvényekre
    * contents ok
    * eof reached
    * null file pointer
    * null pointer buffers
    * buffer size check
* process_header function
    * contents
    * null file pointer
    * eof reached
    * correct frame id
    * CAFF magic 
    * frame size matches header size and == 20
* process_credits function
    * contents
    * null file pointer
    * eof reached
    * correct frame id
    * non-ascii creator name
    * error with creator name buffer size
* process_ciff_frame function
    * content
* parse function
    * content
    * több num_anim a header-ben, mint amennyi valójában van -> CAFF_FORMAT_ERROR
    * kisebb num_anim a hedear-ben -> CAFF_UNDEFINED_SECTION
    * más paraméter
        * creator_len
        * caff_header_size
        * ciff_header_size
        * width, height (azonos szorzattal)
        * new_line in tags
    * only header

## Python backend tesztelése

A backendet egy `pytest` alapú megoldással teszteltük. Háromféle kiinulási állapotot készítettünk:

* Nincs bejelentkezve felhasználó
* "Normál" felhasználó jelentkezett be
* Admin felhasználó jelentkezett be

Az egyes teszteseteknél vizsgáltuk, hogy az egyes route-ok a felhasználótípusnak megfelelő működést váltják-e ki.

Minden felhasználótípusra (be nem jelentkezett, "normál" felhasználó, admin) vannak teszteink, melyek vizsgálják, hogy az adott felhasználó csak a typusa szerinti helyeket éri el, illetve, hogy működik mindenkinek a ki- és bejelentkezés is.

## A rendszer manuális tesztelése

A rendszer manuális tesztelése közben súlyos hibákkal nem találkoztunk, inkább csak kényelmetlen helyzetekkel. Az egyik, hogy az _About_ oldalra bár van link, az üres, a másik pedig, hogy  a CAFF-ok keresése csak egész névre történik (tehát ha van egy CAFF1234 nevű CAFF a boltban és mi "1234"-re keresünk, azt nem fogja megtalálni).

# Biztonsági tesztelés

## Code Review

A fejlesztés közben figyelemmel kísértük a csapattársaink által feltöltött kódot. Amennyiben vagy mi vagy az általunk használt IDE észrevett valamit, ami szembe ment a kódolási konvenciókkal, azt jeleztük és / vagy javítottuk

## Google Python Style Guide konvenciók követése

A PyCharm IDE beépített style guide ellenőrző eszközét használtuk.

## Statikus analízis

### C Parser

A kiválasztott cppcheck nevű eszköz segítségével néhány tipikus hibát észre tudtunk venni a c kódban (file pointer felszabadításának hiánya pl.). A megtalált hibák könnyen javíthatók voltak. A legutolsó report nem tartalmaz hibát, amit érdemes lenne bemutatni.

### Python backend

Ezesetben is a PyCharm IDE beépített funkcióit használtuk.

## Dinamikus tesztelés

### American Fuzzy Lop tool (C Parser)

Az AFL fuzzerrel több iterációban végeztünk fuzzolást és bugfixelést. Bemenetnek egy majdnem egész CIFF-et tartalmazó, 1 MB méretűre vágott CAFF fájl szolgált (1 MB az engedélyezett maximális). A fuzzolást az `afl_start.sh ` script indítja, ami definiálja a fordítást is. A konkrét, hibát adó bemenetek az `afl_test/past_crashes` mappában találhatók. A fájl nagy mérete miatt, és a CIFF lezáratlansága miatt azonban ez a teszt nem teljes értékű. 

Az alábbi táblázat mutatja az egyes iterációk részleteit. Az első két iteráció részletei hiányosak. 

| Idő     | Total execs | uniq. crashes | cycles done | total paths | komment |
|---      |---          |---            |---          |     ---     |   ---   |
| 30 perc | ~ 1 M       | 6             |             |             | signed változó túcsordult és a buffer méret ellenőrzés elbukott. javítva. | 
| 15 perc | ~ 500 k     | 4             |             |             | unsigned változóból kivonás. túlcsordult. javítva. |
| 15 perc | 607 k       | 0             | 0           | 93          | itt minden rendben | 

### Zed Attack Proxy pentest tool (ZAP)

Tesztelést végeztünk a ZAP eszközzel is. Ez kezdetben egy magas és három közepes szintű riasztást adott.

![Kezdeti állapot ZAP-ben](https://github.com/evgyom/szg_bizt_hf/blob/caffstore/figures/zap_initial.png)

A problémák elhárításával a riasztási szint szerinti sorrendben haladtunk. Elsődleges volt az _external redirect_ probléma megoldása, mely azt jelzi, hogy egy támadó készíthet olyan linket, mely segítségével a felhasználó a támadó által kívánt weboldalra terelhető. Például ha valaki a "https://127.0.0.1:5000/login?next=http%3A%2F%2Fgoogle.com" hivatkozásra kattint (és még nincs bejelentkezve), akkor bejelentkezés után nem a CAFF Store felületén, hanem a Google-n találja magát. Ez a támadás a ZAP eszköz szerint használható például phising típusú támadásokra.
Ezen túl a sztring forma hibát is kisavítottuk, így a módosításaink után a ZAP-ben kapott riasztások száma és legnagyobb súlyossága lecsökkent, mint az az alábbi ábrán látható.

![Az ZAP kimenete a módosítások után](https://github.com/evgyom/szg_bizt_hf/blob/caffstore/figures/zap_after.png)


# Felhasznált technológiák

A webalkalmazásunkat a Flask webes framework segítségével valósítottuk meg. Ez egy microframework a Python nyelvhez, mely egy igen egyszerűn használható backend komponenst, valaminnt egy Jinja2 nevű template engine-t, amellyel HTML template alapú felhasználói interfészt hozhatunk létre. Ebben az alkalmazásban is ez a megoldás került felhasználásra, azaz a „frontend” szerver oldalon „renderelt” HTML valamint a Bootstrap CSS-framework használatával épül fel.  A feladat jellegéből adódóan szükség volt valamilyen adatbázis megoldásra, erre a feladatra, egy egyszerű SQlite adatbázist használtunk az SQLAlchemy Pythonos ORM megoldáson kereszül. Ennek segítségével Pythonos osztályok formájában definiálhatjuk az adatbázisunk sémáit, valamint kapcsolatait, majd a használni kívánt adatbázis motort megadva ezek létrehozásra is kerülnek. Az adatbázist ezután Python objektumok, valamint tagfüggvények segítségével érhetjük el. Ez a megoldás azért előnyös, mivel így a háttérben működő adatbázis lényegében a kód módosítása nélkül szinte tetszőlegesen megadható. (Megjegyzendő, hogy ez a megoldás a működési elvéből adódóan „immunis” az SQL injection típusú támadásokra) A beviteli mezők kezelését a WTForms library használatával végeztük, ezzel igen könnyen validálhatjuk az adott szempontok szerint a felhasználói bemeneteket. A belépést, valamint a session kezelést pedig a Flask-Login könyvtár használatával implementáltuk. A felhasználói jogosultságok kezelelése a feladat egyszerűsége miatt külső könyvtárak használata nélkül, egy megfelelő adatbázis tábla segítségével került megvalósításra.

# Funkcionalitás

## Regisztráció:
Lehetőség van felhasználónév, e-mail cím, valamint jelszó megadásával regisztrálni. Ekkor az felhasználónév, valamint e-mail cím egyedisége ellenőrzésre kerül, valamint a jelszó hossza és összetétele is validálásra kerül. Amennyiben ez sikeres, úgy a felhasználó rögzítésre kerül az adatbázisban. A jelszó bcrypt algoritmussal hashelve (és saltolva) kerül eltárolásra.

## Bejelentkezés:
A beírt username és jelszó hash ellenőrzése ellenőrzésre kerül (bcrypt megfelelő függvényét használva), ezután Flask-Login-al megtörténik a bejelentkezés.

## Felhasználói adatok megváltoztatása:
Amennyiben a bejelentkezett felhasználó „User” jogosultságokkal rendelkezik, úgy a regisztrációhoz hasonló módon lehetősége van az adatainak (username, e-mail, password) változtatására, valamint fiókja törlésére. Ez ellenőrzésre kerül, hogy valóban a saját adatait próbálja módosítani a felhasználó.\
Amennyiben a bejelentkezett felhasználó „Admin” jogosultságokkal rendelkezik, úgy bármely másik felhasználó adatait, valamint „Admin” státuszát és egyenlegét módosítani tudja. Emellett lehetősége van bármelyik felhasználót törölni a rendszerből. 
Amikor egy felhasználó törlésre kerül, az összes CAFF fájlja, valamint kommentjei is törlődnek.

## CAFF feltöltés:
A bejelentkezett felhasználó vagy admin fel tud tölteni a CAFFStore-ba CAFF-ot. Meg tudja adni a fájl nevét, árát és fel tudja tölteni magát a fájlt. A beírt árat validálja az oldal, hogy ne lehessen negatív árat megadni. A natív parser segítségével ellenőrizzük, hogy a fájl helyes és biztonságos. Ha ez teljesül, akkor a fájl bekerül az adatbázisba a beírt adatokkal.

## CAFF vásárlás:
A bejelentkezett felhasználó vagy admin meg tudja venni a feltöltött CAFF-okat, ha van elég pénze rá. Ez azt jelenti, hogy le tudja tölteni a kért CAFF fájlt, amiért cserébe levonódik az egyenlegéről a CAFF-hoz tartozó ár.

## CAFF böngészés:
A bejelentkezett felhasználó vagy admin tud a home oldalon böngészni a feltöltött CAFF fájlok között. Látható a fájlokról a preview gif, valamint néhány adat.

## CAFF keresés cím alapján
Lehetősége van a bejelentkezett felhasználónak vagy adminnak keresni név alapján a feltöltött CAFF fájlok között.

## CAFF részletes nézet:
A feltöltött CAFF-oknak van részletes nézet oldala, ahol megtalálható róluk a preview git, valamint az összes adatuk és a hozzájuk írt kommentek. Ezt az oldalt csak bejelentkezett felhasználók vagy adminok tudják megnyitni, valamint ők tudnak új kommentet írni hozzá, ami bekerül az adatbázisba.

## CAFF szerkesztés:
A bejelentkezett felhasználó tudja szerkeszteni a saját maga által feltöltött CAFF-okat: Módosíthatja a címet és az árat.\
A bejelentkezett admin tudja szerkeszteni az összes felhasználó által feltöltött CAFF-okat: Módosíthatja a címet és az árat. 
  
## CAFF törlés:
A bejelentkezett felhasználó tudja törölni a saját maga által feltöltött CAFF-okat.\
A bejelentkezett admin tudja törölni az összes felhasználó által feltöltött CAFF-okat.

## User törlés:
A bejelentkezett felhasználó tudja törölni a saját account-ját.\
A bejelentkezett admin tudja törölni az összes felhasználó account-ját.

## User készítés:
A bejelentkezett admin tud új felhasználói account-ot létrehozni, ehhez beállítani a felhasználónevet, e-mail címet, jelszót és egyenleget.

# Deployment és használat:

A git repo „pullolása”, valamint a szükséges függőségek (requirements.txt) telepítése után az „init_db.py” fájlt futtatva incializálhatjuk a rendszer adatbázisát. Ez létrehozza az „Admin” valamint „User” jogosultságokat, valamint létrehoz egy admin felhasználót a következő adatokkal: username:admin, email:admin, password:admin. Ezután az „app.py”-t futtatva Pythonban elindíthatjuk debug WSGI szerveren az alkalmazást (default: localhost:5000), így  elérhetjük a rendszert, a default admin fiók segítségével (melynek adatait ajánlott lokális hálózaton indítva a rendszert megváltoztatni) tetszőlegesen sok további „User” és „Admin” felhasználót hozzáadhatunk. Amennyiben production környezetben kívánjuk installálni a rendszert, a „prod.py” fájlt futtatva a „waitress” WSGI szerveren futtathtjuk a rendszert. megjegyzendő, hogy ez alapból nem nyújt TLS szolgáltatást, így valamilyen „klasszikus” webszerver mögé deployolva, „reverse proxy” elrendezésben célszerű az alklamazást hostolni.
Az alkalmazás Windows operációs rendszerre lett fejlesztve, így a használatához Windowsos környezet erősen ajánlott.


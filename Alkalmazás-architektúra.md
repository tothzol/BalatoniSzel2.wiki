Balatoni Szél alkalmazás-architektúra.

# Modulok
A szoftver kliens-szerver architektúrájú, moduláris alkalmazás. A kliens és a szerver SOAP protokollon kommunikál.

Főbb moduljai:
* balatoniszel-api: a kliens és szerver közötti kommunikációs felületet leíró osztályokat tartalmazza. 
* balatoniszel-server: szerveralkalmazás, amely elérhetővé teszi a rendszer üzleti funkcionalitását SOAP protokollon
* balatoniszel-client: webalkalmazás, amely SOAP protokollon keresztül kapcsolódik a szerverhez, és webes felületet biztosít a felhasználóknak
* balatoniszel-core: a rendszer üzleti logikáját tartalmazó rendszermag.

# A rendszer alapvető működése.
A rendszer kérés/válasz alapon működik, a kliensalkalmazások felől érkező kérésekeket szolgálja ki. 
Egy kérés kiszolgálása az alábbi alapvető lépéseket tartalmazza:
1. SOAP kérés befogadása, paraméterek átalakítása a rendszer számára értelmezhető módon
1. Üzleti objektum előhívása a tárolóból
1. Üzleti metódus végrehajtása
1. Üzleti objektumok módosításainak eltárolása
1. SOAP válasz előállítása

Az üzleti objektumokat objektumtárban tároljuk, a kérések kiszolgálása során innen hívjuk elő, és ide mentjük el. Ez az ún. repository pattern (bővebben: https://www.martinfowler.com/eaaCatalog/repository.html).
Jelenleg memóriában tárolt, nem perzisztens repositorykat használ a szoftver, azonban ezzel a mintával megoldható a perzisztens tárolás is, a program többi részének módosítása nélkül.

# Üzleti objektumok

A rendszer az alábbi üzleti objektumokat kezeli:
* Apartman: a rendszer fő objektuma, reprezentálja az apartmant. A fő belépési pont, minde üzleti funkcionalitás rajta keresztül valósul meg. Egy példámyban létezik.
* Room: az Apartmanban található egyes szobákat reprezentálja.
* Reservation: az Apartman foglalásait reprezentálja. A program fő funkciója ezen foglalások kezelése.
* SpecialDays: az árazás szempontjából kiemelt napokat reprezentáló objektum, egy dátum-intervallumot ír le, amely intervallum alatt kiemelt árazással kell számolni.
* Guest: a foglalások vendégeit reprezentálja.

Minden több példányban létező üzleti objektumhoz tarzozik egy repository, amely az adott üzleti objektumokat tárolja, amiből az üzleti objektumokat le lehet kérdezni.

Minden üzleti objektum felel azért, hogy a SOAP API-ban definiált adatátviteli objektumot (DTO) elő tudja állítani a saját belső állapota alapján.

![](https://github.com/tothzol/BalatoniSzel2/raw/master/Core.png)


# Funkciók megvalósítása
Egy új üzleti funkcióhoz az alábbiakat kell megvalósítani:
1. Üzleti objektum bevezetése, üzleti objektum módosítása - a balatoniszel-core modulban implementálni kell az üzleti funkciót. Kiemelten figyelni kell arra, hogy csak ebben a modulban szabad üzleti funkciót definiálni, a -server, -client, -api modulokban tilos!
1. API definiálása: a szerver és kliens közötti új API funkció definiálása a balatoniszel-api modulban, amely elérhetővé teszi a kliens számára az üzleti funkciót
1. API implementálása: a szerverben az API-t implementálni kell úgy, hogy a SOAP hívás ne álljon másból, mint a hívás továbbítása (proxyzása) a core modul felé.


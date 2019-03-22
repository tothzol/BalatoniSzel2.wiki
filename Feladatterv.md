# Első iteráció
1. Interjú
1. Funkcionális terv elkészítése
1. Proof-of-concept alkalmazás elkészítése
1. Általános architektúra
1. egy üzleti funkció megvalósítása: egyszerűsített foglalás

# Második iteráció
Az alkalmazás továbbfejlesztése. Fejlesztett funkciók:
1. árazás
1. kiemelt napok kezelése
1. előlegek kezelése
1. Design modell elkészítése
1. Feladatterv összeállítása a továbbiakra

# Harmadik iteráció
Az alkalmazás továbbfejlesztése
1. Perzisztens adattárolás
1. Vendégek, törzsvendégek kezelése
1. Foglalás lemondás kezelése
1. Rugalmas árkonfigurálás kezelése

# Követelmények
- Érkezés/távozás
- Értesítés a foglalás sikertelenségéről
- a legkisebb megfelelő ágyszámú szobába kell a foglalást elhelyezni
- foglalási igény beérkezésének dátumát kezelni kell
- a foglalások lejárnak, ha az előleg nem érkezik be a foglalási igény beérkezése után 4 nappal. A felhasználót értesíteni kell, hogy foglalása lejárt. 

- lejárt foglalást vissza lehet állítani

Előleg rögzítése:
- foglalás azonosítója
- előleg összege
Lehetséges kimenetelek:
- nem létező foglalás
- rendben, és értesíteni kell a vendéget. A lemondási szabályokat közölni kell.
- a foglalás lejárt
    - újrafoglalás, ha Lehetséges. Értesítést kap a vendég az újrafoglalásról.
    - ha nem lehetséges, akkor hiba. A vendég nem kap értesítést erről.

Ügyféllista
- Aki "lelakott" 10 napot, automatikusan törzsvendégnek minősül.
- A tulajdonos ettől függetlenü bármelyik vendéget jelölheti törzsvendégnek.
- A tulajdonos tetszőleges, akár automatikusan törzsvendégnek minősülő vendég törzsvendég állapotát megszüntetheti.
- Ügyfél egyedi azonosítása: e-mail cím és jelszó
-     
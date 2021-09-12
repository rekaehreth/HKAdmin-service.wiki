# A Fejlesztői dokumentáció tartalmazza
- a probléma részletes specifikációját,
- a felhasznált módszerek részletes leírását, a használt fogalmak definícióját,
- a program logikai és fizikai szerkezetének leírását (adatszerkezetek, adatbázisok, modulfelbontás),
- a tesztelési tervet és a tesztelés eredményeit.

# Specifikáció
## Funkcionális követelmények
### User stories
#### Általános
- A felhasználó tud regisztrálni
- A regisztrált felhasználó be tud jelentkezni
- A bejelentkezett felhasználó meg tudja nézni a megadott adatait, és módosítani tudja őket
- A bejelentkezett felhasználó meg tudja nézni a korábbi kiadásait
#### Jelentkezés edzésekre
- A felhasználó bejelentkezés nélkül is tud korcsolyázóként jelentkezni meghirdetett edzésre
- A felhasználó csak azokat az edzéseket látja, amelyekre a jelentkezés a csoportja számára engedélyezett
- Bejelentkezés után az edző csak azokat az edzéseket látja, amelyekre az általa oktatott csoport jelentkezése engedélyezett
- Bejelentkezés után az adminisztrátor szerepkörrel rendelkező felhasználó minden meghirdetett edzést lát
- Bejelentkezés után az adminisztrátor vagy edző szerepkörrel rendelkező felhasználó létre tud hozni új edzést
#### Edzések adminisztrációja 
- Bejelentkezés után az adminisztrátor szerepkörrel rendelkező felhasználó bármelyik edzést tudja adminisztrálni (korcsolyázó manuális felvétele, a résztvevők edzésdíjának könyvelése)
- Bejelentkezés után az edző szerepkörrel rendelkező felhasználó adminisztrálni tudja azokat az edzéseket, amelyekre korábban jelentkezett, edzésenként azt a csoportot, amelynek edzője volt (korcsolyázó manuális felvétele az edző által oktatott csoportba, a csoport résztvevőinek edzésdíjának könyvelése)
#### Csoportok adminisztrációja
- Bejelentkezés után az adminisztrátor szerepkörrel rendelkező felhasználó látja az összes csoportot. 
- Bejelentkezés után az adminisztrátor szerepkörrel rendelkező felhasználó módosítani tudja az egyes csoportok összetételét (korcsolyázók és edzők hozzáadása, illetve eltávolítása)
- Bejelentkezés után az edző szerepkörrel rendelkező felhasználó látja azokat a csoportokat, amelyekhez korábban edzőként hozzá lett adva. 
- Bejelentkezés után az edző szerepkörrel rendelkező felhasználó módosítani tudja azoknak a csoportoknak az összetételét (korcsolyázók hozzáadása, illetve eltávolítása), amelyekhez korábban edzőként hozzá lett adva.
#### Felhasználók adminisztrációja
- Bejelentkezés után az adminisztrátor szerepkörrel rendelkező felhasználó látja a regisztrált felhasználók adatait
- Bejelentkezés után az adminisztrátor szerepkörrel rendelkező felhasználó módosítani tudja a regisztrált felhasználók szerepkörét
### UI MockUp 

# Nem funkcionális követelmények
## Termék követelmények: 
### Hatékonyság (teljesítmény, méret): 
- Jelentéktelen terhelés a processzor, memória és háttértár részére
- Hálózatot igényel //TODO elaborate? 
### Megbízhatóság
- Szabványos használat esetén nem fordul elő hibajelenség, nem jelenik meg hibaüzenet
- Hibás emberi bevitel esetén hibaüzenet és a bevitel megismétlése
### Biztonság // TODO
A szoftverben által tárolt adatok védelmének mértéke az illetéktelen hozzáféréssel szemben
### Hordozhatóság
- A legtöbb böngészővel és interneteléréssel rendelkező személyi számítógépen és mobiltelefonon biztosított a használat
- Nem igényel külön telepítést, azonnal használható
### Felhasználhatóság: 
- Intuitív felhasználói felület, megfelelő instrukciókkal
- Külön felhasználói leírás vagy segédlet nem szükséges a használatához
- Akadálymentesség // TODO ? not in scope? 
## Menedzselési követelmények: 
### Környezeti: // TODO elaborate
- a rendszer által igényelt hardver erőforrások (minimális, ajánlott) // TODO
- MySQL + TypeORM
- NodeJS alatt NestJS server
- Apache webserver frontend (lokálisan Angular kiszolgálójával)
- a rendszer használatához szükséges további szoftverek, amelyekkel együttműködik // TODO
### Működési: 
- folyamatos futás, rendelkezésre állás
- gyakori használat
- 1000 alatti felhasználó
- A szoftver használata a felhasználók részéről alapszintű informatikai tudás szükséges
### Fejlesztési: 
- Fejlesztés módszertana: pánik, halogatás és káosz // TODO ?? 
- Fejlesztés nyelve: TypeScript 
- Felhasznált könyvtárak: 
    - TypeORM
    - Angular/Material
    - MapBox
- Eszköztár: 
    - Fejlesztőkörnyezet: Visual Studio Code 
    - Raspberry Pi // TODO ? 
- Programozási paradigma // TODO 
## Külső követelmények
### Jogszabályoknak történő megfelelés
- GDPR
### Etikai kérdések a felhasználók adataival, és azok továbbadásával szemben
### Tulajdonjogi kérdések a begyűjtött adatokkal, az esetleges külső fejlesztésekkel kapcsolatosan




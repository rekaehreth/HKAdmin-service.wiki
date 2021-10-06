# A Fejlesztői dokumentáció tartalmazza
- a probléma részletes specifikációját,
- a felhasznált módszerek részletes leírását, a használt fogalmak definícióját,
- a program logikai és fizikai szerkezetének leírását (adatszerkezetek, adatbázisok, modulfelbontás),
- a tesztelési tervet és a tesztelés eredményeit.

# Specifikáció
## Fogalomtár
- Edzés: Meghirdetett időpont, amelyhez helyszín, illetve edzőcsoportok tartoznak. A korcsolyázók jelentkezhetnek a csoportjuk számára meghirdetett edzésekre, az edzők elvállalhatják a csoportjaik oktatását az adott edzésre. 
- Felhasználó: Az alkalmazás bejelentkezett, és be nem jelentkezett felhasználói. 
- Korcsolyázó: Olyan felhasználó, aki jelentkezhet, majd részt vehet az edzéseken. Hozzá lehet adni csoportokhoz, ezután a saját csoportjai számára meghirdetett edzéseken vehet részt.
- Edző: Olyan felhasználó, aki létrehozhat edzéseket a hozzá tartozó csoportoknak, elvállalhatja edzések megtartását. Hozzá lehet rendelni csoportokhoz, ezután látja a csoport tagjait, és adminisztrálhatja a részvételüket az edzéseken. 
- Adminisztrátor: Olyan felhasználó, aki létrehozhat, módosíthat, törölhet edzéseket, és csoportokat. Módosíthatja felhasználók jogait, minden résztvevőt adminisztrálhat edzéseken. 
- Csoport: Hasonló tudásszintű és korú korcsolyázók csoportja (pl. felnőtt tanfolyam, jégtánc utánpótlás, ...).A korcsolyázók csak azokra az edzésekre tudnak jelentkezni, amelyekhez hozzá van rendelve az edzőcsoportjuk. Edzőcsoportokhoz tartozhat egy, vagy több edző, akik elvállalhatják a meghirdetett edzések megtartását.
- Jelentkezés edzésre: 
- Edzés elvállalása: 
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
- A szoftver nem haszál jelentős mértékű erőforrást (processzor, memória, háttértár)
- A szoftver eléréséhez és használatához internetkapcsolat szükséges (a kényelmes használathoz ajánlott minimum: 3 Mbps) 
### Megbízhatóság
- Szabványos használat esetén nem fordul elő hibajelenség, nem jelenik meg hibaüzenet
- Hibás emberi bevitel esetén hibaüzenet és a bevitel megismétlése
### Biztonság
- Autentikáció segítségével biztosított, hogy egy felhasználó adataihoz csak az arra jogosult felhasználó férhessen hozzá
- A felhasználók jelszavai az adatbázisban titkosítva kerülnek mentésre
- Megfelelő jogosultság, szerepkör nélkül a felhasználó nem láthatja másik felhasználó adatait
- Megfelelő jogosultság, szerepkör nélkül a felhasználó nem láthatja a sajátjától eltérő pénzügyi adminisztráció részleteit
### Hordozhatóság
- A legtöbb böngészővel és interneteléréssel rendelkező személyi számítógépen és mobiltelefonon biztosított a használat
- Nem igényel külön telepítést, azonnal használható
### Felhasználhatóság: 
- Esztétikus, intuitív felhasználói felület
- Intuitív felhasználói felület, megfelelő instrukciókkal
- Külön felhasználói leírás vagy segédlet nem szükséges a használatához
## Technikai követelmények: 
### Környezeti:
- Az adatok tárolását egy MySQL adatbázis biztosítja
- A szerver és az adatbázis közötti kapcsolat a TypeORM keretrendszer segítségével került megvalósításra
- A NodeJS alapú szerver NestJS keretrendszert használ
- A kliens Angular keretrendsyer segítségével került lefejlesztésre
- A kliens kiszolgálása Apache webserveren keresztül történik, a tesztelés az Angular CLI által nyújtott eszközökkel történt
### Működési:
- A szoftver folyamatos futás és rendelkezésre állás melletti gyakori, rövid idejű használatra lett optimalizálva
- A szoftver egyszerre nagyjából 100 regisztrált felhasználó által történő egyidejű használatra lett felkészítve
- A szoftver használatához a felhasználók részéről alapszintű informatikai tudás szükséges
### Fejlesztési: 
- Fejlesztés módszertana: Waterfall agilis elemekkel kiegészítve (pánik, halogatás és káosz) 
    - Issue tracking a GitHub verziókövető platform segítségével
    - Git verziókövetés GitHub platform segítségével
    - Continuous Integration a GitHub Actions szolgáltatás használatával
- Fejlesztés nyelve: TypeScript 
- Felhasznált könyvtárak: 
    - Szerver:
    - Kliens:
    - TypeORM
    - Angular
    - Material
    - MapBox
    - JWT 
    - Bcrypt
- Eszköztár: 
    - Fejlesztőkörnyezet: Visual Studio Code 
    - Az alkalmazás kiszolgálása egy Raspberry Pi-on futtatott webszerveren keresztül történik
## Külső követelmények
### Jogszabályoknak történő megfelelés
- Az edzésre való jelentkezéssel a felhasználók az egyesület házirendjének értelmében beleegyeznek, hogy az egyesület az azonosításukra alkalmas adataikat _Az Európai Parlament és a Tanács (EU) 2016/679 rendelete a természetes személyeknek a személyes adatok kezelése tekintetében történő védelméről és az ilyen adatok szabad áramlásáról, valamint a 95/46/EK irányelv hatályon kívül helyezéséről (GDPR)_ értelmében tárolja, még abban az esetben is, ha nem regisztrált felhasználói az alkalmazásnak.  
- A felhasználók a _Az Európai Parlament és a Tanács (EU) 2016/679 rendelete a természetes személyeknek a személyes adatok kezelése tekintetében történő védelméről és az ilyen adatok szabad áramlásáról, valamint a 95/46/EK irányelv hatályon kívül helyezéséről (GDPR)_ értelmében bármikor kérhetik adataik végleges törlését email címük megadásával az alkalmazáson keresztül, még akkor is, ha nem rendelkeznek regisztrált felhasználói fiókkal, azonban az adatok törlését az egyesület csak abban az esetben hajtja végre, amennyiben a felhasználónak teljesítetlen tartozása az egyesület felé nem áll fent. 
### Etikai kérdések a felhasználók adataival, és azok továbbadásával szemben
- A szoftver a begyűjtött adatokat harmadik fél felé nem továbbítja, így releváns etikai kérdések nem merülnek fel. 
- A szoftverben begyűjtött és generált, a felhasználók azonosítására alkalmas adatokhoz kizárólag az adminisztrátorok férnek hozzá.
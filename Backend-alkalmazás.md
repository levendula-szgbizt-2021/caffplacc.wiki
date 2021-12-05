A Backend oldali alkalmazás egy Java Spring Boot alapú, modulokra bontott alkalmazásszerver.

# Adatréteg
Az animációk és az azokra érkezett kommentek tárolásához, illetve a felhasználók kezeléséhez az alábbi entitások tárolására van szükség:
- Animation: Ez tárolja a kép adatait, pl.: feltöltő neve, fájl mérete, feltöltés időpontja. Tárolja egy-több kapcsolatként kommentek listáját. (Ehhez a `@OneToMany` annotációt használtuk)
- Comment: Egy animáció egy hozzászólása, tárolja a hozzászólás szöveges tartalmát, a hozzászólás létrehozásának idejét, illetve az azt létrehozó felhasználó adatait.
- User: A felhasználó adatait tároló entitás. A` @Table(uniqueConstraints = {@UniqueConstraint(columnNames = "username")})` annotáció segítségével biztosítjuk, hogy a felhasználónevek egyediek legyenek az alkalmazásban. A felhasználókhoz tartoznak szerepkörök, amiket Enumként, `@ElementCollection` segítségével kötünk hozzá a felhasználóhoz.
- UserRole: A felhasználók szerepkörei. Lehetséges értékei: `ROLE_USER, ROLE_ADMIN`. Az adminisztrátor felhasználó mindkét szerepkörrel rendelkezik, míg az egyszerű felhasználó csak a `ROLE_USER` szerepkörrel.
- RefreshToken: Ennek működéséről a biztonság részben lesz részletesen szó. Minden felhasználóhoz, bejelentkezéskor eltároljuk/frissítjük a generált refresh tokent. Amennyiben a felhasználó rendes tokenje lejárt, ennek segítségével bejelentkezés nélkül frissítheti tokenjét. Ennek érvényessége tetszőlegesen állítható, de általában hosszabb, akár egy-két hét is lehet. Ennek megfelelően perzisztálni kell, elmentjük a tokent, a hozzá tartozó userId-t és a token lejárati idejét.

Az entitások létrehozásakor Code First megközelítést alkalmaztunk. A különböző, korábban ismertetett, adatbázisszerkezet felépítő annotációkat (pl. `@Id`) a JPA szolgáltatja. Az Objektum-Relációs Leképezésért pedig a Hibernate felel.

A migrációk kezeléséhez Liquibase plugint használtunk. Ennek beállításai konfigurációs fájlból, valamint a **caffplacc-backend-core** modul _pom.xml_ fájljából kezelhetőek. A plugin az alkalmazás indításakor a _resources/migration_ mappában található _liquibase-changelog.xml_ fájlban megkeresi a database changelog xml fájlokat, azokat, amennyiben módosítanák a meglévő sémát, lefuttatja. 

Az alkalmazás egy dockerizált PostgreSQL relációs adatbázist használ. A teszteléshez pedig egy in-memory H2 adatbázist hoz létre az alkalmazás.

Ezek segítségével tehát létrejöttek az entitások és az adatbázis.

# Modulok

Az alkalmazás maven modulokra lett bontva a funkciók és függőségek megfelelő szétválasztása, valamint a kód könnyebb kezelhetősége, olvashatósága érdekében. A modulokat egy parent pom fájl kapcsolja össze, itt találhatóak a főbb függőségek és plugin konfigurációk.

A modulok:
## caffplacc-api

Ebben a modulban egy REST-es API leírás található mindazon osztályokkal (DTO) kiegészítve, amik a kliensalkalmazás felé adatot küldenek, vagy fogadnak.
Az **animation csomag**ban található az "api/anim" végpontok leírása, ezen keresztül lehet animációt lekérni, létrehozni, címet módosítani, kommentelni, kommentet módosítani, törölni. Itt található még minden hozzá tartozó DTO.

- Az **exception csomag**ban a saját kivételkezelő osztályunk által dobott CaffplaccException osztályai találhatóak. Ennek segítségével a backenden dobott 400-as hibákat a frontend szintén 400-ként látja, a megfelelő hibaüzenettel együtt. Ennek segítségével megfelelő hibakódot és üzenetet képes megjeleníteni a felhasználó felé is.

- A **login csomag**ban a regisztrációhoz, bejelentkezéshez és a refresh token kezeléshez szükséges végpontok leírása és DTOi találhatóak meg.

- A listázás méretének ésszerű keretek közé szorításához Pageable API-t hoztunk létre. A **paging package**-ben az ehhez szükséges segédosztályok találhatóak meg, többek között egy SwaggerPageable osztály, ami a Swaggeres API leíróban megfelelően jeleníti meg a pageable interfész paramétereit.

- A **user csomag**ban a felhasználók kezeléséhez szükséges végpontok és DTOi találhatóak. Ezen végpontok segítségével képes a felhasználó saját adatainak megtekintésére és módosítására, illetve fiókjának törlésére. Itt találhatóak az admin felhasználók felhasználókezelési végpontjai is, ami segítségével lekérhetik a felhasználók adatait, illetve felhasználói fiókokat hozhatnak létre, módosíthatnak és törölhetnek.

- Végül a **validation csomag**ban található az a saját validator annotáció, ami a jelszavak megadásakor ellenőrzi, hogy a jelszó megfelel-e az alábbi kritériumoknak: Legalább 8 karakter, Tartalmaz kisbetűt, Tartalmaz nagybetűt, Tartalmaz számot.
Fontos, hogy a felhasználói adatok módosításakor se lehessen ettől eltérő jelszót megadni, így ezekben az esetekben is ellenőrizzük ezen feltételek teljesülését. Mivel ezekben a DTOk-ban a null értéken hagyott mező nem változik, ezért a validátor null esetén is helyesnek ítéli a jelszót. Hogy ez ne okozzon problémát, azokban az esetekben amikor kötelező jelszó kitöltése (pl. regisztrációkor, vagy bejelentkezéskor), egy @NotEmpty annotáció is kerül a mezőre.

## caffplacc-core
Ebben a modulban található az API modul által leírt végpontok megvalósítása RestControllerként, az üzleti logika implementációja, az entitások és repositoryk megvalósítása, a kivételkezelés, az authentikáció és authorizáció kezelése és a konfigurációk. Itt található továbbá a CaffplaccApplication nevet viselő, @SpringBootApplication-nel annotált osztály, amiben az alkalmazás run függvénye kerül meghívásra.

- A configuration csomagban található többek között a kivételkezelő, a Swaggeres APIleíráshoz szükséges konfiguráció és a Spring Security beállításait kezelő WebSecurityConfiguration osztály.

- A data csomagban az entitások és JPA repositoryk találhatóak.

- A presentation csomagban lettek implementálva a REST kontroller osztályok, illetve itt találhatóak az entitás-dto leképezéshez használt mapper interfészek. Utóbbiak implementációi a Mapstruct csomag segítségével build során generálódnak.

- A security csomagban találhatóak a regisztrációt, bejelentkezést és tokenfrissítést kezelő osztályok. Ezekről bővebben a következő fejezetben.

- A service csomagban az alkalmazás lényegi üzleti logikájának implementációja található Service osztályok képében.

A modulban található még az application.yml konfigurációs fájl és a migrációhoz szükséges xml fájlok.

## caffplacc-caffutil

Ez a modul valósítja meg a Java alapú backend alkalmazás és a natív CAFF
parser közötti interfészt.

A `CaffUtil` nevű Java interfész egyetlen `parse` metódust tartalmaz,
amely egy `byte` tömböt (lényegében bináris adatot) kap paraméterül és
egy `Caff` objektummal tér vissza, amely a bemenet parsolálásának
eredménye.
A `Caff` osztály mezői tükrözik a CAFF fájlokban leírt adatokat.
Egy további, `gif` mezőben kerül tárolásra bináris adatként a CAFFból
kapott GIF formátumú kép.

A modul két implementációt is nyújt a natív komponenssel való
kommunikációra:

- JNA (Java Native Access) alapú implementáció

  * hatékonyabb, és modernebb megoldás, de különböző platformokon a működése nem garantált
  * a JNI-re épített JNA könyvtár segítségével közvetlenül a natív
    `libcaff` könyvtárat használja
  * a `lib` subpackageben találhatók a JNA mappingek Java és natív kód
    között (pl. a `CaffLibrary.Caff` osztály a C-s `struct caff` Java
    reprezentációja)
  * a `data` subpackage `ConversionUtil` osztálya felelős a mapelt
    struktúrák Javaból kényelmesen való használatának lehetővé tételére
    – a `ConversionUtil#toCaff` egy `CaffLibrary.Caff` mapelt
    objektumból csinál egy külső felhasználásra nyújtott `Caff`
    objektumot, amely tartalmazza a `gif` mezőt is
  * → `CaffJnaParser.java`

- `Runtime` `Process` hívás alapú implementáció (egyszerűbb, jelenleg ezt használja az alkalmazás)

  * Egyszerűen külön folyamatban hívja meg a natív komponenst, biztosan működik minden platformon ahol a natív komponens
  * a `caff` bináris `PATH`ban léte szükséges hozzá
  * egyszerűen a bináris `-v` (verbose) opcióval való meghívásának a
    bemenetét értelmezi
  * mivel ez a kimenet debuggingra és nem feldolgozásra készült, a
    parsolása nem elegáns, és nem minden információ nyerhető ki általa (de ez most az alkalmazás működéséhez elégséges)
  * mindemellett a GIFfé tömörített kimenet maradéktalanul megkapható
    ezzel az implementációval is
  * → `CaffShellParser.java`

**Mivel ez a modul valamilyen módon igényli vagy a `caff` bináris
elérhetőségét, vagy a `libcaff` könyvtárat, a benne foglalt kód
futtatására valószínűleg csak UNIX/Linux platformon van lehetőség.**

# Biztonság és logolás
Az alkalmazásban authentikációra és authorizációra rövid lejáratú JWT tokeneket használunk, melyeket refresh tokenek segítségével lehet megújítani. A refresh tokeneket backend oldalon adatbázisban tároljuk. A WebSecurityConfiguration konfigurációs osztály @EnableWebSecurity annotációja segítségével engedélyezzük a SpringSecurityt az alkalmazásban. A confugire metódusban állítjuk be, hogy a swaggeres leírás, illetve az authentikácihoz szükséges végpontok legyenek mindenki számára elérhetők. Itt állítjuk be, hogy a kérések authentikációjához a JwtRequestFilter osztályt használja, jelszavak titkosításához pedig a BCryptPasswordEncodert.
Az authentikációs kontroller is a security csomagban található, ide futnak be a kliens felől a kérések. Ezek után a SaveUserService osztályban megtörténik a kért művelet, új felhasználó mentése, bejelentkezés, vagy tokenfrissítés.

A JWT token a frontend felől authentikációs headerben érkezik bearer tokenként küldve. Az elejéről leszedve a 'Bearer ' tagot, megkapjuk a tokent. A JwtTokenUtil osztály segítségével kiolvassuk ebből a token validációjához szükséges dolgokat. Bejelentkezéskor szintén a JwtTokenUtil segítségével generálunk tokent és refresh tokent.

A szerepkörök authorizációja Controller szinten történik. Ekkor már megtörtént a token validációja, most jön a szerepkör ellenőrzés. Itt az egyes RestController osztályokon, vagy akár azok metódusain elhelyezett @PreAuthorize(ROLE) segítségével engedhetjük be, vagy utasíthatjuk el az adott szerepkörrel rendelkező felhasználót. Ennek segítségével az AdminUserController metódusaihoz nem férhet hozzá olyan felhasználó, aki csak ROLE_USER szerepkörrel rendelkezik.

A műveletek logolása az üzleti logikát megvalósító Service osztályokban történik. A logoláshoz @Slf4j-t használunk, a logfájlok helyét az application.yml konfigurációs fájl segítségével lehet megadni. Alapértelmezetten a core modul logs mappájában találhatóak.

# Api leírás
Az API végpontok leírására Swaggert használtunk. A backend indítása után a generált Docket segítségével lehet a legjobban eligazodni a végpontokon.
A főbb végpontok:
-/api/anim - az animációk és azok kommentjeinek kezelésére
-/api/auth - a regisztráció, bejelentkezés és tokenfrissítés műveletek
-/api/admin/settings - az adminisztrátorok felhasználókezelése
-/api/user/settings - a felhasználó saját adatainak kezelésére

# Tesztelés

Ahogy az architektúra tervében megfogalmaztuk, a backend-et a JUnit keresztrendszer segítségével teszteltük kiegészítve integrációs tesztekkel, melyhez a Spring segítségét használtunk. A Spring hatékonyan tud együtt működni a JUnit, illetve a különböző teszteléshez használható könyvtárakkal, mint pl. a Mockito. A használt könyvtárakról az alkalmazásuk helyén részletesebben is beszámolunk. Mivel a backend 3 modulból áll, ezért ezeket kellett tesztelni. A tesztelési folyamat során viszont a háromból ténylegesen csak két modul lett tesztelve. Ez a kettő a `backend-caffutil` és a `backend-core` volt. A backendi-api csak az API leírását tartalmazza DTO-kal kiegészítve, így ezt tesztelni nem lehet.

## A backend-core tesztelése

A modulhoz írt tesztek a forrásfájlokkal megegyező struktúrában találhatóak meg a `src/test` alatt. Az itt található resources mappában pedig a tesztelés során használt konfigurációs fájlok, illetve teszt fájlok foglalnak helyet. A backend-core-ban Entitások, ezekhez tartozó Repository-k, Service-ek, Controllerek és különböző más segédosztályok (pl. konfigurációs osztályok vagy Filter-ek) találhatóak, ahogy azt korábban bemutattuk. Tervünk az volt, hogy ezek közül azokat unit teszteljük, melyek tartalmaznak érdemi logikát, integrációs tesztnek pedig az API endpoint-okat vetjük alá. Az integrációs tesztek külön mappát kaptak integration néven. Az összes tesztnél próbáltunk arra törekedni, hogy a tesztek neve és/vagy a teszt tartalma alapján könnyen azonosítható legyen, hogy pontosan milyen szcenáriót is tesztel az adott teszteset.

### Unit tesztelés

Először a Repository-kat teszteltük. Ezen tesztekhez a Spring `@DataJpaTest` annotációját tudtuk használni, mely abban segít, hogy tényleges adatbázis futtatása nélkül tudjuk tesztelni, hogy Repository megfelelően működik. A teszteseket az egyes Repository-k általános működését tesztelik (pl. entitás elhelyezés) és azokat a függvényeket, melyekkel kiegészítettük őket.

Ezután következtek a Service-ek. Ezen osztályokban már tényleges, általunk megvalósított logika található. Mivel a Service-k Repository-kat és más Service-ket is használnak működésük során, ezért meg kellett oldanunk, hogy ezek tényleges példányosítása nélkül tudjuk tesztelni a Service különböző funkcióit. Ebben a már fentebb is említett Mockito könyvtár volt a segítségünkre. Ezzel a könyvtárral elérhető, hogy ne példányosítjuk a Service által használt osztályokat, hanem az `@Mock` annotációval ellátva meg tudjuk adni, hogy adott függvényhívásra (paramétertől függően) mit adjon vissza vagy hogyan viselkedjen (pl. dobjon kivételt). A unit tesztelés során a használta Bean-eket mockoltuk és a tesztesetek során főleg azt vizsgáltuk, hogy a megfelelő repository megfelelő függvénye végrehajtódik-e (és ha igen, akkor mivel), mivel a Service a saját logikájuk mellett főleg a Repository-kkal kommunikálnak.

A Controllerek nem tartalmaznak üzleti logikát, hanem a Service-ek megfelelő függvényei használják, így ezeket az osztályokat nem unit teszteltük.
Még egy osztály van, amely unit tesztelésre szorult. Ez pedig a `JwtTokenUtil`, mely a JWT előállításáért és kezeléséért felelős. Itt fontos volt a unit tesztelés, hiszen az autentikáció és hozzáférés vezérlés alapját a JWT adja. A tesztek próbára teszik az osztályt jól illetve rosszul formázott tokennel, illetve többek között azt is vizsgálják, hogy mi történik lejárt token használatakor illetve, hogy megfelelő tartalommal látja-e el az osztály az általa létrehozott tokent.

### Integrációs tesztelés

Ahogy korábban említettük az integrációs tesztek az integration mappában találhatóak. Az integrációs tesztek során fel kell építünk egy teljes Spring kontextust, ebben segít a `@SpringBootTest` annotáció, melynek segítségével a resources alatt található `application.yml` tartalma alapján indítja az alkalmazást a keresztrendszer. Itt megadtuk, hogy egy in-memory adatbázist használjon az alkalmazás, hogy könnyebben futtathatóak legyenek a tesztek. Minden Controller endpoint-jára írtunk teszteket, melyek minimum egy happy-path tartalmaznak.  Bizonyos endpoint-oknál írtunk teszteket az autentikáció és hozzáférés védelem tesztelésére, illetve a rosszul előállított kérésekre.

## A tesztelés tapasztalata

A tesztek írás során volt olyan alkalom, amikor a teszt eredmény rávilágított az általunk megírt program hibáira. Ilyen volt például, hogy a felhasználó törlésekor a hozzá tartozó adatokat megfelelő sorrendben kell kitörölni az adatbázisból, hogy ne ütközzünk olyan esetbe, amikor egy másik táblában használva van egy kulcs, mint külső kulcs, de mi szeretnék a hozzá tartozó rekordot törölni. 
Egy másik eset volt, amikor a teszt arra világított rá, hogy az általunk használt a felhasználó adatait módosító kérésében mégsem lehet null értéken hagyni a jelszót, ha nem azt szeretnénk megváltoztatni, mivel a jelszót ellenőrző osztály hibát dobott, hogy a null értékű jelszó nem felel meg az általunk megadott a jelszóra vonatkozó kritériumoknak. Ezt felismerve a megfelelő annotációkat jó helyeken elhelyezve meg tudtuk oldani a problémát.

## Statikus kódelemzés

[[img/Sonar_overall_picture.jpg]]
_Ábra 1.: A Sonar Dashboard_

Ahogy azt az architektúra tervben is leírtuk a backend fejlesztése során a SonarSource statikus kódelemezőt használtuk, mely könnyen volt integrálható a CI/CD folyamatba, az IDE-kben is jól használható és a tervben említett szabványokat támogatja. Vállalásunk az volt, hogy legalább minden blocked és critical hibát kijavítunk, melyeket szerencsére nem is találta a SonarSource. 

Pontosabban egy darab bug-ot jelölt meg a rendszer major-ként (blocker-nek egyet sem), de az false positive volt. Az `AnimationService` osztályban, a [createAnimationEntity](https://github.com/levendula-szgbizt-2021/caffplacc-backend/blob/b85da67595f66ff4a82f211fc0113b19ac9da23c/caffplacc-backend-core/src/main/java/hu/bme/szgbizt/levendula/caffplacc/service/AnimationService.java#L204) függvény meghívja a natív parser-t, mely a futása során dobhat `InterruptedException`-t és ezt el is kapjuk egy catch blokkban. Ha a parser egy ilyen kivételt dobott az azt jelenti, hogy megszakadt a működése. Ez a tény a backend szempontjából azt jelenti, hogy a fájl feltöltése nem volt sikeres. Ezt a felhasználó tudtára is hozzuk a catch ágban. A SonarSource viszont megjelölte ezt blocker-ként, mivel magát a kivételt nem kezeltük le szerinte megfelelően. Az alapvető probléma, amit megjelölt a SonarSource az volt, hogy ezt az exception vagy tovább kell dobni, vagy az azt elkapó szálat le kell állítani. Természetesen nálunk egyik megoldás sem jöhetett szóba. Azért, hogy ezzel a később ne legyen gond, a függvényt elláttuk a megfelelő annotációval, így a SonarSource már nem jelöli meg hibaként. 

Az elemzés során főleg a code smell területén talált hibákat a rendszer, melyekből bizonyosakat ki is javítottunk. Ezek közé tartozott például a nem használt import-ok eltávolítása vagy a API-t leíró metódusok visszatérési értékeinél a wildcard karakterek használatának kerülése. A projekthez tartozó dashboard az 1. ábrán látható, míg a megmaradt code smell-ek a 2. ábrán tekinthetőek meg. A 3 megmaradt code smell _TODO_ kommenteket érint, amelyek a natív bekötésének egy másik lehetséges megvalósításánál találhatóak. Később lehet, hogy megpróbáljak elkészíteni ezt a változatot is.

[[img/Sonar_codesmell_overall.jpg]]
_Ábra 2.: A Code Smell-ek_

### Security Hotspots 

A SonarSource egy biztonsági ellenőrzés listát is biztosít számunkra, melyben potenciális sérülékenységeket talál, és ezeket átnézve felfedezhetünk hibákat a kódban. A mi esetünkben ez a funkció tényleges sebezhetőséget nem talált, de megemlítünk párat:

 - **CSRF védelem nincs bekapcsolva**: A Spring biztosít védelmet Cross Request Forgery támadások ellen, amit mi nem használtunk, de ez nem jelent gondot, ugyanis nem használunk sütiket az alkalmazás működése során.

 - **Hard-coded credential**: Egy jelszó található a projekt pom.xml fájljaiban, de ez egy developement függőség (h2), hogy ne kelljen developement környezetben is egy éles adatbázist futtatni. Így éles környezetben ez nem sebezhetőség.

 - **Insecure Configuration**: az alkalmazás kivételek stackjeit logolja, de ez nem sebezhetőség, mert a szerverhez a felhasználók nem férnek hozzá

# Telepítési útmutató

Ahogy a repository READMEje is írja, a preferált megoldás a Docker
image építése és használata.

Természetesen lehetőség van közvetlenül is telepíteni és futtatni az
alkalmazást.

## Docker

A backend alkalmazás Docker imagének előállításához a `jib` Maven
plugint használjuk, azonban ez úgy van konfigurálva, hogy egy
`caffplacc-base` nevű imagere alapoz (amely egy olyan JDK 11 image,
amely előre telepítve tartalmazza a szükséges függőségeket a
`caffplacc-backend-caffutil` modulhoz).
A procedúra tehát a következő két lépésből áll:

1. `caffplacc-base` image előállítása  
   A fő repo gyökeréből
   ```
   $ docker build -t caffplacc-base .
   ```

2. `caffplacc-backend` image előállítása  
   A `caffplacc-backend/` repo gyökeréből
   ```
   $ ./mwnv clean install # mindent lefordít és telepít a helyi Maven registrybe
   $ ./mwvn -pl caffplacc-backend-core jib:dockerBuild # előállítja az imaget
   ```

Ezek után egy új `caffplacc-backend` image alapú Docker container
futtatásával használható a backend alkalmazás.

## Manuális

Először bizonyosodjunk meg róla, hogy a `caffplacc-backend-caffutil`
modul függőségei elérhetőek a gépen (`libjpeg`, `ImageMagick6` (wand
is), `libciff`, `libcaff`).

Ezután a `caffplacc-backend/` repoból:

```
$ ./mwnv clean install
```

Az alkalmazás futtatásához:

```
$ ./mvnw -pl caffplacc-backend-core exec:java \
    -Dexec.mainClass=hu.bme.szgbizt.levendula.caffplacc.CaffplaccApplication
```

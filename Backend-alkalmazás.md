A Backend oldali alkalmazás egy Java Spring Boot alapú, modulokra bontott alkalmazásszerver.

# Adatréteg
Az animációk és az azokra érkezett kommentek tárolásához, illetve a felhasználók kezeléséhez az alábbi entitások tárolására van szükség:
- Animation: Ez tárolja a kép adatait, pl.: feltöltő neve, fájl mérete, feltöltés időpontja. Tárolja egy-több kapcsolatként kommentek listáját. (Ehhez a `@OneToMany` annotációt használtuk)
- Comment: Egy animáció egy hozzászólása, tárolja a hozzászólás szöveges tartalmát, a hozzászólás létrehozásának idejét, illetve az azt létrehozó felhasználó adatait.
- User: A felhasználó adatait tároló entitás. A` @Table(uniqueConstraints = {@UniqueConstraint(columnNames = "username")})` annotáció segítségével biztosítjuk, hogy a felhasználónevek egyediek legyenek az alkalmazásban. A felhasználókhoz tartoznak szerepkörök, amiket Enumként, `@ElementCollection` segítségével kötünk hozzá a felhasználóhoz.
- UserRole: A felhasználók szerepkörei. Lehetséges értékei: `ROLE_USER, ROLE_ADMIN`. Az adminisztrátor felhasználó mindkét szerepkörrel rendelkezik, míg a mezei felhasználó csak a `ROLE_USER` szerepkörrel.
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
TODO

# Biztonság és logolás
Az alkalmazásban authentikációra és authorizációra rövid lejáratú JWT tokeneket használunk, melyeket refresh tokenek segítségével lehet megújítani. A refresh tokeneket backend oldalon adatbázisban tároljuk. A WebSecurityConfiguration konfigurációs osztály @EnableWebSecurity annotációja segítségével engedélyezzük a SpringSecurityt az alkalmazásban. A confugire metódusban állítjuk be, hogy a swaggeres leírás, illetve az authentikácihoz szükséges végpontok legyenek mindenki számára elérhetők. Itt állítjuk be, hogy a kérések authentikációjához a JwtRequestFilter osztályt használja, jelszavak titkosításához pedig a BCryptPasswordEncodert.
Az authentikációs kontroller is a security csomagban található, ide futnak be a kliens felől a kérések. Ezek után a SaveUserService osztályban megtörténik a kért művelet, új felhasználó mentése, bejelentkezés, vagy tokenfrissítés.

A JWT token a frontend felől authentikációs headerben érkezik bearer tokenként küldve. Az elejéről leszedve a 'Bearer ' tagot, megkapjuk a tokent. A JwtTokenUtil osztály segítségével kiolvassuk ebből a token validációjához szükséges dolgokat. Bejelentkezéskor szintén a JwtTokenUtil segítségével generálunk tokent és refresh tokent.

A szerepkörök authorizációja Controller szinten történik. Ekkor már megtörtént a token validációja, most jön a szerepkör ellenőrzés. Itt az egyes RestController osztályokon, vagy akár azok metódusain elhelyezett @PreAuthorize(ROLE) segítségével engedhetjük be, vagy utasíthatjuk el az adott szerepkörrel rendelkező felhasználót. Ennek segítségével az AdminUserController metódusaihoz nem férhet hozzá olyan felhasználó, aki csak ROLE_USER szerepkörrel rendelkezik.

# Api leírás
Az API végpontok leírására Swaggert használtunk. A backend indítása után a generált Docket segítségével lehet a legjobban eligazodni a végpontokon.
A főbb végpontok:
-/api/anim - az animációk és azok kommentjeinek kezelésére
-/api/auth - a regisztráció, bejelentkezés és tokenfrissítés műveletek
-/api/admin/settings - az adminisztrátorok felhasználókezelése
-/api/user/settings - a felhasználó saját adatainak kezelésére

# Tesztelés
TODO

# Telepítési útmutató
TODO


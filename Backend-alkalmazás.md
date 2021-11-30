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
maven, parent
caffplacc-api
caffplacc-core
caffplacc-extra!!TODO

# Biztonság

# Api leírás

# Tesztelés

# Telepítési útmutató


A frontend alkalmazás egy Angular keretrendszert felhasználó Single-Page Application, mely értelemszerűen böngészőben képes futni.

# Szerkezet:
A projekt a klasszikus Angular alkalmazások szerkezetét követi, a forráskódok az src mappában találhatóak:

- A component mappában találhatóak, a felhasználói felületet adó komponensek kódja, ezen belül további mappákba csoportosítottuk a komponenseket annak megfelelően, hogy a funkcionalitás melyik részét látják el.
- A helpers mappában a különböző segédelemek találhatóak, például a http kéréseket kezelő interceptor.
- A services mappában találhatóak az alkalmazás szolgáltatásai, melyek az API eléréseket és az autentikációt kezelik.
- A shared/model mappában található a használt modell-ek leírása Typescript interfészek formájában.

# Szolgáltatások:

**UserService:** A regisztrált felhasználók profiljához kapcsolódó adatlekérési, adatfrissítési és törlési szolgáltatások menedzselését végző osztály a benne implementált http kéréseken (GET, POST és DELETE hívások) keresztül.

**TokenService:** A regisztrált felhasználók authentikálásához és authorizációjához használt JWT access token és refresh token sessionStorage-ba mentésért, valamint eltávolításáért felelős függvényeket tartalmazza.

**CaffService:** Az animációk és a hozzájuk tartozó metaadatok elérésért és manipulálásáért felelős service osztály.

**AuthService:** A regisztrált felhasználók authentikálásához és authorizációjához használt műveletekért (bejelentkezés, kijelentkezés, lejárt access token esetén access token megújítása) felelős osztály a benne implementált http kéréseken keresztül. Adattagként tartalmazza a bejelentkezett felhasználó azonosítóját és szerepköreit. Függvények definiáltak benne a komponensek értesítésére a felhasználók sikeres bejelentkezéséről.

**AdminService:** Az adminsiztrátorok számára elérhető felhasználókezelési funkciókat biztosítja.

# Komponensek:

**Home:** A kezdőoldal megjelenítéséért felelős komponens. Információs és üdvözlő sáv található rajta.

**MyCaff:** A felhasználó által feltöltött Caffok előnézetét jeleníti meg kártyák formájában. Az adatokat lapozással lehet elérni. A lapozáshoz tartozó vezérlő az oldal alján található (de csak egynél több oldal esetén jelenik meg). Az adatok eléréshez a CaffService-t használja.

**Caffs:** A Caffok előnézetét jeleníti meg kártyák formájában, melyeken bal egérgombbal kattintva meg jelenik a részletes nézet, az adatokat lapozás során lehet elérni, az ehhez tartozó vezérlő az oldal alján található (de csak egynél több oldal esetén jelenik meg). Az adatok eléréshez a CaffService-t használja.

**Comment:** A Caffokhoz tartozó hozzászólásokat jeleníti meg kártyák formájában. A hozzászólások szerkeszthetők és törölhetők is utólag a kártyák bal oldalán található ceruza és szemetes ikonokkal. A hozzászólások menedzseléséhez (új hozzászólás felvétele, vagy meglévő szerkesztése vagy törlése) a CaffService osztályt használja.

**CaffDetails:** A Caffokhoz tartozó részletes információkat jeleníti meg az adott Caffhoz tartozó hozzászólásokkal. A hozzászólások szerkeszthetők és törölhetők is, természetesen új hozzászólás felvétele mellett. A Caffok ezen a nézeten keresztül tölthetők le. A Caff adatainak eléréshez a CaffService-t használja.

**AddCaff:** Caffok hozzáadását menedzseli regisztrált és bejelentkezett felhasználók számára. A feltöltendő Caff címe szöveges beviteli mezőben történik. A Caffokat magukat a Fájl kiválasztása gombra kattintva lehet tallózni a felhasználó számítógépéről. A zöld színű Upload gombra bal egérgombbal kattintva (amennyiben helyes a fájl) a Caff feltölthető. A fekete Cancel gombra bal egérgombbal kattintva a feltöltés megszakítható. Sikertelen feltöltési kísérlet esetén a felhasználót alert formájában értesítjük a feltöltés sikertelenségének tényéről. Sikeres feltöltést követően a felhasználó saját caff-jait listázó nézetbe (MyCaff) történik navigáció. A Caff feltöltésére a CaffService-t használja.

**Register:** A regisztrációs nézet. Az oldalon egy form jelenik meg felhasználónévnek, email címnek és jelszónak megfelelő beviteli mezőkkel. A jelszót megerősítésként kétszer kell megadni. Amennyiben a két jelszót kezelő beviteli mezők értéke nem egyezik meg, a regisztráció nem lehet sikeres. A jelszó megfelelő hosszúsága és összetétele regexp kifejezéssel kerül ellenőrzésre. Sikeres regisztráció után a bejelentkezési oldalra nagiváljuk a regisztrált felhasználót. A regisztráció elküldéséhez az AuthService-t használja.

**Login:** A bejelentkezési nézet. Egy form található rajta, mely beviteli mezőibe a felhasználónevet, valamint jelszót kell begépelni. Sikeres bejelentkezés esetén egy access token és egy refresh token kerülnek elmentése a sessionStorage tárolóba. Sikeres bejelentkezés után a felhasználót a kezdőoldalra irányítjuk át. A kéréseket az AuthService és TokenService osztályok szolgálják ki.

**EditProfile:** A bejelentkezett felhasználó felhasználói adatait jeleníti meg egy form segítségével. Az aktuális adatok (természetesen a jelszó kivételével) helykitöltőként jelennek meg a form beviteli mezőiben. A beviteli mezők értékének megváltoztatása után a Save gombra bal egérgombbal kattintva a felhasználói adatok megváltoztathatók. Az oldalon található DELETE PROFILE gombon bal egérgombbal a teljes profil törölhető. Ez utóbbi esetben a felhasználó és a hozzátartozó feltöltött fájlok törlésre kerülnek, a felhasználó kijelentkezése automatikusan megtörténik (tokenjeinek törlése a sessionStorage tárolóból), és a felhasználót a kezdőoldalra irányítjuk át. Az adatok eléréshez és törlés művelethez a UserService-t használja.

**Admin/User:** A felhasználói adatok kezelését és módosítását teszi lehetővé lapozott formában, az AdminService felhasználásával.

# Biztonsági megfontolások:
Az alkalmazásban autentikációra és azonosításra rövid lejáratú JWT tokeneket használunk, melyeket refresh tokenek segítségével lehet megújítani. Ezeket SessionStroage-ban tároljuk (így a tokenek a böngésző bezárásával törlődnek). Igaz ugyan, hogy ez XSS támadások esetén sebezhető, de sütik használata sem jelent védelmet ettől, hiszen az XSS sebezhetőség felhasználásával bármilyen CSRF védelem kijátszható (hiszen a jó Originről küldhetünk kéréseket). Emellett az Angular minden megjelenített adatot escape-l, így csak a felhasznált npm modulok kapcsán merülhet fel sebezhetőség, de ezek széles körben használt népszerű könyvtárak (mint az angular, vagy az ng-bootstrap), így az ilyen sebezhetőség esélye minimális.

# Tesztelés:
Mivel egy kliens alkalmazásról van szó, így nem írtunk Unit teszteket. Ellenben minden funkciót végig teszteltünk kézi UI teszteléssel. Ennél többet nem ítéltünk szükségesnek, hiszen a kliens a végfelhasználó böngészőjében fut, így nem tekinthető biztonságos környezetnek, a kód könnyedén módosítható.

# Futtatás, telepítés
Az alkalmazás a nodeJS és annak csomagkezelője segítségével (min. 12-es verzió) segítségével fordítható.
Először adjuk ki a gyökérmappában az `npm install` parancsot. E fejlesztéshez szükségesek az angular-cli eszközei is, ekkor developement módban az `ng serve`paranccsal indíthatjuk el az alkalmazást. A production build előállításához az `npm run build` parancs kiadása szükséges. Az ekkor létrejövő statikus fájlokat egy webszerver segítségével szolgálhatjuk, az alkalmazás feltételezi, hogy a kérések ezen webszerveren keresztül proxyzva vannak a backend alkalmazásszerver felé.

A könnyebb futtatás érdekében Dockerfile is tartozik az alkalmazáshoz, melyet a biztosított docker-compose fájl is használ, ez egy nginx webszervert használ a fájlok hosztolására.

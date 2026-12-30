# MemoMill

Egyfájlos tanuló- és jegyzetapp (Memo). GitHub Pages-en fut.

## Beállítás
1. A `index.html` elején a `FIREBASE_CONFIG` objektumban a Firebase web-config értékei vannak.
2. Firebase konzol → **Authentication** → Sign-in method → **Email/Password** bekapcsolása.
3. Firebase konzol → Authentication → Templates: a sablonok nyelve legyen magyar (a jelszó-visszaállító levélhez).
4. Firebase konzol → Realtime Database → **Rules**: a `database.rules.json` tartalma. Minden fiók csak a saját `users/<uid>/` ágát látja; a régi `memo/` ágat belépve csak olvasni lehet (az átköltöztetéshez), később törölhető.
5. Az appban: belépés vagy regisztráció e-mail címmel és jelszóval. Az első belépéskor a helyi adatok és a régi szinkronkulcsos adatok átkerülnek a fiókba. Az Anthropic API-kulcsot a Beállításokban kell megadni (csak az adott eszközön tárolódik).

## Dokumentumok
- **Módok:** Jegyzet (csak jegyzet) · Tanulás (a teljes szöveg a tanulási útvonalra kerül) · Kártya (a cím a kérdés, a tartalom a válasz). Mappára egyszerre is beállítható (Jegyzetek → Mód).
- **Tanulóblokk:** `{{` … `}}` közé írt, több soros szöveg, vagy `!!` a bekezdés elején. A bezáró `}}` után a jelek eltűnnek, a blokkot színes sáv jelzi; blokkonként külön tanulási útvonal. A blokkos dokumentum a Jegyzetekben és a mappafában lenyitható, a blokkok külön dokumentumként is szerkeszthetők.
- **Kártyák:** `>>`, `<<`, `<>`, `::` (fogalom), `{{kitöltős}}`, többsoros: `kérdés >>>` és alatta a válasz sorai egy üres sorig.
- **Formázás:** `# Címsor`, `**kiemelés**`. A szerkesztő színesen jelöli a blokkokat, kártyákat és kiemeléseket.
- **/ menü:** sor elején vagy szóköz után; telefonon alsó eszköztár is van.
- **Sorokból dokumentumok:** jelöld ki a sorokat (pl. tételsor), és minden sorból dokumentum lesz egy mappában.

## Ismétlés
- **Kártyák menü** (`renderFlash`, `flashGo`): dokumentumra, mappára vagy mindenre: esedékes, összes sorban, vagy csak gyakorlás (nem számít bele az ütemezésbe).
- Gyakorlás közben: javítás (✏️), átugrás, előző kártya, kikapcsolás, javítandó jelölés, ugrás a forráshoz, felolvasás, beírós mód, diktálás (🎤).
- Elhanyagolt kártyák: naponta legfeljebb a beállított számú régen esedékes kártya jön vissza. Az új kártyák helye (elöl, keverve, hátul) és a dokumentumonkénti csoportosítás beállítható.
- Kártyalista szűrőcsipekkel és több kártya egyszerre kezelésével; állapotsáv és 30 napos grafikonok az Ismétlés oldalon.
- Milly, a malom kabalája, félúton és a kör végén biztat.
- **Milly, a tanulótárs (Claude Haiku, a Beállításokban megadott API-kulccsal):** kizárólag a megnyitott dokumentumból vagy tanulóblokkból kérdez. Először megkérdezi a vizsga típusát (írásbeli/szóbeli, lesz-e esszé), és ahhoz igazítja a kérdéseket. Felmondás módban a saját szavaiddal leírt szöveget összeveti az anyaggal, jelzi a kihagyott részeket és kulcskifejezéseket; 85%-tól megtanultnak fogadja el.
- Megtanult szöveg első ismétlése mindig másnap, utána indul a felejtési görbe szerinti ütemezés.
- Vizsgaterv: napokra bontva mutatja, mikorra mit kell megtanulni és mikor esedékes az ismétlés.

## Tanulás és ismétlés
- **Tanulás** (1. fázis): létra blokkonként, utána ismétlés.
  1. Értő olvasás (nem lehet elrontani): húzós kiemelés → szavak sorban koppintása (az 1 betűs szó a mellette lévővel együtt) → hangos felolvasás (nem kötelező; beszédfelismerés követi, előrejelzett halvány kiemeléssel; Chrome-ban webes, az APK-ban natív) → a látható szöveg begépelése. Bionic olvasás kapcsolható, mobilon nagy betű és sorköz.
  2. Sorbarendezés: könnyű / közepes, a sor bárhol megfogható, egyszeri ellenőrzés.
  3. Kitöltés: kb. 20% / 50% hiányzik, 6 opció (1–6 billentyű), kihagyás, Kész.
  4. Szóválasztás: üres lapról, 2 / 4 opció, kihagyás.
  5. Gépelés: közepes (kezdőbetű-súgás), nehéz (súgás nélkül). A nehéz teljesítése után az anyag az ismétlésbe kerül (másnap kötelező, utána FSRS).
  + Felidézés (tap to reveal, szó / kifejezés / mondat): szabad gyakorlás a létrán kívül, írás és szív nélkül.
  Hangeffektek (kapcsolható).
- **Tanulás Millyvel**: egyből a chat (`tutStart`), tetején Megértés és Memorizálás (`tutGo`), kilépéskor vissza a chatbe (`ui.tutRet`). A két út haladása párhuzamos: az aktív az `n.ladder`-ben, a másik félretéve (`und.lad`, `und.okd`); az anyag akkor kész, ha minden elkezdett út kész (`undBal`).
- **Megértés út** (`und…` függvények, tárolás: `n.und`, a jegyzettel szinkronizálódik): szakaszonként olvasás → felidézés → ellenőrzés (50% alatt újraolvasás, legfeljebb egyszer) → kérdések; a fejezet végén fogalmak szó szerint, évszámok, vázlatépítő, dolgozat (80%-tól kész).
  - `n.und`: `way` ('ert' | 'szo'), `parts` (szakaszok állapota, pontjai), `q` (kérdések), `fog`, `ev`, `asked` (korábbi dolgozatkérdések), `ex` (dolgozateredmény), `lad` (a szó szerinti létra félretett állása).
  - **Forrás**: az AI sorszámozott mondatokat kap és csak sorszámmal hivatkozhat; forrás nélküli feladat nem jöhet létre, és ha a mondat eltűnik a jegyzetből, a feladat sem jelenik meg. A kérdéseket külön AI-kör ellenőrzi.
  - A kérdésekből a `makeCards` készít kártyát (`undCards`, azonosító: `u…`), a tanulás közbeni első válasz számít első ismétlésnek.
- **Próbadolgozat**: ugyanaz a dolgozat mindkét úton (blokk, dokumentum, mappa), választható típusokkal, felülbírálható javítással.
- **Extra a létra alján**: Felidézés, Beszélgetés Millyvel, Próbadolgozat.
- **A chat**: blokkra, dokumentumra vagy mappára; kizárólag az anyagból válaszol, minden állításnál forrásmegjelöléssel (koppintva megnyílik a jegyzet a kijelölt idézettel); sorban halad (magyarázat → kikérdezés → Feynman → következő rész); kép, PDF, szöveg csatolható; a beszélgetés és a haladás az anyagon tárolódik és szinkronizálódik.
- **Mellékletek**: kép és PDF a jegyzetben (📎), appon belüli kamera több oldalhoz (📷). Milly kiolvassa a szöveget a jegyzetbe (szöveges PDF-nél helyben, pdf.js), „Átnézendő” jelöléssel; átnézés nélkül nem indul a tanulási létra. Képek tömörítve szinkronizálva (users/<uid>/memoblobs), PDF eredetije csak a feltöltő eszközön (IndexedDB).
- **Lapszkennelés** (`scanOpen`): kiolvasás előtt lapkeresés, perspektíva-kiegyenesítés, automatikus állás (0/90/180/270) és dőlés, háttér-kiegyenlítés; könyvtár nélkül, helyben. Csak a kivágott lap tárolódik.
- **Átnézés nézet**: kép/PDF és szöveg egymás mellett, oda-vissza kiemeléssel. A szavak helyét helyben tesseract.js (hun, jsDelivr) adja, PDF-nél a szövegréteg; az eltérések pirosan aláhúzva. A helyek eszközönként gyorsítótárazva (IndexedDB, `pos1:`). A könyvfotók mellékletként a fejezetekhez kerülnek.
- **Tananyag**: mappán belüli saját sorrend (tartalomjegyzék, a később hozzáadottak a végére), különben számozás szerint. **Tananyag beolvasása**: könyvfotókból (Milly olvassa ki, a tartalomjegyzék sorrendjében) vagy bemásolt szövegből fejezetenként jegyzet; „Átnézendő” jelölés.
- **Könyvek**: könyvcsomag (`MemoMillBook` JSON) a Beállítások visszatöltő gombjával; leckék, oldalképek és a szavak helye együtt jön. „Mutasd a könyvben” a forrásnál, a kártyák hátulján és Milly válaszainál: megnyitja a befotózott oldalt, és sárgával jelöli a részt. Kártyánál a sor végi `[197. o.]` a forrásoldal.
- Jogesetek és tesztek: a könyvcsomaggal betöltött jogesetek (saját válasz, Milly értékelése, megoldás forrással) és tesztek (egy jó válasz, igaz–hamis, relációanalízis), elrontottak ismétlése, vizsgapróba. A mappán vagy a lecke jegyzetén a „Jogesetek és tesztek” gomb nyitja.
- **Bemutató és útmutató**: első indításkor Milly animáltan végigvezet; Első lépések lista a főoldalon; helyzeti tippek; a Beállításokból újra indítható. Részletes útmutató: `guide.html` (az APK-ban is).
- **Vizsgaterv**: a főoldali widgetről („Teljes terv”) és a dokumentum vizsga-chipjéről nyílik; napokra bontva mutatja a vizsgáig, mit kell tanulni és ismételni, minden nap a mai naptól újraszámolva.
  Szívek: bekezdésenként az első hiba figyelmeztet, a második egy szívbe kerül; 3 szív elfogyása egy szint visszaesés. A következő szint 80%-tól nyílik (Sorbarendezésnél és a 80% alatti köröknél −1 szív). Teljesített szintek gyakorlásként újrajátszhatók; az eredmény (utolsó, legjobb, dátum) szintenként mentődik és szinkronizálódik. A közös darabolás a „2. §”, „(1)”, „a)” jelöléseket egy egységként kezeli, a gondolatjelet külön.
  Bekezdésenként az első hiba figyelmeztet, a második egy szívbe kerül és a bekezdés újraindul. 3 szív fogyása után egy fokozattal vissza, és az a fokozat újra zárolódik.
- **Szöveg ismétlése** (2. fázis): vak gépelés 2 élettel; ha mindkettő elfogy, vissza a tanulásba (Gépelés – közepes).
- **Mesterfázis** (3.): ha a szöveg 21 napja stabil, vagy a vizsga 7 napon belül van: 1 élet; bukás után aznap még egyszer előjön.
- Gépelésnél az elírás (egy betű eltérés vagy felcserélés) elfogadott; a hossztól és a fokozattól függ. Számoknál nincs tűrés.
- **Kártyák:** Sikerült / Nem sikerült. Új kártya mindig másnap jön újra, az elrontott a kör végén és másnap is.
- **Hibatérkép:** a gyakran elrontott szavak színesek a dokumentumban, és a kezdőbetűs fokozatokban mindig rejtettek.

## Android-app

Minden `main`-re feltöltés után a GitHub Actions lefordítja az APK-t. Telefonon ezt a linket nyisd meg:

https://github.com/tpatrikjanos-create/MemoMill/releases/latest/download/MemoMill.apk

Az APK a webes appot beágyazva tartalmazza, így net nélkül is indul (a szinkronhoz és az AI-hoz net kell).
Az aláíró kulcs (`android/memomill.jks`) csak az oldaltelepítéshez van, Play Store-hoz újat kell készíteni.

### Alkalmazászár
Beállítások → Alkalmazászár. Kapcsold be a „MemoMill alkalmazászár” szolgáltatást a Kisegítő lehetőségekben,
jelöld ki a zárolt appokat (a TikTok, Instagram, YouTube stb. alapból ki van jelölve).

## Megjelenés
- 7 téma (Aurora, Fehér, Fekete, Malomvíz, Grafit és lime, Éjkék és korall, Erdő és arany), eszközönként a Beállítások › Megjelenés alatt; követheti a rendszer világos/sötét módját. Mattüveg hatás és Milly-animációk kikapcsolhatók.
- Kereső és parancsmenü: `Ctrl F` (jobb felső gomb). Gyorsbillentyűk: `Ctrl Enter` tanulás folytatása, `Alt R` ismétlés, `Alt N` új jegyzet, `Alt M` Milly, `Alt 1–4` fülek, `Ctrl Z` visszavonás törlés után.
- Kezdőoldal: vizsga-visszaszámlálók, mai tanulási sor, lapozható vizsgaterv-widget, összecsukható statisztika.
- Android 13+: prediktív vissza-gesztus.

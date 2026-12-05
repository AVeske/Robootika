# Nutikad Lahendused

## 26.09.2026

1. Loodi `atom_page.md`, mis kirjeldab AtomS3R-i veebiliidese ja tähevaliku arendust.
   - Dokumenteeritud on captive portal, ekraani testnupp ning Atomi nupuga tähtede A–Z valimine.
   - Kirjas on ka valitud tähe saatmine tööjaama üle WiFi või COM-pordi kaudu.

## 30.09.2026

1. Täiendati pildiserveri põhifunktsioone.
   - Lisati ekraanikuva ja tähe valimise ning saatmise loogika jaoks lähte- ja päisefailid.
   - Uuendati põhifailivara, et toetada pildi käsitlemist ja saatmise töövoogu.
2. Seadme põhifunktsionaalsus laienes märgatavalt ning projektist sai toimiv ESP-ekraaniserver.


## 03.10.2026

1. Loodi `letter_writer.md`, mis kirjeldab projekti käivitamist ja tähe robotiga kirjutamise töövoogu.
   - Juhend sisaldab MG400 ja AtomS3R-i seadistamist ning PlatformIO abil püsivara ehitamist ja üleslaadimist.
   - Dokumenteeritud on tähtede API kaudu vastuvõtmine, tähtede koordinaadid, roboti kirjutamisloogika ja järjekord.
   - Kirjas on ka COM-pordi kasutamine `letter_station.py` tööriistaga ning robotiga kirjutamise kõrguse katsetamine.
2. Ühendati saatmisloogika API-põhise ühendusteega.
3. Süsteemi saab kasutada välise API-ühenduse kaudu, mitte ainult kohaliku või sisemise käsitlusega.
4. Lisati COM-pordi tugi ja täiendati saatmisloogikat.
   - Lisati Pythoni abitööriist tähejaama juhtimiseks.
   - Uuendati uue funktsionaalsusega seotud Git ignore'i ja konfiguratsiooni.
5. Projekt toetab nüüd COM/serial-pordi kaudu suhtlust ning sisaldab hostarvutist jaama haldamise tööriistu.








## 24.10.2026

- Failid paigutati laborijuhendi kaustajaotuse järgi; README-sse lisati otselingid.
- Dokumentatsioon on `docs/` all. Programmi- ja veebikoodi sisu ei muudetud.
- Kõrvalrepo püsivara põhjal täiendati `docs/atom_page.md`: lehe osad, nupud, API teed, salvestamine ja katsejuhis.

- **ÜldResult (`cd4b5b8`, `88e4d1b`).** Lisati `AtomS3_Pildi_edastamine_ja_kuvamine_1.MOV`, `AtomS3_Pildi_edastamine_ja_kuvamine_2.MOV` ja `MG400_Tahtede_joonistamine.MOV` kausta `ÜldResult/Lab1&2/`. Täiendati [ühiskatse kirjeldust](../../ÜldResult/Lab1&2/Kirjeldus.md): seal on kirjas Atomi pildikuva, veebist saadetud tähtede joonistamine ning otse seadmest saadetud H. Samas kirjeldatakse vetruva pastakahoidiku käitumist.
- **Failide leitavus (`88e4d1b`).** `atom_page.md` ja `letter_writer.md` viidi `docs/` alla ning lisati labori ja aine README-de lingid. `src/`, `firmware/` ja `data/` README-d selgitavad väliste projektide ning asendifaili asukohta.
- **Atomi lehe kirjeldus (`88e4d1b`).** Dokument koondab pildipesad, eelvaate, pildi saatmise, nupužestid ja `TEST DISPLAY` testi ning kirjeldab nende kontrollimist.



## 25.10.2026 — videokatsete filmimine

- Filmiti Atomi sisendist ja veebilehelt saadetud tähtede joonistamist MG400 robotiga ning vetruva pastakahoidiku tööd. [Tähtede joonistamise video](../../ÜldResult/Lab1&2/1_Tähtede_joonistamine/tahtede_joonistamine.mp4).
- Filmiti pildi edastamist veebilehelt Atomi ekraanile. [Pildi edastamise video 1](../../ÜldResult/Lab1&2/2_Pildi_edastamine_ja_kuvamine/pildi_edastamine_1.mp4). [Pildi edastamise video 2](../../ÜldResult/Lab1&2/2_Pildi_edastamine_ja_kuvamine/pildi_edastamine_2.mp4).
- Filmiti eseme haaramist vaakumhaaratsiga, liigutamist õpetatud asendite vahel ja asetamist teise pessa. [Esemete teisaldamise video](../../ÜldResult/Lab1&2/4_Esemete_teisaldamine/esemete_teisaldamine.mp4).


## 14.11.2026

### Tähekanali kontroll
- **Katse:** saatsime tähti Atomi ja tööjaama vahel üle ASUS-i võrgu ning edastasime need MG400 robotile.
- **Tulemus:** tähtede saatmine ja joonistamine õnnestus.


## 05.12.2026

### 1. Matrixi kalibreerimine

**Ruudustiku ja koordinaatide kontroll.** Vaatasime üle MG400 projekti README, `matrix.js` ja `matrix.json` failid. Selgus, et kasutajaliideses on 70 lahtrit ning lahtri ID koosneb rea ja veeru numbrist. Esimene rida ning lahtrid 7-1 ja 7-10 on liikumiseks keelatud. Olemasolev seadistatud lahter 2-5 sisaldas näidiskoordinaate, mistõttu neid ei kasutatud kalibreerimisel.

Kontrollisime ka roboti Home-asendi ja XYZ/R koordinaatide erinevust. Kuna ruudustik oli roboti aluse suhtes jäigalt fikseeritud, otsustasime mõõta referentspunkte ja arvutada ülejäänud lahtrite koordinaadid. Koordinaatide korduvkasutus eeldab sama tööriista, koordinaatraami ja orientatsiooni.

**Referentspunktide mõõtmine.** Esmalt mõõtsime lahtri 2-2 keskpunkti kõrgusel Z = -135 mm, seejärel tõstsime tööriista 15 mm võrra kõrgemale. Ülejäänud mõõtmised tegime samal kontrollkõrgusel Z = -120 mm.
- **Katse:** kontrollisime 7 × 10 ruudustiku ülesehitust ja mõõtsime käsitsi viie lahtri keskpunktid. Ruudustik oli roboti aluse suhtes fikseeritud.

| Lahter | X (mm) | Y (mm) | Z (mm) |
|---|---:|---:|---:|
| 2-2 | 186 | -147 | -120 |
| 2-8 | 189 | 106 | -120 |
| 6-2 | 355 | -147 | -120 |
| 6-8 | 357 | 106 | -120 |
| 4-5 | 271 | -21 | -120 |

- **Tulemus:** koostasime kõigi 70 lahtri koordinaatide JSON-faili, milles 5 punkti olid mõõdetud ja 65 arvutatud. Sõltumatu kontrollpunkti 4-5 arvutuslik erinevus mõõdetud asendist oli ligikaudu 0,90 mm. Mõõtmisel kasutati orientatsiooni R = -160°.
- Kolme esimese referentspunkti põhjal ennustasime lahtri 6-8 asukohaks (358; 106; -120) mm. Tegelik mõõtmine erines X-teljel 1 mm võrra, Y- ja Z-teljel erinevust ei olnud. Nelja punkti mudeli põhjal kujunes reasammuks 42,125 mm ning veerusammuks ligikaudu 42,17 mm Y-teljel ja 0,42 mm X-teljel. Viienda kontrollpunkti 4-5 mõõtmine kinnitas mudeli sobivust.

**Automaatliikumise kontroll.** Koordinaadifailis jätsime algselt kõik lahtrid olekusse `configured: false` ning aktiveerisime katsetamiseks valitud lahtrid ükshaaval. JSON salvestab XYZ, kuid mitte R-orientatsiooni.

- **Katse:** kontrollisime valitud lahtritesse automaatset liikumist ja koordinaatide visuaalset sobivust (4-5, 5-3, 7-7, 3-3, 3-9, 6-9, 7-3).
- **Tulemus:** kõigi seitsme lahtri kohta saime positiivse visuaalse tagasiside. Kõigi 70 lahtri täpsust ja liikumisteekondade ohutust eraldi ei kontrollitud.

- Esimesena proovisime käsitsi mõõdetud lahtrit 4-5. Seejärel kontrollisime arvutuslikke lahtrite 5-3 ja 7-7 koordinaate ning veel nelja eri piirkonnas paiknevat lahtrit. Lahtri 5-3 puhul langetasime tööriista täpsema visuaalse kontrolli jaoks.

### 2. Eseme haaramine, tõstmine ja asetamine
- **Ettevalmistus:** määrasime lähtekohaks lahtri 5-4 ja sihtkohaks lahtri 4-5. Salvestasime neli tööasendit faili `data/positions.json`.

| Asend | X (mm) | Y (mm) | Z (mm) |
|---|---:|---:|---:|
| `above_source` | 313,46 | -62,67 | -100 |
| `source` | 313,46 | -62,67 | -130 |
| `above_finished` | 271 | -21 | -100 |
| `finished` | 271 | -21 | -130 |

- Töö- ja tõsteasendi kõrguste vahe oli 30 mm. Liikumisjärjestus oli `above_source` → `source` → vaakum sisse → `above_source` → `above_finished` → `finished` → puhumine ja pump välja → `above_finished`.
- **Katse:** tegime ühe täieliku ülekandekatse 10% kiirusel ning kümme üles-alla kordust 20% kiirusel.
- **Tulemus:** esmane ülekanne ja kõik üles-alla kordused õnnestusid. Esimese katse esimese ja viimase liikumiskäsu vahe oli logi järgi 20 sekundit. Seejärel tehtud 20% kiirusega korduste logis esinesid peamiselt `above_finished` ja `finished` käsud, mistõttu käsitlesime neid eraldi eelkatsetena, mitte täielike ülekannetena. Neid ei arvestatud lõplikku katseseeriasse.
- **Katse:** tegime kümme täielikku eseme haaramise, tõstmise, transpordi ja asetamise katset 20% kiirusel.
- **Tulemus:** kõik 10 katset õnnestusid. Ese jõudis lähtekohast sihtkohta ja vabastati. Tulemused salvestati faili `docs/pick_test.csv` kasutaja vaatluse põhjal; lõpliku seeria eraldi masinalogi ei esitatud.

### 3. Atomi ja MG400 vahelise latentsuse mõõtmine

**Mõõtmise ettevalmistamine.** Labori nõue oli koguda 30 nupuvajutuse kohta kolm ajatemplit:

- `t1` – Atomi HTTP POST päringu alustamine;
- `t2` – päringu vastuvõtmine tööjaamas;
- `t3` – esimese robotiliikumise funktsiooni väljakutse algus.

Muutsime faile `letter_sender.cpp`, `letter_api.py` ja `letter_queue.py`. Lisasime katse järjekorranumbri, ajatemplite salvestamise ja eraldi mõõtmisrežiimi. Kuna Atomi `millis()` ja tööjaama kell ei ole otse võrreldavad, kasutasime kolme HTTP-sünkroonimispäringu seast väikseima RTT-ga päringut. Mõõtmisrežiimis kasutasime fikseeritud joonistamise alguspunkti, et korduvad tähed ei nihkuks tööalast välja.

Python-failide süntaksikontroll ja isoleeritud tarkvaratestid õnnestusid. Atomi serveriaadress muudeti väärtuseks `http://192.168.50.46:8000`, mis vastas tööjaama ASUS-i võrgu aadressile. PlatformIO Build ja Upload õnnestusid ning Serial Monitor kinnitas WiFi-ühenduse.

**Esimesed proovikatsed ja tõrgete lahendamine.**
Esimesed kolm C-tähe saatmist lõppesid veaga, kuid mõõtmisandmed salvestusid.

| Katse | Atom → jaam (ms) | Jaam → liikumiskutse (ms) | Tulemus |
|---|---:|---:|---|
| 1 | 12,021 | 90,839 | Robot ei olnud ühendatud. |
| 2 | 14,856 | 52,002 | Viga, täpne põhjus kinnitamata. |
| 3 | 11,822 | 171,754 | Liikumiskäsk aegus (`move timed out`). |

Esimesel katsel sai Atom HTTP 202 vastuse, kuid robot ei olnud ühendatud. Kohandasime `robot_writer.py` ja `letter_queue.py` testikoordinaate: alguspunkt X = 271 mm, Y = -21 mm, R = -116°, pliiats üleval Z = -100 mm ja pliiats all Z = -110 mm. Tavarežiimi koordinaadid jäid muutmata.

Kontrollisime roboti Etherneti ühendust: pingile vastas 4/4 päringut, paketikadu oli 0% ning vastuseaeg alla 1 ms. API kinnitas, et robot oli ühendatud ja lubatud. Kolmanda katse järel jäi robot aga asendisse Z ≈ -110 mm, kuigi siht oli -100 mm.

Lähtekoodi ja roboti oleku kontrollimisel selgus, et `servo_active` oli `False`. See oli tõenäoline põhjus, miks robot ei liikunud soovitud sihtpunkti. Viisime roboti käsitsi pliiats-üleval algusasendisse ning kontrollisime uuesti olekut. Servojuhtimine oli taastunud (`servo_active=True`) ja tegelik asend vastas sihtpunktile.

**Esimene edukas katse.** Saatsime uuesti C-tähe. Robot kirjutas tähe edukalt ning logis salvestus `done`. Atom → jaam viide oli 16,027 ms ja jaam → esimese liikumiskutse viide 55,463 ms, kokku 71,490 ms. Kolm varasemat veaga katset jätsime diagnostilisse toorlogisse.

**Lõplik mõõtmisseeria.**
- **Katse:** kogusime kokku 35 latentsuskatset, millest 32 lõppesid olekuga `done` ja 3 veaga. Lõppstatistikasse valisime esimesed 30 edukat katset (algsed katsed 4–33). Kaks viimast edukat katset jäid lisakatseteks. Kontrollisime, et kõigil valitud ridadel olid kolm UTC-ajatemplit ja kaks positiivset viiteväärtust.

| Mõõdetud etapp | Keskmine (ms) | Maksimum (ms) |
|---|---:|---:|
| Atom → tööjaam | 15,250 | 44,848 |
| Tööjaam → esimese `move_to` väljakutse algus | 86,344 | 172,573 |

- **Tulemus:** kahe etapi keskmine kogulatentsus oli 101,594 ms. Kellasünkroonimise keskmine RTT oli 23,867 ms. Tulemused salvestati faili `docs/latency.csv`. Esimese etapi mõõtmine sõltub kellasünkroonimise täpsusest; teine etapp ei mõõda roboti füüsilise liikumise algust ega tähe kirjutamise kestust. Kõigi edukate kirjete füüsilist joonistamist eraldi ei kinnitatud.

### 4. Atomi tähtede valiku piiramine

Õppejõu tagasiside kohaselt pidi Atom kuvama mittetoetatud tähe korral veateate või võimaldama valida ainult MG400 toetatud tähti. Valisime teise lahenduse. Kontrollisime `mg400/letters.py` sõnastikku `LETTERS`, milles oli üheksa toetatud tähte. Atomi olemasolev nupuloogika kasutas lühivajutusel `nextLetter()` ja pikal vajutusel `queueStationLetter(letter)`.

Lisasime `main.cpp` faili toetatud tähtede kontrolli, mis jätab kerimisel mittetoetatud tähed vahele ning takistab nende saatmist. WiFi- ja HTTP-saatmise loogikat ega MG400 serverit ei muudetud.
- **Tulemus:** toetatud tähed on A, B, C, D, E, H, I, S ja T. 

### 5. MG400 digitaalväljundite (DO) kontroll

Enne praktilisi katseid kontrollisime töötava serveri `/api/config` ja `/api/status` päringutega väljundite seadistust ning roboti algolekut. Server tagastas `suck_do=2`, `blow_do=1`, `digital_out=0`, `pump_mode=off` ja `error=False`. See kinnitas tarkvaralise konfiguratsiooni ja pumba väljalülitatud algoleku.

Praktilised katsed tegime robotit liigutamata, kasutades olemasolevaid juhtlehe pumbanuppe. Kõigepealt kontrollisime vaakumit ja selle väljalülitamist, seejärel puhumist ja selle väljalülitamist.
- **Katse:** kontrollisime töötava serveri konfiguratsiooni ning katsetasime juhtlehe kaudu vaakumi ja puhumise sisse- ja väljalülitamist.

| Funktsioon | Väljund | Tulemus |
|---|---|---|
| Vaakum (`Suck`) | DO2 | Vaakum käivitus ja `Off` peatas selle. |
| Puhumine (`Blow`) | DO1 | Puhumine käivitus ja `Off` peatas selle. |
| Lõplik olekukontroll | DO1 ja DO2 | `digital_out=0`, `pump_mode=off`, vead puudusid. |

- **Tulemus:** mõlemad pumbafunktsioonid töötasid ning väljundid jäid pärast katset välja. Eraldi elektrilist klemmimõõtmist ei tehtud. Tulemused dokumenteeriti failis `docs/do_control.md`.

### 6. Dokumentatsioon

Koostasime toetatud tähtede ja tähekanali kirjeldused, aadressiplaani, komponentide loetelu, digitaalväljundite kontrolli ning draw.io skeemi. Säilitasime mõõtmistabelid ja varasemate katsete logid.


Dokumentatsioonis fikseerisime järgmise aadressiplaani: Atom `192.168.50.26`, tööjaama WiFi `192.168.50.46:8000`, tööjaama Ethernet `192.168.1.50`, MG400 `192.168.1.6` ning ASUS LAN `192.168.50.1`.

### 7. Kokkuvõte

Matrixi koordinaadimudel koostati ja kontrolliti valitud lahtrites. Eseme täieliku ülekandmise katseseeria õnnestus 10/10 korral ning latentsuse lõpparuandesse koguti 30 edukat kirjet. Vaakumi ja puhumise funktsionaalne kontroll õnnestus. Atomi piiratud tähevaliku koodimuudatus tehti, kuid selle eraldi riistvaraline kerimiskatse jäi veel kinnitamata.

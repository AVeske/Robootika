# Labor 1 – failide seis ja latentsusmõõtmise juhis

**Seis 05.12.2026**

- `data/positions.json`: nelja haaramis-/tõstmis-/asetamispositsiooni XYZ/R väärtused olemas. Allika `5-4` XY on Matrixi mudelist arvutatud; sihtpunkti `4-5` XY käsitsi mõõdetud. Kasutaja kinnitas toimivat 10% proovitsüklit ja 10 täielikku 20% ülekannet. Teiste liikumisteekondade ohutust see ei kinnita.
- `docs/pick_test.csv`: **10/10 täielikku ülekannet 20% kiirusel**, iga katse kasutaja sõnul edukas (lähtekoht `5-4`, sihtkoht `4-5`). Uue lõppseeria individuaalset masinalogi ei ole esitatud.
- `docs/pick_test_eelkatsed.csv`, `.md` ning kaks logi `.txt`: ajaloolised üks 10% täistsükkel ja 20% üles-alla kordused; need ei asenda kehtivat lõppseeriat.
- `docs/latency.csv`: **30 mõõtmist tegemata**. Iga rea kolm ajatemplit on praegu tühjad.

## 30 Atomi nupuvajutust (`docs/latency.csv`)

Juhend nõuab iga vajutuse kohta:

1. `atom_saadetud` – aeg, mil Atom saatis tähe sõnumi.
2. `jaam_sai` – aeg, mil jaam selle sama sõnumi vastu võttis.
3. `jaam_robot_esimene_kask` – aeg, mil jaam saatis robotile selle sõnumi esimese liikumiskäsu (mitte liikumise lõpphetk).

Kasuta sama sõnumi identifikaatorit/katse numbrit kõigi kolme ajatembli sidumiseks; Atomi ja jaama kellad peavad olema sünkroonis või ajavahe kalibreeritud. Atomi `millis()` ja jaama ISO kuupäeva/kellaaega ei tohi otse lahutada.

- `atom_jaam_ms = (jaam_sai − atom_saadetud)` ms
- `jaam_robot_ms = (jaam_robot_esimene_kask − jaam_sai)` ms

Pärast 30 tegelikku mõõtmist arvuta **mõlema hüppe keskmine ja maksimum**. Ära täida puuduvaid ajatempleid väljamõeldud väärtuste või nullidega. MG400 veebilehe `Recall` logi ei asenda Atomi/jaama kolme ajatemplit.

## Ohutus

Roboti liikumise ajal peab tööala olema vaba, trajektoor füüsiliselt kontrollitud ning hädastopp kättesaadav. Z=−100 mm on katses kasutatud tõstekõrgus ja Z=−130 mm haaramis-/asetuskõrgus; need ei ole universaalsed ohutud väärtused.

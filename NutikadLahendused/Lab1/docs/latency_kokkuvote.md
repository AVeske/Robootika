# Labor 1 – 30 latentsuskatse tulemused

**Kuupäev:** 05.12.2026  
**Katse:** AtomS3R → MG400 jaam (Flask) → esimese robotiliikumisfunktsiooni väljakutse  
**Saadetud täht:** C  
**Tulemus:** nõutud 30 edukat katset on koos.

## Andmete valik ja terviklus

Kasutaja esitatud algne mõõtmisfail on `lab1_latency_measured.csv`. See sisaldab **35** nummerdatud katset (1–35): **32 `done`** ja **3 `error`**. Veaga katsed **1–3** jäeti lõpparvestusest välja. Põhitabelisse `docs/latency.csv` võeti **30 esimest edukat katset, algsed numbrid 4–33**. Ülejäänud edukad katsed **34–35** säilitati lisamõõtmistena algses toorlogis.

Lõplikus tabelis on loend `vajutus_nr` **1–30**, kuid iga rea veerus `markus` on säilitatud tegelik lähtekatse number (`algne_katse`) ja sünkroonimispäringu `sync_rtt_ms`. Katsete numbrid algses logis on järjestikused ja unikaalsed; valitud 30 reas on kõik kolm ajatemplit ja mõlemad viivituse väärtused olemas ning positiivsed. Kõik 30 valitud katset on tähistatud `done`.

## Latentsuse kokkuvõte (30 edukat katset)

| Etapp | Keskmine | Maksimum | Maksimumi algne katse nr |
|---|---:|---:|---:|
| Atom → jaam | **15.250 ms** | **44.848 ms** | 25 |
| Jaam → esimese `move_to` väljakutse algus | **86.344 ms** | **172.573 ms** | 11 |

Kahe etapi summa keskmine on **101.594 ms**. See näitab aega Atomi mõõdetud saatmishetkest esimese robotiliikumisfunktsiooni väljakutse alguseni; **see ei ole C-tähe kirjutamise kogukestus**. Sünkroonimispäringute keskmine RTT 30 katse põhjal on **23.867 ms**.

## Ajatemplite tähendus ja meetodi piirangud

1. `atom_saadetud` – Atomi saatmishetk, arvutatud Atomil mõõdetud `millis()` ja jaama kellaga tehtud HTTP-sünkroonimise põhjal; UTC ISO-ajavormingus. See on **ligikaudne** UTC-aeg.
2. `jaam_sai` – jaama Flaski `/api/letter` päringu vastuvõtmise ajatempel, UTC.
3. `jaam_robot_esimene_kask` – ajahetk **vahetult enne esimest `move_function` / `move_to` väljakutset** kirjutamisjärjekorras, UTC. See ei kinnita iseseisvalt käsu robotikontrollerini jõudmist ega roboti liikumise algust.

`atom_jaam_ms` on sõltuv Atomi ja jaama kellade ligikaudsest sünkroonimisest ning võrgu ebasümmeetriast. `jaam_robot_ms` mõõdab jaama sees kulunud aega kuni esimese liikumisfunktsiooni väljakutseni ning hõlmab sealhulgas järjekorra- ja rakendustöötlust. Ajatemplid on ISO-vormingus millisekundilise kuvamistäpsusega, mõõdetud viivitused on talletatud kolme kümnendkohaga; nende kahe lihtne ümberarvutus võib ümardamise tõttu veidi erineda.

Kõik 30 valitud rida on programmi järgi `done`. Kasutaja kinnitas eraldi esimese eduka katse (algne nr 4) puhul, et robot kirjutas tähe päriselt. Ülejäänud katsete tegelikku füüsilist tulemust ei ole selles vestluses ükshaaval eraldi üle kinnitatud; nende `done` staatus pärineb robotikirjutaja logikast.

## Katse seadistus

- Atom: WiFi `AtomAsus_2G`, IP `192.168.50.26`.
- Jaama server: `http://192.168.50.46:8000`, MG400 ühendus läbi Etherneti (`192.168.1.6`).
- Testi algus: `X=271`, `Y=-21`, `Z=-100` (pliiats üleval), `R=-116` (seadistuse väärtus).
- Testi kirjutamiskõrgus: `Z=-110` (pliiats all).
- C-tähe arvutatud XY-punktide vahemik: `X=247…271 mm`, `Y=-21…-5 mm`.
- Viimane kasutaja kinnitatud kiirussuhe enne katseid: 10%; kogu seeria jooksul muutumatust ei kontrollitud sõltumatult.

## Failid ja paigaldamine

- `smart-solutions/lab1/docs/latency.csv` – lõplik **30 reaga**, algse laborimalli **8 veeruga** tabel; see fail paiguta vastavasse repo kausta.
- `smart-solutions/lab1/docs/latency_kokkuvote.md` – arvutused, meetod ja tulemuste tõlgendamine.
- `smart-solutions/lab1/docs/latency_toorandmed_2026-12-05.csv` – **muutmata** 35 katse toorlogi (sealhulgas vead ja lisakatsed); säilita tõendusmaterjalina.

**Aritmeetika:** kõik keskmised ja maksimumid on arvutatud ainult lõpparvestuse 30 `done` reast (algne katse nr 4–33), mitte kogu toorlogist.

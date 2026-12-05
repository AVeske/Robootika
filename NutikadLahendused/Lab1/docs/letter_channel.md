# Tähe edastuskanal – Atom → jaam → MG400 (Labor 1)

## Töötav lahendus

AtomS3R (`192.168.50.26`) ja jaam / sülearvuti (`192.168.50.46`) on ASUS-i WiFi-võrgus `192.168.50.0/24`. Jaam juhib MG400 robotit eraldi Etherneti liidese kaudu (`192.168.1.50` → `192.168.1.6`).

```text
AtomS3R (WiFi) → ASUS LAN → Station (Flask :8000) → Ethernet → MG400
                    HTTP POST /api/letter             liikumiskäsud
```

### Nupu ja HTTP-sõnumi protokoll
- Lühike BtnA vajutus vahetab valitud tähte.
- Pikk BtnA vajutus saadab ühe HTTP `POST` päringu aadressile `http://192.168.50.46:8000/api/letter`.
- Tavaline JSON: `{"letter":"C"}`. Vajadusel lisandub `id` (töö identifikaator).
- Latentsustesti ajal lisandusid väljad `latency_seq`, `t1_atom_ms`, `t1_station_ms`, `sync_rtt_ms`.
- HTTP vastus **202 Accepted** kinnitab ainult järjekorda võtmist.
- Jaama järjekorra töötleja kutsub `write_plan` ja roboti `move_to`; tulemus raporteeritakse eraldi. `done` ja `error` eristatakse.
- Tundmatule tähele vastab jaama valideerimine veaga; seda tähte robotile täitmiseks ei anta.

## Tõrked ja käitumine
| Olukord | Käitumine / soovitus |
|---|---|
| Atom ei leia WiFi-t või jaama | HTTP saatmine ei õnnestu; mitte käsitleda tähe kirjutamisena |
| Jaam tagastab 202 | Järjekorda võetud, robotitöö lõppu veel ei tea |
| Mittetoetatud täht | Jaam lükkab tagasi; Atom peab lubama valida ainult olemasolevaid tähti |
| MG400 pole ühendatud või servo pole aktiivne | Töö võib lõppeda `error`; vältida järgmiste tööde kuhjamist |
| MG400 kirjutab edukalt | Töö tulemuseks `done` |

## Labori 1 latentsusmõõtmine (05.12.2026)

Algne logi sisaldas **35** katset: **32 `done`**, **3 `error`**. Labori lõpptabelisse valiti esimesed **30 edukat** katset (algsed järjekorranumbrid 4–33). Kõik olid C-tähe saatmised.

| Etapp | Keskmine | Maksimum |
|---|---:|---:|
| Atom → jaam | 15,250 ms | 44,848 ms |
| Jaam → esimese `move_to` väljakutse algus | 86,344 ms | 172,573 ms |

Nõutud kolm ajatemplit: Atom saatis (`t1`), jaam sai (`t2`), jaam alustas esimese liikumisfunktsiooni väljakutset (`t3`). Esimene etapp sõltub võrgupõhisest kellasünkroonist ja on hinnanguline; `t3` ei ole robotikontrolleri vastuvõtukinnitus ega kogu tähe kirjutamise kestus.

Tõendid: [`latency.csv`](latency.csv), [`latency_kokkuvote.md`](latency_kokkuvote.md), [`latency_toorandmed_2026-12-05.csv`](latency_toorandmed_2026-12-05.csv).

## Kontroll
- [x] Atom ühendatud ASUS-i WiFi-sse; `192.168.50.26`.
- [x] Stationi `/api/latency/time` vastas aadressil `192.168.50.46:8000`.
- [x] Atom sai C-tähe POST-ile `HTTP 202`.
- [x] MG400 kirjutas C-tähe päriselt vähemalt ühes eraldi kinnitatud proovis.
- [x] Lõplikus tabelis 30 `done` kirjet kolme ajatempliga.

# Labor 1 aadressiplaan

**Seis: 05.12.2026.** Jaama rollis on ajutiselt isiklik sülearvuti. Aadressid dokumenteerivad tegelikult kasutatud võrgulahendust, mitte algset Atomi AP-lahendust.

| Seade / liides | IPv4 / võrk | Määramise viis | Ühendus ja roll |
|---|---|---|---|
| ASUS RT-BE58U LAN | `192.168.50.1/24` | Ruuteri LAN-i seadistus | WiFi võrgu lüüs ja DHCP server |
| Station (sülearvuti) WiFi | `192.168.50.46/24` | ASUS DHCP reserveering | Flask API, port `8000`; vaikimisi lüüs `192.168.50.1` |
| AtomS3R | `192.168.50.26/24` | ASUS DHCP reserveering | WiFi `AtomAsus_2G` (2,4 GHz), tähe saatja |
| Station Ethernet 2 | `192.168.1.50/24` | Käsitsi staatiline IP | Otsekaabel MG400 robotiga, **ilma** vaikimisi lüüsita |
| MG400 | `192.168.1.6/24` | Roboti enda seadistus | Roboti juhtimisühendus |
| AtomS3R enda AP | `192.168.4.1/24` | Atomi AP seadistus | `AtomFramer` varuvõrk; **praegune** tähekanal seda ei kasuta |

**Lisateave:** XIAO kaameramooduli reserveeritud IP on `192.168.50.36/24`, kuid see ei osale Labor 1 tähe saatmise kanalis. ASUS-i WAN `172.26.0.82/23` kuulub kooli võrku, mitte Labor 1 sisemisse robotialamvõrku.

## Liikluseteed

1. **Atom → jaam:** `192.168.50.26` → `192.168.50.46:8000`, ASUS LAN-i WiFi kaudu, HTTP `POST /api/letter`.
2. **Jaam → robot:** sülearvuti Ethernet `192.168.1.50` → MG400 `192.168.1.6`, otseühendus. Roboti võrk ei vaja ASUS-i kaudu ruutimist.
3. **Jaama enda juhtleht:** `http://127.0.0.1:8000` või `http://192.168.50.46:8000`.

## Kontrollide tulemused
- 05.12.2026 Atom Serial Monitor: `WiFi connected`, `IP 192.168.50.26`.
- 05.12.2026 jaama Flask-server vastas `http://192.168.50.46:8000/api/latency/time`.
- 05.12.2026 jaamast `ping 192.168.1.6`: 4/4 vastust, kadu 0%, vähem kui 1 ms.
- 05.12.2026 `GET /api/status`: `connected=True`, `feedback_ok=True`, servojuhtimine taastati ning C-täht kirjutati edukalt.

**Muutuva IP risk:** `STATION_URL` asub Atomi `src/main.cpp` failis. Kui sülearvuti WiFi IP muutub, tuleb seda aadressi uuendada ja firmware uuesti üles laadida. Praegune `.46` on ASUS-is reserveeritud.

Muudetav skeem: [`lab1_skeem.drawio`](lab1_skeem.drawio).

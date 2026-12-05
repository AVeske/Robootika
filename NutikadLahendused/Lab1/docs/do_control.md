# MG400 digitaalväljundite (DO) kontroll – Labor 1

Kuupäev: 05.12.2026  
Staatus: **LÕPETATUD – tarkvaraline seadistus, mõlemad füüsilised pumbafunktsioonid ja lõplik väljalülitatud olek kinnitatud.**

## Eesmärk

Kontrollida, et MG400 digitaalväljundid juhivad pneumaatilist haaratsit / pumbakarpi: vaakum haaramiseks, puhumine vabastamiseks, välja lülitamine pärast tegevust. Tähtede joonistamine pumpa ei vaja.

## Seadistus koodis

MG400 serveri senise `mg400/server.py` vaikimisi seadistus:

| Režiim | Juhtimine | Keskkonnamuutuja | Märkus |
|---|---|---|---|
| `suck` | **DO2** | `MG400_SUCK_DO=2` | Vaakum / haaramine |
| `blow` | **DO1** | `MG400_BLOW_DO=1` | Puhumine / vabastamine |
| `off` | mõlemad 0 | – | Pump väljas |

Pumbarežiimid on vastastikku välistavad. Tegelik ühendus peab vastama riistvara märgistusele; ainult lähtekood ei kinnita seda.

## Lihtne kontroll laboris

**Enne lülitamist:** robot peab seisma; esemed, vedelikud ja tööriistade kinnituskohad on ohutud; tõstetavat eset ei tohi olla; inimene peab olema juhtpaneeli ning hädaseiskamise juures. Kui pumbakarbi väljundite ühendus on ebaselge, ära lülita DO väljundeid sisse.

1. Käivita `mg400 serve`. Kontrolli MG400 juhtlehelt, et robot on ühendatud.
2. Ava **eraldi PowerShell** ja kontrolli ainult lugemisega:

   ```powershell
   Invoke-RestMethod http://127.0.0.1:8000/api/config | Format-List *
   Invoke-RestMethod http://127.0.0.1:8000/api/status | Select-Object connected,enabled,digital_out,pump_mode,error,program_busy | Format-List
   ```

   Kontrolli, kas tegelikud `suck_do` ja `blow_do` konfiguratsiooni väärtused vastavad ootusele. Alustamiseks peaks `pump_mode` olema `off` ja `digital_out` olema `0`.
3. Veendu füüsiliselt, et pumbakarbi ühendused vastavad kontrollitavatele väljunditele DO1 / DO2. Ära muuda testimise ajal juhtmeid.
4. **Alles pärast eelkontrolli** katseta MG400 juhtlehe pumba juhtnuppudega, kui need on olemas: `suck` korraks → kohe `off`; pane kirja, kas vaakum töötas ja seiskus.
5. Seejärel `blow` korraks → kohe `off`; pane kirja, kas puhumine töötas ja seiskus.
6. Lõpuks kontrolli uuesti `/api/status` — `pump_mode=off` ja `digital_out=0`; veendu füüsiliselt, et pump seisab. Jäta kõik väljundid välja.

**Ära kasuta toorest `/api/do` väljundikäsku katsetamiseks:** see võib lubada korraga mõlemad väljundid. Eelista pumbarežiimi juhtimist. `digital_out` näitab serverile teadaolevat väljundiolekut; füüsilist pumpa tuleb eraldi jälgida.

## Kontrolltabel

| Kontroll | Oodatav tulemus | Tegelik tulemus | Staatus |
|---|---|---|---|
| Algseis | `pump_mode=off`, `digital_out=0` | `connected=True`, `enabled=True`, `digital_out=0`, `pump_mode=off`, `error=False`, `program_busy=False` | Kinnitatud 05.12.2026 |
| DO2 / `suck` | Vaakum töötab, DO2 aktiveerub | Kasutaja kinnitas: `Suck` käivitas vaakumi. Serveri konfiguratsioonis `suck_do=2`. | Vaakumi funktsioon kinnitatud 05.12.2026; DO-klemmi elektriliselt ei mõõdetud |
| Pärast `suck`: `off` | Vaakum peatub, väljundid 0 | Kasutaja kinnitas: `Off` peatas vaakumi. Pärast kogu katseteseeriat kinnitas lõplik olekukontroll `digital_out=0`, `pump_mode=off`. | Füüsiline seiskumine kinnitatud 05.12.2026 |
| DO1 / `blow` | Puhumine töötab, DO1 aktiveerub | Kasutaja kinnitas: `Blow` puhus õhku. Serveri konfiguratsioonis `blow_do=1`. | Puhumise funktsioon kinnitatud 05.12.2026; DO-klemmi elektriliselt ei mõõdetud |
| Pärast `blow`: `off` | Puhumine peatub, väljundid 0 | Kasutaja kinnitas: `Off` peatas puhumise. Lõplik `/api/status`: `digital_out=0`, `pump_mode=off`, `error=False`, `program_busy=False`. | Füüsiline seiskumine ja lõplik serveri olek kinnitatud 05.12.2026 |

## 05.12.2026 – tegelik serverikontroll

`GET /api/config` vastuses olid `suck_do=2`, `blow_do=1`, `default_ip=192.168.1.6` ja `z_floor=-140`. `GET /api/status` kinnitas, et robot on ühendatud ja lubatud, aktiivset viga ega programmi pole ning `pump_mode=off`, `digital_out=0`. Füüsilise pumba töö ning juhtmete vastavust nende päringutega ei tõestata.

## Varasem tõendus

Labor 1 Matrix haaramise ja asetamise katsetest on kasutaja kinnitanud 10/10 edukat tulemust. See toetab vaakumfunktsiooni toimimist selles katses, kuid ei asenda eraldi DO1/DO2 vastavuse ja väljalülituse kontrolli.

## Järeldus

DO2 vaakumi käivitumine ja seiskumine ning DO1 puhumise käivitumine ja seiskumine on kasutaja poolt praktiliselt kinnitatud. Nende loogiline DO1/DO2 vastavus põhineb serveri kinnitatud konfiguratsioonil; klemmidel eraldi elektrimõõtmist ei tehtud. Lõplik olekukontroll tehti: `pump_mode=off` ja `digital_out=0`; aktiivset viga ega programmi polnud. DO funktsionaalne kontroll on sellega lõpetatud.

## 05.12.2026 – V112 vaakumi katse

Kasutaja kinnitas: juhtlehel `Suck` vajutamine käivitas füüsilise vaakumi ja `Off` peatas selle. Nii on vaakumi funktsionaalne test tehtud. Serveri `suck_do=2` on tarkvaraliselt kinnitatud; elektrilist klemmimõõtmist ei ole tehtud. DO1 (`Blow`) füüsiline katse on veel tegemata.

## 05.12.2026 – V113 puhumise katse

Kasutaja kinnitas pärast MG400 juhtlehe `Blow` ja `Off` nuppude proovimist, et **`Blow` puhus õhku ning `Off` peatas puhumise**. Seega on füüsilised `Suck → Off` ja `Blow → Off` funktsionaalsed kontrollid õnnestunud. Töötava serveri konfiguratsioonis `suck_do=2` ja `blow_do=1`. DO klemmide elektrilist mõõtmist eraldi ei tehtud. Pärast viimast `Off` vajutust tuleb veel korraks kontrollida `/api/status` olekut ning jätta pump väljalülitatuks.

**Lõppkontroll (ainult lugemine):**

```powershell
Invoke-RestMethod http://127.0.0.1:8000/api/status |
    Select-Object connected,digital_out,pump_mode,error,program_busy | Format-List
```

Oodatav: `pump_mode=off`, `digital_out=0`; uusi DO käske või roboti liikumist pole vaja.

## 05.12.2026 – V114 lõplik olekukontroll

Pärast mõlemat praktilist pumbakatset luges kasutaja serverist uuesti `GET /api/status`:

```text
connected    : True
digital_out  : 0
pump_mode    : off
error        : False
program_busy : False
```

**Kinnitus:** pump on serveri andmetel välja lülitatud ja digitaalväljundite olek on null. DO1 (`blow`), DO2 (`suck`) ning `off` funktsionaalsed kontrollid on lõpetatud. Roboti liikumist ega lähtekoodi muutmist selleks ei olnud vaja.

**Mõõtmise piirang:** DO1/DO2 väljundklemme eraldi voltmeetriga ei mõõdetud. Seega on kinnitatud tarkvaraline vastavus ja pumbafunktsioonide töö, mitte klemmipinge mõõtmine.

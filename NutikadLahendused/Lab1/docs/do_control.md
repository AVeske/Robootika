# MG400 digitaalväljundite (DO) kontroll – Labor 1

## Milleks DO on vajalik?
MG400 juhib õhupumba karpi kahe digitaalväljundiga: vaakum haaramiseks, puhumine vabastamiseks. **Tähe joonistamise katse ei vaja pumpa.** DO kontroll puudutab Labor 1 esemete haaramise ja vabastamise osa.

## Tarkvara vaikeseadistus
`mg400/server.py` senises koodis:

| Tegevus | DO indeks | Vaikimisi keskkonnamuutuja | Märkus |
|---|---:|---|---|
| Puhumine / `blow` | **DO1** | `MG400_BLOW_DO=1` | Vajab füüsilise juhtmestuse kinnitust |
| Vaakum / `suck` | **DO2** | `MG400_SUCK_DO=2` | Vajab füüsilise juhtmestuse kinnitust |
| Väljas / `off` | mõlemad 0 | – | Ohutu lähteolek, kontrollida füüsiliselt |

Koodis ei aktiveerita mõlemat korraga: vaakum ja puhumine on vastastikku välistavad režiimid. Reaalse juhtmestuse ja pumba väljalülitumise kontrolli **ei saa tuletada üksnes koodist**.

## Olemasolev tõendus
- MG400 `/api/status` näitas `digital_out: 0` ja `pump_mode: off` – vähemalt ühe kontrolli hetkel olid kõik DO bitid nullis.
- Labor 1 varasemas testilogis esinesid `vacuum (pull)` ja `pump off` käsklused.
- Kasutaja kinnitas 10/10 täielikku haaramise ja asetamise katset 20% kiirusega (Matrix lähtekoht 5-4 → sihtkoht 4-5), kuid eraldi DO1/DO2 elektriliste väljundite füüsilist kontrolllehte ei ole veel täidetud.

## Lihtne kontroll laboris (eraldiseisev test)

1. Veendu, et robot on paigal, tööala on tühi ja inimene on hädastopi juures. Pump ei tohi katse ajal midagi ohtlikku liigutada.
2. Ava Stationi MG400 juhtleht, kontrolli `Connected` ning vaata, et pump on **off**.
3. Kontrolli ainult lugemisega `GET /api/config` vastuses `suck_do` ja `blow_do` (jooksvad koodiseaded võivad erineda vaikimisi väärtustest).
4. Kontrolli DO vastavust riistvara märgistusele / juhtmetele; kui see on teadmata, **ära** väljundeid sisse lülita.
5. Kui ühendus on kinnitatud ja katse ohutu, kasuta juhtlehe olemasolevat pumba juhtimist: korraks `suck`, tagasi `off`, seejärel korraks `blow`, tagasi `off`. Kontrolli nii roboti `digital_out`/`pump_mode` olekut kui ka tegelikku pumpa.
6. Lõpuks peab `pump_mode=off` ja `digital_out=0`; ära jäta väljundit sisse.

**Ära testi DO väljundeid pimesi ega lülita pumpa sisse roboti liikumise ajal.** `digital_out` olek üksi ei tõesta elektrilist ja pneumaatilist tulemust. Kui mõni etapp ei toimi, peata katse ja paranda ühendus enne kordamist.

## Kontrolltabel – täita pärast eraldi DO testi

| Kontroll | Oodatav tulemus | Tegelik tulemus | Staatus |
|---|---|---|---|
| Algolek / off | DO1=0, DO2=0, pump seisab | `digital_out=0` oli varasemas olekus näha | Osaliselt kontrollitud |
| `suck` | DO2 sisse; vaakum töötab | Varasem `vacuum` käsk ja 10/10 tõstekatse; DO juhtme mõõtmine puudub | Vajab eraldi kinnitust |
| `blow` | DO1 sisse; puhumine töötab | Eraldi füüsiline tulemus veel esitamata | Tegemata |
| Lõpuolek / off | DO1=0, DO2=0, pump seisab | Varasemas logis `pump off`; DO väljund mõõtmata | Vajab eraldi kinnitust |

Kontrolli tulemus salvestada siia ja vajadusel lisada kuvatõmmis või foto, ilma toiteühendusi testimise käigus omavoliliselt ümber ühendamata.

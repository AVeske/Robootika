# BOM – Labor 1 komponentide nimekiri

BOM (*Bill of Materials*) kirjeldab reaalselt kasutatud või tööks vajalikke komponente. Hinnad ja ostudokumendid pole käesolevas vestluses kinnitatud, mistõttu neid ei arvata välja.

| Komponent | Kogus | Roll | Seis |
|---|---:|---|---|
| Dobot MG400 robotkäsi | 1 | tähtede kirjutamine, esemete liigutamine | Kasutatud, katsetatud |
| M5Stack AtomS3R | 1 | nupuvajutus, tähe valik ja WiFi kaudu saatmine | Kasutatud, katsetatud |
| Sülearvuti (Station) | 1 | Flask-server, MG400 juhtimine ja mõõtmised | Kasutatud, katsetatud |
| ASUS RT-BE58U ruuter | 1 | Atom ja Station samas WiFi-võrgus | Olemas, kasutatud |
| Etherneti kaabel Station ↔ MG400 | 1 | Roboti otseühendus | Kasutatud, 4/4 ping õnnestus |
| USB-C kaabel Atomile | 1 | Firmware üleslaadimine ja toide / Serial Monitor | Kasutatud |
| Pliiats ning roboti tööriistahoidik | 1 komplekt | Paberile tähtede kirjutamine | Katses kasutatud; täpne hoidiku mudel märkimata |
| Paber / kirjutamisalus | vastavalt vajadusele | Kirjutamispind | Katses kasutatud |
| Õhupumba seade ja haaramisotsik | 1 komplekt | Haaramine / vabastamine (`suck`, `blow`, `off`) | Tõstekatsetes kasutatud; täpne mudel märkimata |
| DO-juhtmed pumpa | olemasolev komplekt | MG400 DO1/DO2 → pumba juhtimine | Juhtme ja indeksite vastavus vajab eraldi kontrolli |

**Tarkvara:** PlatformIO / Arduino (Atomi firmware), Python + Flask (`mg400-base-Fork`), Git ning diagrams.net/draw.io skeemi muutmiseks. Need ei ole eraldi füüsilised tellimusread.

## Kas midagi oli vaja juurde osta?
Uute ostude vajadust ei ole esitatud ega tõendatud. Olemasoleva süsteemiga tehti tähtede kirjutamise ja haaramis-/asetamisekatsed. Kui hiljem selgub, et kaabel, hoidik või DO-juhe on puudu, lisada siia konkreetne komponent koos koguse, põhjenduse ja tellimise staatusega; mitte märkida tagantjärele „tellitud“ ilma tõendita.

## Seos muude dokumentidega
- Võrguaadressid: [`address_plan.md`](address_plan.md)
- Ühendused: [`lab1_skeem.drawio`](lab1_skeem.drawio)
- DO/pump: [`do_control.md`](do_control.md)
- Tähekanal: [`letter_channel.md`](letter_channel.md)

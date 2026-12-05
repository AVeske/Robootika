# Labor 1 – vahepealsed katsed (05.12.2026)

See dokument eristab **esialgseid proovikatseid** Labor 1 juhendi nõutud **kümnest järjestikusest täielikust ülekandekatsest**. Vahekatseid ei summeerita lõppseeriasse ega asendata nendega faili `docs/pick_test.csv`.

## E1: üks täielik proovitsükkel, kiirus 10%

- Lähtekoht: Matrix `5-4`; sihtkoht: Matrix `4-5`.
- Kasutaja kinnitas: ese haarati, tõsteti, transporditi ja asetati sihtlahtrisse.
- Logi: `docs/pick_test_01_log.txt`, veebilehe käsusündmused kell **12:13:09–12:13:35**; selles on näha käskude jada `above_source` → `source` → vaakum → `above_source` → `above_finished` → `finished` → puhumine/pump välja → `above_finished`.
- Kiirus 10% on kasutaja hilisem kinnitus, **mitte logi enda väli**. Selle üksikkatse tulemus oli positiivne, kuid kiirus oli alla 20% ning üksi ei täitnud kümne järjestikuse katse nõuet.

## E2: korduvad üles-alla katsed 20% kiirusel

- Kasutaja raporteeris **10/10 edukat kordust**, kuid hilisemal täpsustamisel selgus, et need olid sama asukoha `above_finished` ↔ `finished` liikumised, mitte eseme iga kordne ülekanne lähtekohast sihtkohta.
- Logi: `docs/pick_test_20pct_log.txt`, veebilehe käsusündmused kell **12:17:03–12:18:46**. Näha on korduvaid `above_finished` ja `finished` käske; `source` ja `above_source` liikumisi ega täistsükli korduvate haaramiste/vabastamiste käske pole.
- Üksikute korduste lõpuaegu ja objektiga tegelikku toimingut ei saa ainult nende logiridade järgi sõltumatult kontrollida. **E2 ei loe Labor 1 kümne täieliku ülekandekatse hulka.**

## Lõplik arvestatav seeria: F1, kümme täielikku ülekannet 20% kiirusel

- Pärast E1 ja E2 tehti kasutaja kinnitusel uus seeria: **10 järjestikust täielikku ülekandekatset**, iga kord Matrix `5-4` → Matrix `4-5`, kiirus 20%.
- Kasutaja raporteeris iga katse kohta **tõstis = jah**, **viis kohale ja asetas = jah**, märkusi ei olnud.
- Kehtivad 10 katset on kirjas **`docs/pick_test.csv`**. Selle uue seeria eraldi masinalogi ei ole esitatud; tulemused põhinevad kasutaja vaatlusel.

Vahekatsete tabel on `docs/pick_test_eelkatsed.csv`. Originaallogid on säilitatud muutmata kujul.

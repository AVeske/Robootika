# Labor 1 – tõstmiskatsed (seis 05.12.2026)

**Juhendi nõue:** 10 järjestikust proovitüki ülekannet lähtekohast valmis pessa kiirusel 20%.

## Kehtiv tulemus

Kasutaja kinnitas **10/10 täielikku õnnestunud katset** 20% kiirusel: Matrix `5-4` → Matrix `4-5`; iga kord haaras, tõstis, viis sihtkohta ja asetas eseme. Märkused puuduvad. Kehtiva seeria tabel on `docs/pick_test.csv`.

Need on **kasutaja vaatlused**. Selle uue seeria kohta eraldi roboti masinalogi ega iga tsükli lõpetamise ajatempleid ei ole esitatud. Seda ei esitata sõltumatu logikinnitusena.

## Ajaloolised vahekatsed

- E1: üks õnnestunud täielik proovitsükkel 10% kiirusel; `docs/pick_test_01_log.txt`.
- E2: kasutaja raporteeritud kümme edukat üles-alla kordust 20% kiirusel sama lahtri (`4-5`) kohal; `docs/pick_test_20pct_log.txt`. See logi **ei näita** kümmet täielikku ülekannet 5-4 → 4-5.

Vahekatsed on eraldi dokumenteeritud failides `docs/pick_test_eelkatsed.csv` ja `docs/pick_test_eelkatsed.md`. **Need ei kuulu kehtiva kümne täieliku katse tabelisse.**

## Puuduv osa

`docs/latency.csv`: 30 Atomi nupuvajutuse kolme ajatempli mõõtmised, mõlema hüppe keskmine ja maksimum. Täitmata read on mõõtmata, mitte nullviitega.

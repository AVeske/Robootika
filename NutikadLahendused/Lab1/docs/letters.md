# Toetatud tähed – Labor 1

## Eesmärk
AtomS3R-i nupuga valitakse täht ja pikk vajutus saadab selle MG400 jaamale kirjutamiseks. Jaam arvutab tähe jooned ning robot kirjutab need paberile.

## Praegu kasutatav tähevalik

Varasema `mg400/letters.py` arenduse järgi toetatakse tähti:

**A, B, C, D, E, H, I, S, T**

See on senise arenduse loend, mitte käesoleva dokumendikoostamise ajal uuesti loetud `letters.py`. Enne Atomi valiku lõplikku lukustamist võrrelda seda loendit MG400 repo **praeguse** `mg400/letters.py` sisuga. Kui loend erineb, kasutada tegelikult koodis olemasolevaid tähti.

- **Lühike BtnA vajutus:** valib järgmise lubatud tähe.
- **Pikk BtnA vajutus (~1,5 s):** saadab valitud tähe jaamale (`POST /api/letter`).
- **Jaama vastus 202:** kiri võeti järjekorda; see ei tõesta veel, et robot lõpetas.
- **Puuduv täht:** valik peab selle vahele jätma (soovitatud lihtne lahendus). MG400 server kontrollib sisendit ja keeldub tundmatut tähte töötlemast.

### Kontrollitud töökatse
05.12.2026 saatis Atom tähe **C**, MG400 kirjutas selle päriselt ning salvestas `done` tulemuse. Hilisemas latentsusmõõtmise toorlogis oli 32 `done` ja 3 `error` katset, kõik tähega C. Muude tähtede füüsilisi kirjutamiskatseid see mõõtmisseeria **ei tõenda**.

## Kuidas tähe kirjutamine toimub

1. Atom valib ja saadab JSON-i, nt `{"letter":"C"}`.
2. Jaama `mg400/letter_api.py` kontrollib tähe sobivust.
3. `mg400/letter_drawing.py` koostab käskudeks `pen_up`, `move`, `pen_down`.
4. `mg400/robot_writer.py` teisendab suhtelised koordinaadid roboti XYZ/R liikumisteks.
5. `mg400/letter_queue.py` täidab töö järjest ja raporteerib tulemuse.

**Koordinaadid:** tavapärased joonistamiskoordinaadid asuvad `robot_writer.py` seadetes; eraldi latentsustest kasutas alguspunkti X=271, Y=−21, R≈−116, pliiats üleval Z=−100 ja all Z=−110. Need testi väärtused ei ole kõikide paberi- või tööriistapaigutuste universaalsed seaded.

## Lõplik väike kontroll enne kaitsmist
- [ ] Võrdlesin loendit tegeliku `mg400/letters.py` failiga.
- [ ] Atom kerib ainult toetatud tähti (pärast püsivara Build + Upload).
- [ ] Kontrollisin ühe lubatud tähe valimist ja saatmist.
- [ ] Kontrollisin, et mittetoetatud täht ei jõua robotile.

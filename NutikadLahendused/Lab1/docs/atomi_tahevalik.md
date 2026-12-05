# Atomi tähevalik – minimaalne koodimuudatus

Õppejõu nõudest valime **lihtsama variandi: Atom kerib ainult neid tähti, mida MG400 oskab joonistada.** Eraldi ekraanile veateate kasutajaliidest ei ole siis vaja ehitada.

## Muudatuse asukoht
Atomi repo `ESP32-Image-Server-Fork/atom-image-server` → `src/letter_selector.cpp` (või kui tähevalik on otse seal, `src/main.cpp`). **Ära asenda kogu faili**, vaid muuda olemasolevat valitavate tähtede jada.

Varasema `mg400/letters.py` arenduse põhjal on lubatud jada:

```cpp
// Kasuta olemasoleva tähevaliku massiivi/loendi asemel:
static constexpr char LAB1_SUPPORTED_LETTERS[] = "ABCDEHIST";
```

Kui olemasolev valik kasutab indeksit, peab järgmise tähe leidmine võtma indeksi **selle loendi pikkuse järgi**, mitte 26 tähe järgi. Näide ainult loogikast (ära kleebi seda pimesi olemasolevate muutujate asemele):

```cpp
constexpr size_t count = sizeof(LAB1_SUPPORTED_LETTERS) - 1;
selectedIndex = (selectedIndex + 1) % count;
selectedLetter = LAB1_SUPPORTED_LETTERS[selectedIndex];
```

**NB!** Selle vestluse käigus ei ole me lugenud sinu Atom `letter_selector.cpp` / `main.cpp` tähevaliku tegelikke ridu, seega see on väike muudatusjuhis, **mitte valmis ja riistvaral testitud asendusfail**. Ära muuda töökaid saatmisfunktsioone `letter_sender.cpp` ega MG400 serverit; sealt ei ole selle nõude jaoks muudatust vaja.

## Kontroll enne Build/Upload

1. Ava MG400 repos `mg400/letters.py` ja kinnita, et toetatud tähed on täpselt `A B C D E H I S T`. Kui loend erineb, muuda Atomil kasutatav string vastavaks.
2. Tee Atomi tähevalikus **üks** muudatus ja salvesta.
3. PlatformIO **Build → Upload**.
4. Tee lühikesi BtnA vajutusi ning kontrolli, et tähed liiguvad ainult lubatud järjekorras ja jõuavad pärast viimast tagasi esimeseni.
5. Tee üks ohutu proovisaatmine alles siis, kui robot on ohutus olekus ja kogu trajektoor kontrollitud. Vaata jaama vastust / tulemust.

**Staatus:** dokumentatsiooni ettepanek valmis; Atomi lähtekoodimuudatus ja riistvaraline test **veel tegemata**. Selle kontrollkasti saab märkida täidetuks alles pärast Build/Upload ja päriskatset.

# Autorun og dashboard

[English](Autorun-and-dashboard) · **Dansk**

[Brugervejledning](Brugervejledning) › Autorun og dashboard

**Autorun** kører et projekts kontroller efter en tidsplan uden at åbne
OpenCheck. IFC-filerne læses fra deres stier (også på netværksdrev), hver
kørsel gemmes i en historik, og der skrives et dashboard, der viser
projektets udvikling: hvad der er nyt, og hvad der er løst siden forrige
kørsel, pr. fagpar. Kun i desktopprogrammet.

## Opsætning

1. Åbn projektet, og tilføj regelsættene under fanen Check. Sæt flueben ved
   *Run with autorun* på de visuelle kontroller, der også skal køres.
2. Vælg *File → Autorun…*.
3. Udfyld dialogens afsnit (se tabellen).
4. Klik på *Save configuration*.
5. Klik på *Create scheduled task* for at oprette opgaven i Windows
   Opgavestyring på denne maskine, eller *Run now* for at prøve en kørsel.

| Afsnit | Betydning |
|---|---|
| *Project name* | Vises i dashboardet |
| *IFC files* | De filer, der kontrolleres, med én række pr. fil med fag og sti. *Browse…* peger en række på en anden fil, *Add IFC file…* tilføjer flere, og *Use the project's models* starter listen forfra med de modeller, der er indlæst nu. En sti uden fil vises med rødt |
| *Checks* | Projektets regelsæt, der skal køres. Deres indstillinger, LOD-niveauet, klassifikationssystemet og IDS-filerne kopieres, når der gemmes. Gem igen efter ændringer. De visuelle kontroller med *Run with autorun* køres også |
| *Output folder* | Historik, `dashboard.html`, `autorun.log` og låsefilen lægges her. På et netværksdrev kan alle åbne dashboardet |
| *When* | *Every day* eller *Every week on* en ugedag, på et klokkeslæt (TT:MM) |
| *Program* | Kommandolinjeprogrammet `opencheck.exe`, som opgaven starter |

| Knap | Funktion |
|---|---|
| *Save configuration* | Gemmer `autorun.json` og `autorun.bat` i outputmappen. Konfigurationen gemmes også i projektet |
| *Run now* | Gemmer og kører derefter én gang i baggrunden |
| *Create scheduled task* | Gemmer og opretter derefter opgaven i Windows Opgavestyring på denne maskine. Opgaven ændres eller fjernes i Opgavestyring |
| *Open dashboard* | Åbner `dashboard.html` |

Brug UNC-stier (`\\server\share\projekt\IFC\…`) frem for drevbogstaver, som
kan være forskellige fra maskine til maskine. Opgaven kører på den maskine,
den er oprettet på. Maskinen skal derfor være tændt og have adgang til
netværksdrevet på tidspunktet: din egen computer eller en maskine, der altid
er tændt.

Opgaven starter `opencheck.exe` direkte og ikke `autorun.bat`, da alle med
skriveadgang til den delte mappe kan ændre bat-filen. Begræns skriveadgangen
til outputmappen til dem, der kører kontrollerne.

## En kørsel

- En låsefil forhindrer, at to maskiner kontrollerer projektet samtidig.
- Der ventes på en fil, der stadig bliver kopieret. Mangler en fil, eller
  kan den ikke læses, springes kørslen over uden at gemme noget, så fundene
  i filen ikke ser løste ud.
- Er ingen filer og ingen kontroller ændret siden sidste kørsel, stopper
  kørslen. `opencheck autorun <mappe>\autorun.json --force` kører alligevel.
- Hver kørsel gemmes som én komprimeret fil i `history` og ændres ikke
  bagefter.
- Alle trin skrives i `autorun.log`.

## Dashboardet

Én HTML-fil med data indbygget. Den åbnes fra et drev i en almindelig
browser uden installation og uden internetadgang. Den viser:

- valg af kontroltype: alle, kollisioner, afstande, frirum, dubletter,
  information, scripts;
- fund nu samt nye og løste siden sidste kørsel;
- fag mod fag for den seneste kørsel;
- fund, nye og løste pr. kørsel;
- filerne i den seneste kørsel: fag, størrelse, objekter, elementer med
  manglende information, IFC-skema og seneste ændring;
- objekter og filstørrelse pr. fil over tid.

Dashboardet er en foreløbig visning, og designet er ikke færdigt. Historikken
er det egentlige grundlag. Detaljerne står i
[autorun.md](https://github.com/sparboom-git/opencheck/blob/main/docs/autorun.md)
(på engelsk).

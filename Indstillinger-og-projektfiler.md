# Indstillinger og projektfiler

[English](Settings-and-project-files) · **Dansk**

[Brugervejledning](Brugervejledning) › Indstillinger og projektfiler

## File → Settings…

Indstillingerne gemmes for din bruger på denne computer
(`%APPDATA%\OpenCheck\settings.json`) og ikke i projektet.

| Afsnit | Indstilling | Betydning |
|---|---|---|
| *Excel export* | *Template* | Den skabelon, Excel-eksporten af issues bruger: *Standard (built in)* eller en egen fil |
| | *Choose template…* | Vælg en egen `.xlsx`-skabelon |
| | *Use the standard template* | Gå tilbage til den indbyggede |
| | *Save standard template…* | Gem den indbyggede skabelon, så den kan rettes i Excel |
| | *Fields a template can use* | Listen over `{{…}}`-felter |
| *Reports* | *Template* | Rapporternes Word-skabelon: *Standard (built in)* eller en egen fil |
| | *Choose template…* | Vælg en egen `.docx`- eller `.dotx`-skabelon |
| | *Use the standard template* | Gå tilbage til den indbyggede |
| | *Save standard template…* | Gem den indbyggede skabelon, så den kan rettes i Word |
| | *Fields a template can use* | Listen over `{{…}}`-felter |
| *WIP* | *Use features under development* | Tilbyder de funktioner, der stadig er under udvikling: regelsættene under *Work in progress* (afstande), kontrollen af klassifikationskoder på *Information: LOD DK*, de visuelle kontroller af dimensioner i rør- og kanalsystemer og af fald på afløbsrør samt Revit-filer. Slået fra, indtil man selv slår det til. Funktionerne kan være ufuldstændige og give forkerte resultater. Slås det fra igen, fjernes intet fra et projekt |

En skabelonfil, der ikke findes længere, vises med rødt. Vælg en anden.
Browserversionen bruger altid standardskabelonerne.

Sådan laves skabelonerne: [Issues og BCF](Issues-og-BCF#excel-skabelonen)
og [Rapporter](Rapporter#word-skabelonen).

## Ens initialer

*File → Settings… → You → Initials* skrives som *Issued by* på de issues, man
opretter. Indtil man skriver sine egne, bruger OpenCheck ens
Windows-brugernavn med store bogstaver, når det er 1–5 bogstaver eller cifre
(f.eks. `DSP`). Initialerne gemmes i programindstillingerne, ikke i
projektet.

## Andre indstillinger i menuen File

| Menupunkt | Betydning |
|---|---|
| *Project information level* | LOD-niveauet for informationskontrollerne for hele projektet. Gemmes i projektet |
| *Theme* | *Light (Grafit)* eller *Dark*. 3D-visningen beholder sin baggrund i begge |
| *Autorun…* | Se [Autorun og dashboard](Autorun-og-dashboard) |
| *Claude connection…* | Lad Claude Desktop sortere fund og, hvis det er tilladt, oprette issues. Slået fra som standard. Se [Claude-forbindelse](Claude-forbindelse) |

## Dialoger

De større dialoger (Ruleset Manager, Where to look, BCF Live, Settings,
Autorun) åbnes inden for skærmen, kan gøres mindre og har rullepanel, når
indholdet ikke kan være der. I desktopprogrammet åbner knappen ved siden af
dialogens lukkeknap dialogen i sit eget vindue, som kan flyttes uden for
OpenCheck, f.eks. over på en anden skærm. *Back into OpenCheck* sætter den
tilbage. Valget huskes.

## Projektfilen (.opencheck)

*File → Save* (Ctrl+S) gemmer hele projektet som én `.opencheck`-fil.
*Save as…* (Ctrl+Shift+S) gemmer en kopi under et nyt navn, *Open project…*
(Ctrl+O) åbner et projekt, og *New project* (Ctrl+N) starter forfra. En
`.opencheck`-fil kan også trækkes ind i vinduet.

Filen er et ZIP-arkiv med:

- IFC-filerne, byte for byte som de blev indlæst;
- regelsæt, IDS-filer, tilpassede informationskrav og det valgte
  klassifikationssystem;
- beslutninger om fund, foreslåede kategorier og forsortering;
- arbejdsområdet og visningen;
- de visuelle kontroller og de dokumenterede kontroller med billeder;
- issues og rapporterne med alle revisioner;
- autorun-konfigurationen og BCF Live-værdikoblingen.

Send filen til en kollega, så ser vedkommende præcis det samme som dig.
Projekter kan flyttes frit mellem desktopprogrammet og browserversionen.

Ikke i projektfilen: login til BCF-servere (gemmes pr. bruger), dine
indstillinger og skabeloner og dit regelsætbibliotek.

Formatet er beskrevet i
[file-format.md](https://github.com/sparboom-git/opencheck/blob/main/docs/file-format.md)
(på engelsk).

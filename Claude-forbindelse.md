# Claude-forbindelse

[English](Claude-connection) · **Dansk**

[Brugervejledning](Brugervejledning) › Claude-forbindelse

OpenCheck kan arbejde sammen med **Claude Desktop**. Claude læser fundene i
det åbne projekt, sorterer dem, foreslår en kritikalitet for hvert fund og
opretter, hvis man tillader det, issues. Alt bliver i OpenCheck: forslag og
issues havner i det åbne projekt, hvor man godkender, retter eller fjerner
dem. Der skal ikke kopieres noget mellem de to programmer, og Claude har
ikke brug for adgang til filerne.

Forbindelsen findes kun i desktopprogrammet til Windows og er slået fra,
indtil man slår den til.

## Sådan virker forbindelsen

Claude Desktop taler med andre programmer gennem **Model Context Protocol
(MCP)**. Et program stiller en række *værktøjer* til rådighed (funktioner
med navn, beskrivelse og parametre), og Claude vælger selv, hvilke den
kalder, mens den arbejder med det, man har bedt om. OpenCheck stiller sine
værktøjer til rådighed gennem `opencheck.exe`, kommandolinjeprogrammet, der
følger med OpenCheck.

```
Claude Desktop ──(MCP, standard input/output)──> opencheck.exe mcp
                                                    │
                    (TCP på 127.0.0.1, med nøgle)   │
                                                    ▼
                                           OpenCheck (det åbne projekt)
```

1. Claude Desktop starter selv `opencheck.exe mcp` ud fra den post,
   OpenCheck har tilføjet i Claude Desktops indstillinger. Det lille program
   holder ingen modeller og læser ingen filer.
2. Når Claude kalder et værktøj, sender `opencheck mcp` kaldet videre til
   det kørende OpenCheck over en lokal forbindelse på `127.0.0.1` (kun denne
   computer, aldrig netværket). Port og en tilfældig nøgle står i
   `%APPDATA%\OpenCheck\claude-link.json`, mens forbindelsen er slået til.
   Uden nøglen kan intet andet program bruge den.
3. OpenCheck udfører kaldet på det åbne projekt, præcis som hvis man selv
   havde klikket, og sender svaret tilbage: tekst (JSON) og billeder, når
   Claude har bedt om dem.
4. Claude læser svaret og fortsætter: kalder et nyt værktøj eller skriver
   til en.

Claude ser derfor altid projektet, som det er i OpenCheck lige nu: de
indlæste modeller, resultaterne af seneste kontrol, ens beslutninger og
issues. Det, Claude ændrer, vises med det samme i OpenCheck.

Er OpenCheck lukket, eller er forbindelsen slået fra, får Claude svaret
*"OpenCheck is not open, or its Claude connection is off"* og fortæller det.

## Opsætning (første gang)

1. Installér [Claude Desktop](https://claude.ai/download) på samme computer
   som OpenCheck. **Luk det derefter helt**, også ikonet i meddelelsesområdet:
   det overskriver sin indstillingsfil, mens det kører.
2. I OpenCheck: *File → Claude connection…*
   - **Add OpenCheck to Claude Desktop** tilføjer `opencheck` i Claude
     Desktops indstillinger (`claude_desktop_config.json`) og bevarer alt
     andet i filen. Filen, som den var, gemmes som
     `claude_desktop_config.json.bak`.
   - **Save the triage skill…** gemmer `opencheck-triage.zip`. Tilføj den i
     Claude Desktop under *Settings → Capabilities → Skills*. Skill'en er
     den metode, Claude følger, når den sorterer fund: kategorierne C1–C3,
     hvad der er støj, og at arbejde gruppevis.
3. Start Claude Desktop. Under *Settings → Developer* står `opencheck`.
   Start en ny chat: værktøjerne forbindes, når en chat starter.

Manuelt ser posten i `claude_desktop_config.json` sådan ud:

```json
{ "mcpServers": { "opencheck": { "command": "C:\\sti\\til\\opencheck.exe", "args": ["mcp"] } } }
```

Efter en opdatering af OpenCheck skal Claude Desktop genstartes, så det får
de nye værktøjer med.

## Slå forbindelsen til

Hver gang Claude skal arbejde på et projekt:

1. Åbn projektet i OpenCheck, og kør kontrollen.
2. *File → Claude connection…*, og sæt flueben ved **Allow Claude to
   connect**.

Dialogen har yderligere to valg:

| Valg | Virkning |
|---|---|
| *Let Claude make issues* | Til: Claude må oprette issues, når man beder om det. Fra: Claude foreslår kun kategorier |
| *Share element properties* | Til: Claude må læse elementernes egenskabssæt. Fra: kun klasse, navn, type, system, etage og størrelse |

Dialogen viser alle de kald, Claude har foretaget, så man kan følge med i,
hvad den gør. Fjern fluebenet ved *Allow Claude to connect* for at lukke
forbindelsen.

## Det kan Claude i OpenCheck

Det er de værktøjer, OpenCheck stiller til rådighed. Claude vælger dem
selv; man skal bare spørge med almindelige ord.

### Læse projektet

| Værktøj | Det får Claude |
|---|---|
| `project_info` | Modellerne, resultaterne pr. regel, antal fund uden vurdering, betydningen af C1–C3, om issues er tilladt, og hvor mange der er |
| `triage_rules` | Projektets egne sorteringsregler og de eksempler, hvor man har rettet et forslag |
| `list_groups` | Grupper af ensartede fund: samme regel og samme slags elementer på hver side, med antal, dybde, systemer, etager og eksempler |
| `list_findings` | Fund ét pr. række, filtreret på gruppe, regel, etage eller status, med koordinater |
| `get_finding` | Ét fund i detaljer: begge elementer, dybde, etage, koordinater og elementerne omkring |
| `get_element` | Ét elements egenskaber (kun med *Share element properties*) |
| `summary` | Hvor langt gennemgangen er: vurderet, godkendt, tilbage |

### Se modellen

| Værktøj | Det får Claude |
|---|---|
| `finding_pictures` | Billeder af op til 12 fund. OpenCheck drejer 3D-visningen hen til hvert fund på skift, som ved BCF-eksport, og sætter ens egen visning tilbage bagefter. Som standard kun fundets elementer i deres modellers farver, med kollisionen fyldende billedet. Claude kan også bede om resten svag (`ghost`) eller vist, et normalt eller bredt udsnit og en visning skråt, oppefra, fra en side eller nedefra |
| `view_picture` | Et billede af 3D-visningen, som man ser den nu, f.eks. "hvad kigger jeg på?" |

Hvert billede gemmes også som PNG ved siden af projektfilen
(*<projekt> pictures*). OpenCheck-vinduet må ikke være minimeret, mens
billederne tages. Koordinater angives både i modellernes egne
IFC-koordinater (`ifc_point_m`) og fra det nulpunkt, OpenCheck viser
modellerne omkring (`point_m`).

### Foreslå og oprette

| Værktøj | Virkning |
|---|---|
| `rate` | Foreslår en kategori (C1, C2, C3) for fund eller hele grupper med Claudes sikkerhed (0–1) og en kort begrundelse. Forslagene vises under fanen *Pre-sort*, hvor man godkender dem |
| `list_issues` | Projektets issues: titel, status, kategori, ansvarlige fag, hvem der har oprettet dem og hvornår, og deres fund |
| `create_issues` | Opretter issues af fund eller hele grupper, ét issue for dem alle eller ét pr. fund, med kategori, titel og beskrivelse. Kun med *Let Claude make issues* slået til |

### Det kan Claude ikke

Claude kan ikke godkende sine egne forslag, acceptere eller afvise fund,
ændre eller slette issues, ændre modeller, regelsæt eller indstillinger,
køre kontrollen, gemme projektet eller læse filer. Fund, der allerede
ligger i et issue, eller som man selv har taget stilling til, rører Claude
ikke, når den opretter issues.

## Arbejdet med Claude

### Sortering af fund

Spørg f.eks.: *"Gennemgå kollisionerne i OpenCheck og kategorisér dem"*
eller *"Sortér kollisionerne mellem ventilation og el"*.

Med skill'en arbejder Claude sådan:

1. Læser `project_info` og projektets `triage_rules`.
2. Tager grupperne (`list_groups`) frem for de enkelte fund. Den ser på to
   eller tre fund i en gruppe, og på billeder af dem, hvis den er i tvivl.
   Er de ens, og ligger gruppen i ét systempar og på én etage, vurderer den
   hele gruppen på én gang. Grupper over flere systemer eller etager tages
   etage for etage eller fund for fund.
3. Ser på hvert C2- og C3-fund for sig.
4. Slutter med en opsummering: hvad er C3, hvilke grupper var den usikker
   på, og hvad skal man se på først.

Forslagene kommer ind, mens Claude arbejder. Under fanen *Pre-sort* får
hvert fund et mærke (`C2 80%`), begrundelsen vises, når man åbner fundet,
og filteret viser f.eks. *Suggested noise*. Godkend ét fund, de afkrydsede
eller i bunker (f.eks. *Noise, 90 % sure or more*). *Approve as* en anden
kategori lærer Claude op: rettelsen gemmes som eksempel i projektet og
læses før næste gennemgang.

### Projektets triageregler

Et nyt projekt har hverken regler eller eksempler. *Triage rules* under
fanen *Pre-sort* åbner dem:

- **Rules**: projektets egne regler med almindelige ord, én pr. linje,
  f.eks. *"Isolering mod rør i skakte er altid C1"* eller *"Sprinklerrør
  gennem bjælker er C3"*.
- **Corrected suggestions**: de eksempler, der er gemt, når man har
  godkendt et forslag som en anden kategori, med Claudes begrundelse. Fjern
  dem, der ikke skal følges.

Claude læser begge dele (`triage_rules`) før hver gennemgang. De gemmes i
projektet, så hvert projekt har sine egne.

### Oprettelse af issues

Med *Let Claude make issues* slået til kan man f.eks. spørge: *"Lav issues
af ventilationskanalerne gennem væggene på 2. sal, ét issue pr. rum"* eller
*"Lav ét C2-issue af gruppe 4 med en beskrivelse til VVS'eren"*.

Claude opretter issuene direkte under fanen Issues. Hvert issue:

- rammer sine fund ind i sit viewpoint ligesom de issues, man selv
  opretter;
- får den kategori, titel og beskrivelse, Claude har givet det;
- viser **Issued by: Claude** i detaljerne og et ✦ i listen.

Issues, man selv opretter, viser ens initialer. De hentes fra *File →
Settings… → You*, som standard ens Windows-brugernavn med store bogstaver,
når det er kort (f.eks. `DSP`). Godkender man et af Claudes forslag, er
issuet ens eget, fordi det er en selv, der har truffet beslutningen.

Brug **Filter** øverst til højre under fanen Issues for kun at se Claudes
issues, kun ens egne eller dem, der er oprettet på en bestemt dag. Gå
Claudes issues igennem dér, ret det, der skal rettes, og fjern dem, man er
uenig i.

### Spørgsmål om modellen

Claude kan også svare på spørgsmål om projektet uden at ændre noget:
*"Hvor er de fleste kollisioner?"*, *"Vis mig de fem dybeste
kollisioner"*, *"Hvad ser jeg på?"* (et billede af ens visning). Claude kan
også skrive en opsummering eller et notat i chatten; data og beslutninger
bliver i OpenCheck.

## Data og fortrolighed

Det, Claude læser, sendes af Claude Desktop til Anthropic: elementnavne,
IFC-klasser, typer, systemer, etager, størrelser, kollisionsdybder,
koordinater, regelnavne, de billeder Claude beder om, og egenskabssæt kun
med *Share element properties*. IFC-filerne, modellernes geometri og
projektfilen forlader aldrig computeren. Afklar, at firmaets regler og
projektet tillader det, før funktionen bruges. Se
[Sikkerhed og fortrolighed](Arkitektur#sikkerhed-og-fortrolighed).

## Når det ikke virker

| Det ser man | Det gør man |
|---|---|
| `opencheck` står ikke under *Settings → Developer* i Claude Desktop | Luk Claude Desktop helt (også i meddelelsesområdet), klik på *Add OpenCheck to Claude Desktop* igen, og start Claude Desktop |
| Claude siger, at OpenCheck ikke er åbent, eller at forbindelsen er slået fra | Åbn projektet, og sæt flueben ved *Allow Claude to connect* |
| Claude siger, at der ikke er kontrolresultater | Kør kontrollen i OpenCheck |
| Claude må ikke oprette issues | Sæt flueben ved *Let Claude make issues* |
| Nye værktøjer mangler efter en opdatering | Genstart Claude Desktop, og start en ny chat |
| Billederne fejler | Minimér ikke OpenCheck-vinduet, mens Claude tager billeder |

Flere detaljer til udviklere: [claude-triage.md](https://github.com/sparboom-git/opencheck/blob/main/docs/claude-triage.md) (på engelsk).

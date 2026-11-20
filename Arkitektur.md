# Arkitektur

[English](Architecture) · **Dansk**

Siden beskriver, hvordan OpenCheck er bygget op, hvad programmet gør med
ens filer, og hvad der forlader computeren (intet, medmindre man selv slår
en forbindelse til). Beskrivelsen følger koden i version 0.2.
[README](https://github.com/sparboom-git/opencheck#readme) beskriver
funktionerne; denne side beskriver maskineriet bag dem.

- [Ét program, tre crates](#ét-program-tre-crates)
- [Fra IFC-fil til fund](#fra-ifc-fil-til-fund)
- [Kernebiblioteket](#kernebiblioteket)
- [Programmet](#programmet)
- [Kommandolinjeværktøjet](#kommandolinjeværktøjet)
- [Hvad gemmes hvor](#hvad-gemmes-hvor)
- [Sikkerhed og fortrolighed](#sikkerhed-og-fortrolighed)

## Ét program, tre crates

OpenCheck er skrevet i Rust som ét Cargo-workspace med tre crates (pakker):

| Crate | Hvad det er |
|---|---|
| `opencheck-core` | Et bibliotek uden brugerflade: indlæsning af IFC, element- og egenskabsmodellen, fællesmodellen, regelsæt og kontrolmotoren, visuelle kontroller, triage, informationskrav, klassifikationssystemer og IDS, BCF-data og -filer, projektfilen, autorun-kørsler og dashboardet |
| `opencheck-app` | Det program man kører: 3D-vieweren og alle paneler og dialoger, på desktop og oversat til WebAssembly til browseren |
| `opencheck-cli` | `opencheck.exe`: undersøger modeller og kører kontroller fra kommandolinjen, kører autorun efter en tidsplan og er den MCP-server, Claude Desktop starter |

Kernebiblioteket kender hverken vinduer, tråde eller filer på disken ud over
at læse og skrive dem, når det bliver bedt om det. Alt, hvad programmet og
kommandolinjeværktøjet gør med modeller, går gennem det, så en kontrol giver
de samme fund, uanset om den kører i vieweren, fra kommandolinjen eller som
autorun.

Indlæsning og tessellering af IFC kommer fra
[ifc-lite](https://github.com/LTplus-AG/ifc-lite). OpenCheck pakker det ind i
egne typer i `loader.rs`, så resten af koden aldrig ser ifc-lite's API, og
ifc-lite kan udskiftes eller opdateres ét sted.

## Fra IFC-fil til fund

```text
IFC-fil  ──load_ifc_file──▶  IfcModel  ──┐
IFC-fil  ──load_ifc_file──▶  IfcModel  ──┼──▶  Federation  ──run_check──▶  CheckReport
IFC-fil  ──load_ifc_file──▶  IfcModel  ──┘        │                            │
                                                  ▼                            ▼
                                             3D-viewer                 beslutninger, triage,
                                                                       issues, rapport, BCF
```

1. **Indlæsning.** Hver IFC-fil bliver til en `IfcModel`: en liste af
   elementer med attributter, egenskabssæt (egne og nedarvede fra typen),
   klassifikationer, materialer, systemer og porte, den rumlige struktur
   (projekt, site, bygning, etager) og ét trekantnet pr. element. Modellen
   beholder sit eget koordinatsystem samt en transformation til verden.
2. **Fællesmodel.** Flere modeller placeres i ét fælles koordinatsystem.
   Fællesmodellen forskyder alt, så den første models origo ligger i nul;
   det holder geometrien i enkelt præcision nøjagtig langt fra IFC-origo.
   Hver model har en disciplin (gættet ud fra filnavnet) og kan slås til og
   fra.
3. **Kontrol.** Et regelsæt (TOML) indeholder regler: kollision, afstand,
   dubletter, friholdt zone, script eller information. En regel har to
   udvælgelser, A og B, der vælger elementer efter disciplin, IFC-klasse,
   navn og egenskab. Motoren forbereder de valgte elementer én gang
   (trekanter i verdenskoordinater med en boks pr. trekant), finder
   kandidatparrene med en sweep langs x-aksen og tester hvert par parallelt
   med rayon. Hvert fund får et stabilt id udledt af regelsæt, regel og de
   to GlobalId'er, så en beslutning om et fund overlever en ny kørsel og en
   opdateret model.
4. **Bagefter.** Rapporten er det, Check-fanen viser. Reviewerens
   beslutninger (accepteret, afvist), de foreslåede kategorier fra
   forsortering eller Claude, de issues der er lavet af fund, og deres
   viewpoints gemmes med projektet og bliver derfra til en BCF-fil, en
   HTML-rapport eller emner på en BCF-server.

## Kernebiblioteket

**Model** (`loader.rs`, `model.rs`, `properties.rs`, `spatial.rs`,
`federation.rs`, `geometry.rs`). Loaderen går IFC-entiteterne igennem én
gang, læser relationerne (placering i struktur, aggregering, type,
egenskabssæt, materialer, systemer, porte) og beder ifc-lite om
trekantnettene. Portene tilpasses geometrien; passer de ikke, falder
systemkontrollerne tilbage på, hvor elementernes ender mødes.

**Kontrol** (`check/`). `ruleset.rs` er TOML-formatet med streng parsing
(ukendte felter er fejl) og validering. `engine.rs` kører de geometriske
regler; `geom.rs` indeholder primitiverne (trekantskæring, nærmeste punkt,
punkt i volumen); `freezone.rs` måler den plads et element skal have langs
sit forløb; `script.rs` indlejrer scriptsproget Rhai til regler, ingen
regeltype dækker; `information.rs` og `ids.rs` kontrollerer, at elementerne
bærer den information deres udviklingsniveau eller en IDS-fil kræver, og
`ids_export.rs` skriver den indbyggede standard som IDS. De indbyggede
regelsæt og den danske LOD-standard er TOML-filer, der er oversat ind i
biblioteket.

**Visuelle kontroller** (`visual/`). Flugt af vægge og søjler, dimensioner
langs rør- og kanalsystemer, fald på afløbsrør og etager. De farver
elementer i stedet for at parre dem og arbejder på et netværk bygget af
portene (`network.rs`).

**Triage** (`triage.rs`). C402-kategorier (C1, C2, C3), grupper af ens fund,
de faste forsorteringsregler for kendt støj og projektets triagefil med
reviewerens rettelser.

**Filer** (`project.rs`, `bcf_file.rs`, `bcf.rs`, `autorun.rs`).
Projektfilen `.opencheck` er et ZIP-arkiv med IFC-filerne uændret og JSON,
TOML og IDS ved siden af, skrevet under et midlertidigt navn og omdøbt, når
den er færdig (se
[file-format.md](https://github.com/sparboom-git/opencheck/blob/main/docs/file-format.md)).
BCF 2.1-filer skrives med samme ZIP-kode. `bcf.rs` indeholder BCF-API'ets
datatyper; `autorun.rs` den kompakte kørselshistorik og dashboardets HTML.

## Programmet

Programmet er lavet i [egui](https://github.com/emilk/egui) og køres af
eframe. 3D-visningen tegnes af OpenCheck's egen renderer i
[wgpu](https://wgpu.rs) (DirectX 12 eller Vulkan på Windows, WebGPU i
browseren). Samme kildekode oversættes til et desktopprogram og til
WebAssembly.

**Tilstand.** Én struct, `OpenCheckApp`, ejer fællesmodellen, visningens
tilstand (hvad der er synligt, valgt, nedtonet, skjult, snitplanet),
kontroltilstanden (regelsæt, seneste rapport, beslutninger og vurderinger),
issues, BCF Live-forbindelsen og dialogerne. Panelerne er funktioner over
den struct. Mens et panel tegnes, samler det brugerens handlinger i en lille
`Actions`-værdi, som udføres efter tegningen, så tilstanden ændres ét sted
pr. billede.

**Baggrundsarbejde** (`jobs.rs`). Indlæsning af modeller, åbning og gemning
af projekter og kørsel af kontroller sker på tråde, der melder tilbage over
en kanal, så vinduet aldrig fryser. Hvert job bærer den sessionsgeneration,
det blev startet i; et resultat fra et projekt, brugeren siden har lukket,
kasseres.

**Rendering** (`render/`, `scene.rs`). Geometrien lægges på GPU'en én gang
pr. model i bidder på op til fire millioner vertices. Hvert element har en
plads i en tilstandsbuffer (skjult, normal, nedtonet, valgt, under markøren,
fundets side A eller B, eller malet i en farve til de visuelle kontroller);
ændres udseendet, omskrives den lille buffer, ikke geometrien. Udpegning,
snap og måling kører på CPU'en mod de samme trekantnet.

**Desktop og browser** (`platform.rs`). Forskellene er samlet i ét modul:
på desktop kører arbejdet på tråde, og filer går gennem systemets dialoger;
i browseren kører arbejdet på siden, valgte eller droppede filer ankommer
som bytes, og "gem" downloader en fil. Moduler, der kun giver mening på
desktop (BCF Live's HTTP-klient, opsætning af autorun, Claude-forbindelsen),
oversættes ikke med i browserudgaven.

## Kommandolinjeværktøjet

`opencheck` har underkommandoer til at undersøge en model (`info`, `tree`,
`props`), køre kontroller (`check` med regelsæt, niveauer og IDS-filer),
liste og eksportere de indbyggede standarder (`rulesets`, `classifications`,
`export-ids`) og
to, der kører uden opsyn:

- **`autorun <config>`** læser en `autorun.json` skrevet af programmet,
  tager en låsefil i outputmappen, læser de anførte IFC-filer fra deres
  stier, sammenligner størrelse, dato og SHA-256 med sidste kørsel, kører de
  valgte regelsæt og visuelle kontroller og skriver én komprimeret JSON-fil
  pr. kørsel, dashboardet og en log til outputmappen. Programmet kan
  registrere den i Windows Opgavestyring.
- **`mcp`** er en Model Context Protocol-server på standard input og
  output. Claude Desktop starter den; den holder ingen modeller og sender
  hvert værktøjskald videre til det kørende program over en lokal
  forbindelse (se nedenfor).

## Hvad gemmes hvor

| Hvad | Hvor | Indhold |
|---|---|---|
| Projekt | den `.opencheck`-fil man gemmer | IFC-filerne som importeret, regelsæt, IDS-filer, beslutninger, foreslåede kategorier, triagefilen, issues med viewpoints, arbejdsområdet, visuelle kontroller, autorun-opsætningen og visningens tilstand. Ingen logins |
| Regelsætbibliotek | `%APPDATA%\OpenCheck\rulesets\` | Egne regelsæt som TOML, fælles for alle projekter |
| Programindstillinger | `%APPDATA%\OpenCheck\settings.json` | Ens initialer, tema, og om dialoger åbner i egne vinduer |
| Vinduestilstand | eframes egen mappe under `%APPDATA%` | Vinduets størrelse og placering, og om velkomstnoten er slået fra |
| BCF Live-logins | `%APPDATA%\OpenCheck\bcf-servers.json` | Serveradresser, client id og secret, access- og refresh-tokens, i klartekst |
| BCF Live-log | `%APPDATA%\OpenCheck\bcf-log.txt` | Hver forespørgsel til BCF-serveren og dens svar (op til 4.000 tegn hver), uden tokens; begynder forfra ved 1 MB |
| Claude-forbindelse | `%APPDATA%\OpenCheck\claude-link.json` | Port og nøgle til den lokale forbindelse, kun mens den er slået til |
| Billeder til Claude | `<projekt> pictures`, en mappe ved siden af projektfilen | PNG-billederne af fund og af 3D-visningen, som Claude har bedt om; laves kun på forespørgsel og ryddes ikke op af OpenCheck |
| Autorun | den outputmappe man vælger | `autorun.json`, `autorun.bat`, `state.json`, låsefilen, kørselshistorikken, dashboardet og loggen |
| Browserudgaven | browserens lager for siden | Kun om velkomstnoten er slået fra. Intet andet gemmes mellem besøg |

På Linux og macOS er `%APPDATA%\OpenCheck` XDG-konfigurationsmappen.
Slettes mappen, forsvinder alle logins og indstillinger; projekterne
berøres ikke.

## Sikkerhed og fortrolighed

Kort fortalt: OpenCheck har ingen konto, ingen licensserver, ingen
telemetri, ingen fejlrapportering og ingen opdateringskontrol. Modellerne
læses fra disken og bliver der. Programmet laver overhovedet ingen
netværksforbindelse, medmindre man selv slår en af to funktioner til, og
for hver af dem står nedenfor præcis, hvad der sendes. Alt på siden kan
efterprøves i kildekoden: den eneste HTTP-klient ligger i `bcf_live.rs`, de
eneste lyttende sockets ligger i `bcf_live.rs` (login-tilbagekaldet) og
`claude_link.rs`, og den eneste udgående lokale forbindelse ligger i
kommandolinjeværktøjets `mcp.rs`.

### Modellerne

- Desktopprogrammet læser IFC-filer fra de stier, man angiver, og holder
  dem i hukommelsen. Gemmes et projekt, skrives en kopi af hver fil, byte
  for byte, ind i `.opencheck`-arkivet. Intet sendes nogen steder hen.
- Browserudgaven er en statisk side på GitHub Pages: WebAssembly-programmet,
  skrifttyperne og ikonerne, og intet andet. Der er ingen server bag den.
  Filer, man vælger eller dropper, læses af browseren ind i sidens
  hukommelse med File API og uploades aldrig; siden laver ingen
  forespørgsler, efter den er indlæst. Projekter, rapporter og BCF-filer
  dannes på siden og downloades. Lukkes fanen, er alt glemt bortset fra
  valget om velkomstnoten.
- Rapporter og dashboards er enkelte, selvstændige HTML-filer med
  billederne indlejret. De henter hverken scripts, skrifttyper eller
  billeder fra internettet, så de kan åbnes offline og sendes videre som
  filer.

### Forbindelser man selv slår til

**BCF Live (Dalux).** Slået fra, indtil man tilføjer en server og logger
ind. Derefter gælder:

- Login sker med serverens eget OAuth2-forløb i ens browser; OpenCheck ser
  aldrig adgangskoden. Programmet lytter på `localhost` på en port, man
  selv vælger, til browseren vender tilbage med koden, kontrollerer en
  tilfældig `state`-værdi og veksler koden til tokens over HTTPS.
- Hvad der sendes til serveren, og kun når man trykker *Send*: de valgte
  issues som emner med titel, beskrivelse, status, prioritet, type, fase,
  ansvarlig og disciplinetiketter; viewpointet med kamera, objekternes
  GlobalId'er og snitplanet; og for nye emner et PNG-billede af
  3D-visningen. *Sync* henter projektets emner, kommentarer og listerne
  over statusser, personer og typer. Selve modellen sendes aldrig.
- Forbindelserne går til den adresse, man har indtastet, over HTTPS med
  certifikaterne i Rusts TLS-stak (rustls). Login og tokens gemmes pr.
  bruger i `bcf-servers.json`, i klartekst, aldrig i projektfilen. Den, der
  kan læse filen, kan optræde som en selv på BCF-serveren, indtil
  refresh-tokenet udløber; hold mappen for sig selv, og slet filen for at
  logge ud alle steder.
- Loggen i `bcf-log.txt` indeholder forespørgsler og svar til fejlsøgning.
  Tokens udelades; projektets brugerliste, som serveren svarer med, gør
  ikke.

**Claude-forbindelse.** Slået fra som standard. Slås den til, sker tre ting
og intet andet:

- Programmet åbner en TCP-socket på `127.0.0.1` (aldrig på et
  netværkskort) med en tilfældig 128-bit nøgle og skriver port og nøgle i
  `claude-link.json`. En proces på samme computer, der kender nøglen, kan
  kalde de værktøjer, der står på [Claude-forbindelse](Claude-forbindelse):
  læse projektets modeller, fund, grupper, elementer og issues, tage
  billeder af 3D-visningen, *vurdere* fund og oprette issues, hvis *Let
  Claude make issues* er slået til. Den kan ikke godkende noget, træffe
  beslutninger om fund, ændre eller slette issues, ændre modeller eller
  regelsæt eller læse filer.
- Claude Desktop starter `opencheck mcp`, som sender Claudes værktøjskald
  videre til den socket. Det, Claude læser, sendes af Claude Desktop til
  Anthropic: elementnavne, IFC-klasser, typer, systemer, etager,
  størrelser, kollisionsdybder, koordinater, regelnavne, de billeder af
  3D-visningen, Claude beder om, og egenskabssæt kun hvis *Share element
  properties* er slået til. Geometrien, IFC-filerne og projektfilen
  forlader aldrig computeren.
- Godkendelsen bliver hos en selv: forslagene vises i Check-fanen og bliver
  først til beslutninger eller issues, når man godkender dem. Issues, Claude
  opretter, er mærket *Issued by: Claude* og kan filtreres frem og fjernes. Det bør
  afklares, at firmaets regler og projektet tillader, at elementdata
  sendes, før funktionen bruges.

### Det der kører uden programmet

- **Autorun** kører `opencheck.exe autorun` lokalt efter en tidsplan. Den
  læser IFC-filerne fra stierne i `autorun.json` (typisk et netværksdrev)
  og skriver kun til outputmappen. Den laver ingen netværksforbindelse.
  Den planlagte opgave starter `opencheck.exe` direkte med
  konfigurationsfilen som argument; `autorun.bat` i outputmappen er kun til
  at køre den i hånden. Hold alligevel outputmappen skrivbar kun for
  personer, der må ændre hvad opgaven kontrollerer.

### Input fra andre

OpenCheck læser filer, der ofte kommer udefra: IFC-modeller, regelsæt,
IDS-filer, projekter og BCF-filer. De behandles som data, ikke som kode:

- Regelsæt er TOML med streng parsing. Scriptregler kører i
  Rhai-fortolkeren uden adgang til filer, netværk, ur eller moduler og med
  grænser for antal operationer, kalddybde og størrelse af strenge og
  lister, så et script, man indsætter fra en sprogmodel, kan spilde tid,
  men ikke gøre noget ved computeren.
- IDS- og BCF-XML parses af OpenCheck's egen lille parser, som hverken
  opløser eksterne entiteter eller henter skemaer.
- Projekt- og BCF-filer er ZIP-arkiver, der læses post for post; poster
  pakkes aldrig ud til vilkårlige stier på disken.
- Tekst fra modeller og brugere escapes i HTML-rapporten og dashboardet.

### Det der mangler endnu

- Windows-downloaden er ikke kodesigneret, og derfor advarer SmartScreen.
  Kildekoden og build-workflowet (`.github/workflows/release.yml`) er
  offentlige; den samme binære fil kan bygges selv med `cargo build
  --release`.
- BCF Live-tokens gemmes i klartekst i brugerprofilen og ikke i Windows'
  legitimationslager.

Findes noget, der modsiger denne side, er det en fejl:
[meld den](https://github.com/sparboom-git/opencheck/issues).

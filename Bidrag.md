# Sådan hjælper du

[English](How-to-help) · **Dansk**

OpenCheck bliver bygget af folk, der laver modelkontrol til daglig. Du behøver
ikke at kunne programmere for at hjælpe. Viden om, hvordan en god
kollisionskontrol skal fungere, er lige så meget værd som kode. Siden her
viser vejene ind, fra den mindste til den største.

- [Brug programmet og sig, hvad du synes](#brug-programmet-og-sig-hvad-du-synes)
- [Meld en fejl](#meld-en-fejl)
- [Foreslå en funktion](#foreslå-en-funktion)
- [Del regelsæt og krav](#del-regelsæt-og-krav)
- [Byg en funktion med Claude Code](#byg-en-funktion-med-claude-code)
- [Byg uden AI-assistent](#byg-uden-ai-assistent)
- [Grundregler for ændringer](#grundregler-for-ændringer)
- [Hvor skal jeg starte?](#hvor-skal-jeg-starte)

Issues og pull requests må gerne skrives på dansk.

## Brug programmet og sig, hvad du synes

Det mest værdifulde lige nu er, at OpenCheck møder rigtige projekter. Indlæs
modellerne fra et projekt, du kender godt, kør de kontroller, du plejer at
køre, og sammenlign med det, du er vant til. Opret derefter et
[issue](https://github.com/sparboom-git/opencheck/issues) og skriv:

- hvad der virkede,
- hvad der manglede,
- hvad der føltes klodset eller langsomt.

Kort og ærligt er helt fint.

## Meld en fejl

Opret et [nyt issue](https://github.com/sparboom-git/opencheck/issues/new) med:

1. **Hvad du gjorde**, trin for trin.
2. **Hvad du forventede**, og **hvad der skete** i stedet.
3. **Version** (den udgivelse, du har hentet, eller "browser") og
   Windows-version.
4. **Modellen**, hvis fejlen handler om indlæsning eller geometri:
   IFC-skema, størrelse, hvilket program filen er eksporteret fra (f.eks.
   Revit 2025) og et skærmbillede.

Vedhæft aldrig en bygherres model uden tilladelse. En lille testfil, der
viser samme fejl, er det bedste. Kan modellen ikke deles, så beskriv
elementet i stedet (IFC-klasse, og hvordan det er modelleret).

Ved nedbrud: Kør `opencheck.exe info dinmodel.ifc` i en terminal, og indsæt
resultatet.

## Foreslå en funktion

Opret et issue, hvor titlen starter med **"Feature:"**, og beskriv
situationen før løsningen: hvad du prøver at gøre på et projekt, og hvorfor
den nuværende måde står i vejen. "Når jeg kontrollerer ventilation mod
konstruktion, skal jeg …" siger mere end "tilføj en knap til …".

Kig i [roadmappen](https://github.com/sparboom-git/opencheck/blob/main/docs/ROADMAP.md)
først. Er funktionen allerede planlagt, hjælper en kommentar med dit
konkrete behov os med at ramme rigtigt.

## Del regelsæt og krav

Regelsæt er små TOML-filer. Har du lavet et, der virker på dine projekter,
f.eks. frirum for en bestemt type installation, en virksomheds informationskrav
eller en IDS-fil, så del det:

1. Vælg *Export…* på regelsættet i Ruleset Manager.
2. Opret et issue med **"Ruleset:"** i titlen, vedhæft filen, og beskriv,
   hvad det kontrollerer, og hvor tallene kommer fra (en norm, bygherres
   krav eller virksomhedens praksis).

Formatet er beskrevet i
[ruleset-authoring.md](https://github.com/sparboom-git/opencheck/blob/main/docs/ruleset-authoring.md)
(på engelsk). Under *+ Add → Download ruleset guide for AI* ligger en
vejledning, som en sprogmodel kan bruge til at skrive regelsæt for dig.

## Byg en funktion med Claude Code

Det meste af OpenCheck er skrevet sammen med
[Claude Code](https://claude.com/claude-code). Det er den letteste vej ind for
folk, der kender byggebranchen bedre end Rust. Har du en Claude-licens, er
det her en god måde at bruge dine tokens på.

### Opsætning, kun første gang (ca. 30 minutter)

1. **Installér værktøjerne**
   - [Git](https://git-scm.com/downloads)
   - [Rust](https://rustup.rs) (vælg standardindstillingerne)
   - På Windows skal Rust bruge en C-toolchain: enten
     [Visual Studio Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/)
     med "Desktop development with C++" (MSVC), eller GNU-toolchainen med en
     MinGW-w64-installation som [WinLibs](https://winlibs.com) på `PATH`.
   - [Claude Code](https://claude.com/claude-code) i terminalen eller i
     desktop-appen.
2. **Lav en fork af repoet**: Klik på **Fork** på
   [github.com/sparboom-git/opencheck](https://github.com/sparboom-git/opencheck).
   Så får du din egen kopi at arbejde i.
3. **Klon din fork** til en mappe, der ikke bliver synkroniseret af OneDrive
   eller lignende. Build-mappen bliver stor, og synkronisering gør alt
   langsomt.
   ```sh
   git clone https://github.com/<dit-brugernavn>/opencheck.git
   cd opencheck
   ```
4. **Byg og kør programmet én gang**, så du ved, at opsætningen virker:
   ```sh
   cargo run --release -p opencheck-app
   ```
   Det første build tager nogle minutter.

Du kan også bede Claude Code om at udføre trin 3 og 4 og om at hjælpe, hvis
en installation fejler.

### Arbejdet med en ændring

1. **Vælg én ting.** Et issue, noget fra
   [Hvor skal jeg starte?](#hvor-skal-jeg-starte) eller noget, der irriterer
   dig i det daglige arbejde. Skriv en kommentar på issuet om, at du arbejder
   på det, så to personer ikke bygger det samme.
2. **Lav en branch**:
   ```sh
   git checkout -b min-funktion
   ```
3. **Start Claude Code i mappen**, og giv den sammenhængen først. En god
   første besked:
   > Read README.md, docs/ROADMAP.md and the code around \<området\>. I want
   > to \<hvad du vil, og hvorfor\>. Explain how it works today and suggest
   > how to build it before you change anything.

   Du kan sagtens skrive beskeden på dansk. Koden og kommentarerne skal
   stadig være på engelsk (se grundreglerne nedenfor).
4. **Lad den lægge en plan, og byg derefter i små trin.** Bed den forklare
   planen med almindelige ord. Det er dig, der har fagkendskabet, så ret den,
   når planen ikke passer med, hvordan modelkontrol foregår i praksis.
5. **Afprøv det selv** i programmet på en rigtig model. Du ved, hvordan det
   rigtige resultat ser ud. Det gør Claude ikke.
6. **Kør de samme tjek som CI**, før du sender ændringen (Claude Code kan
   køre dem for dig):
   ```sh
   cargo fmt --all
   cargo clippy --workspace --all-targets -- -D warnings
   cargo test --workspace
   ```
7. **Commit, og push til din fork**, og opret derefter et **pull request**
   mod `main` på GitHub. Beskriv, hvad ændringen gør, hvorfor, og hvordan du
   har testet den. Et skærmbillede eller et kort klip hjælper meget.

Projektets ejer gennemgår hvert pull request, før det bliver merget. Der vil
typisk komme spørgsmål og ønsker om mindre rettelser. Det er helt normalt og
ikke en afvisning.

### Gode råd til arbejdet med Claude Code på OpenCheck

- Hold hvert pull request til én funktion eller én rettelse. Små ændringer
  bliver gennemgået hurtigt, store ændringer venter.
- Bed Claude følge stilen i den omkringliggende kode og opdatere README eller
  dokumentationen, når programmet opfører sig anderledes.
- Kører Claude i ring, så stop, beskriv problemet igen med dine egne ord,
  eller start en ny session med en mindre opgave.
- Lad den ikke tilføje nye afhængigheder uden at spørge hvorfor, og nævn dem
  i dit pull request.

## Byg uden AI-assistent

Alt ovenfor gælder stadig, bare uden Claude Code. Workspacet har tre crates:

| Crate | Formål |
|---|---|
| `opencheck-core` | Indlæsning af IFC (via ifc-lite), elementmodel, fællesmodel, regelsæt og kontrolmotor, IDS, BCF, projektfiler |
| `opencheck-cli` | Kommandolinjeværktøjet `opencheck` |
| `opencheck-app` | Programmet til desktop og browser: viewer i egui og wgpu, kontrol, issues, rapporter og BCF Live |

Browserversionen bygges med [Trunk](https://trunkrs.dev). Se
[Building](https://github.com/sparboom-git/opencheck#building) i README.

## Grundregler for ændringer

- **Engelsk** i kode, kommentarer, brugerflade og dokumentation i repoet.
  Diskussionen i issues må gerne være på dansk.
- **`opencheck-core` må ikke bruge filsystem- eller tråd-API'er**, så den
  samme kode kan køre i browseren. Den slags går gennem `platform.rs` i
  programmet.
- **IFC-filer bliver aldrig ændret** af OpenCheck, og projektfilerne gemmer
  dem byte for byte.
- **Tests** skal følge med nye regler og kontroller i `opencheck-core`.
- **Licens**: Når du sender et pull request, accepterer du, at dit bidrag
  bliver licenseret under både MIT og Apache-2.0 ligesom resten af projektet.

## Hvor skal jeg starte?

Gode første opgaver, cirka fra lette til sværere. Skriv på det tilhørende
issue (eller opret et), før du går i gang.

- **Afprøv OpenCheck på et rigtigt projekt**, og meld, hvad du finder. Ingen
  kode.
- **Et regelsæt** til en kontrol, du laver tit, delt som beskrevet ovenfor.
- **Små forbedringer i vieweren**: en genvej, du savner, en tydeligere
  tooltip eller en indstilling, der burde blive husket.
- **Regler for modelkvalitet**: elementer uden etage, manglende etager, tomme
  property sets (står i roadmappen som "more rule types").
- **Rapport ved modelopdatering**: hvad der er tilføjet, fjernet og ændret
  mellem to revisioner af en model.
- **Import af BCF**: åbn topics fra en BCF-fil i vieweren.

Issues med labelet
[`good first issue`](https://github.com/sparboom-git/opencheck/labels/good%20first%20issue)
er udvalgt som et godt sted at begynde.

---

Spørgsmål? Opret et issue. Der findes ingen dumme spørgsmål. Var noget på
siden her uklart, er det en fejl i siden.

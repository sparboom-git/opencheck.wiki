# Rapporter

[English](Reports) · **Dansk**

[Brugervejledning](Brugervejledning) › Rapporter

Fanen **Report** laver den skriftlige dokumentation af kontrollen efter
dansk C402-praksis for konsistens- og kollisionskontrol. Selve rapporten er
på dansk, mens programmets knapper er på engelsk.

Fanen har tre kolonner: rapporter, revisioner og indhold til venstre,
redigering af den valgte blok i midten og forhåndsvisningen til højre.

## Opret en rapport

1. Åbn fanen **Report**, og klik på **Create report** (senere rapporter:
   **+** ved rapportlisten).
2. Angiv *Name* (som standard `K&K-rapport`), og vælg *Phase*: Disp, PF,
   MP, UBP, UFP eller SU (dispositionsforslag, projektforslag,
   myndighedsprojekt, udbudsprojekt, udførelsesprojekt, som udført) eller
   ingen. Projektets fase fra *File → Settings* foreslås.
3. Lad *Revision* stå tom, som dansk praksis er: Rapporten har ingen
   revision, før den udsendes, og første udsendelse giver A. Projektets
   egen betegnelse (f.eks. `P01`) kan skrives i stedet.
4. Klik på *Create*. Billeder af alle issues tages først.

En ny rapport starter med kapitlerne fra C402: *Indledning*, *Grundlag* med
*Bygningsmodeller* og *Software*, *Konsistens- og kollisionskontrollen* med
*Generelle bemærkninger*, *Egenskaber*, *Informationsniveau*, *Geometri*,
*Kollisioner* og *Visuelle kontroller* samt *Konklusion*.

## Blokke

Rapporten består af blokke. Vælg en blok under *Contents* (eller klik på den
i forhåndsvisningen) for at redigere den.

- *Add block* tilføjer en blok efter den valgte.
- Pilene flytter den valgte blok op eller ned.
- Skraldespanden sletter den (*Delete block…*). Tidligere revisioner
  beholder deres.

| Blok | Indhold |
|---|---|
| *Tekst (frit afsnit)* | Et tomt afsnit: en overskrift og fri tekst, evt. med billeder |
| *Indledning* | Projekt, udarbejdet af, kontrolleret af, firma og fag med revisionens dato og fase og en tekst |
| *Bygningsmodeller* | Revisionens modelfiler med versioner og virksomheder |
| *Software* | OpenCheck-versionen og regelsættene med en tekst om, hvordan kontrollen er udført ud over OpenCheck |
| *Afsnit: Egenskaber* | Issues om manglende information |
| *Afsnit: Geometri* | Issues om dubletter og afstande |
| *Afsnit: Kollisioner* | Issues om kollisioner |
| *Afsnit: Informationsniveau* | [Informationskontrollerne (LOD)](Informationskrav-LOD): hvordan de er foretaget, og udfyldningsgraderne pr. IFC-fil og bygningsdel. Når klassifikationskoderne kontrolleres, også et kort om koderne |
| *Afsnit: Visuelle kontroller* | De [dokumenterede kontroller](Dokumenterede-kontroller) |
| *Issues* | Issues valgt alene ud fra filtre |

Alle blokke har:

| Indstilling | Betydning |
|---|---|
| *Heading* | Overskriften. Kapitler og afsnit nummereres (1, 2, 2.1 osv.) |
| *Level* | *Chapter* eller *Section* |
| *Start on a new page* | Sideskift før blokken, i PDF og i Word |
| *Text* / *Comment above the data* | Teksten i en tekstblok eller kommentaren over data i de øvrige. En tom linje starter et nyt afsnit |
| *Pictures* | Skærmbilleder, der vises efter teksten, se nedenfor |

Blokke med issues har desuden **Show issues** med filtre for *Criticality*,
*Status*, *Responsible* og *Rulesets*. Er intet valgt i en række, vises alt.
Nedenunder kan hvert issue fravælges eller få en *Comment in the report*.
Blokkene med dokumenterede kontroller og informationskontroller viser dem
med et flueben hver, så en kontrol kan udelades.

**Indledningsblokken** har to grupper af felter. *Prepared by*, *Checked
by*, *Company* og *Disciplines* hører til rapporten og bevares til dens
næste revisioner. *Phase* og *Date* under *This revision* hører til den
viste revision: Datoen printes, som den er skrevet (`2026-11-04` eller
`04.11.2026`); er feltet tomt, bruges datoen for udsendelsen, eller for
oprettelsen mens revisionen er kladde. Revisionsbetegnelsen gives, når
revisionen udsendes eller oprettes.

### Billeder i en blok

Enhver blok kan have skærmbilleder, f.eks. af noget set i modellen, som
data ikke viser.

- *Paste picture* tager billedet fra udklipsholderen, f.eks. et
  skærmbillede taget med Win+Skift+S. Ctrl+V, mens blokken er åben, gør det
  samme.
- *Add picture…* vælger en PNG-fil.
- Hvert billede vises som miniature med *Remove*.

Billederne følger blokkens tekst i PDF, i Word og i forhåndsvisningen og
tilpasses layoutet: Et bredt skærmbillede fylder tekstspaltens bredde, et
lille udsnit vises i egen størrelse (mindst halv spaltebredde), og et højt
billede holdes til en halv side. De gemmes med projektet ligesom
issue-billederne.

## Revisioner og faser

En rapport hører til en fase og har sine revisioner. Hver revision
fastfryser sine data, når den oprettes: issues med billeder, modellerne,
regelsættene, de dokumenterede kontroller og informationskontrollerne. Alle
revisioner bliver i projektet og kan åbnes og eksporteres igen.

**Udsend en revision**

1. Klik på *Issue revision…*.
2. *Revision* viser den betegnelse, revisionen udsendes som: `A` for en
   rapport uden revision, ellers dens egen. Ret den, hvis projektet bruger
   andre betegnelser.
3. Udfyld *Issued by* og *Change* (f.eks. "Opdateret efter kontrollen
   14/11").
4. Klik på *Issue and lock*. Revisionen låses og ser ens ud fremover;
   indledning og navn fastfryses med den.

**Nye data, ny version**

1. Kør kontrollen igen på de nye modeller, og opdatér issues.
2. Klik på *Update data → new version*. Tekster, valg og kommentarer føres
   videre, mens issues, billeder, modeller og kontroller hentes på ny.
3. Vælg mellem **næste revision** i fasen (B efter A osv.) og **ny fase**:
   Den følgende fase foreslås, og den nye version starter igen uden
   revision, så første udsendelse bliver A i den nye fase.
4. Er den aktuelle revision stadig en kladde, vælges først mellem *Renew
   the data of …* (bliv i kladden) og *Lock …, then a new version…*.

Listen under *Revisions* viser hver revision med fase, betegnelse og status.
Klik på en revision for at åbne den. Rapportens første side har en tabel
over revisionerne med fase, revision, dato, udsendt af og ændring.

## Forhåndsvisning

Forhåndsvisningen til højre har to tilstande:

| Tilstand | Viser |
|---|---|
| *Pages* | A4-siderne, som de udskrives og eksporteres til PDF, med sidehoved og sidefod |
| *Draft* | Rapportens tekst i ét stykke uden sider. Hurtigere, mens der skrives |

En blok, der vælges til venstre, rulles frem i visningen, og en blok, der
klikkes på i forhåndsvisningen, åbnes til redigering. Sideskift sat med
*Start on a new page* ses både i forhåndsvisningen og i eksporterne.

## Eksport

| Knap | Resultat |
|---|---|
| *Export PDF…* | Den viste revision som PDF, side for side som i forhåndsvisningen |
| *Export Word…* | Den viste revision som Word-dokument lavet ud fra rapportskabelonen |
| *Foreløbigt tryk* | Et flueben: Forhåndsvisning og begge eksporter får vandmærket "Foreløbigt tryk" hen over alle sider, til et prøvetryk, der tydeligt ikke er det gældende dokument |

Filen navngives efter projekt, rapport, fase og revision, f.eks.
`Skolen-K&K-rapport-PF-revA.pdf`. Billederne af issues tages før eksporten,
når det er nødvendigt. OpenCheck sætter selv PDF'en, så der skal ikke
bruges andre programmer.

## Word-skabelonen

Rapporterne laves ud fra en Word-skabelon. PDF og forhåndsvisning følger
samme skabelon, så de to ser ens ud.

1. *File → Settings… → Reports → Save standard template…* gemmer
   standardskabelonen (`OpenCheck report template.docx`).
2. Ret den i Word: logo, sidehoved og sidefod, sidetal, margener, teksten på
   forsiden og typografierne *Normal*, *Heading 1* og *Heading 2*
   (skrifttype, størrelse, farve, fed, afstand).
3. Vælg *File → Settings… → Choose template…* og filen (`.docx` eller
   `.dotx`). *Use the standard template* går tilbage til standarden.

Felter skrives som `{{navn}}` i teksten, sidehovedet eller sidefoden og
erstattes af rapportens værdier. `{{revisions}}` og `{{content}}` skal stå
alene i hvert sit afsnit. Billeder i skabelonen skal være PNG, JPEG eller
SVG for at blive vist i PDF'en. Forhåndsvisningen følger skabelonfilen, som
den er gemt.

| Felt | Indhold |
|---|---|
| `{{project}}` | Projektnavn |
| `{{report}}` | Rapportens navn |
| `{{revision}}` | Revisionsbetegnelse, f.eks. A; – så længe der ingen er |
| `{{date}}` | Revisionens dato som skrevet; ellers udsendt, eller oprettet mens den er kladde |
| `{{status}}` | Udsendt eller Kladde |
| `{{prepared_by}}` | Udarbejdet af |
| `{{checked_by}}` | Kontrolleret af |
| `{{company}}` | Firma |
| `{{disciplines}}` | Fag |
| `{{phase}}` | Fase, f.eks. Projektforslag (PF) |
| `{{data_date}}` | Dato for, hvornår data blev hentet fra kontrollen |
| `{{today}}` | Dato for eksporten |
| `{{opencheck}}` | OpenCheck-version |
| `{{revisions}}` | Revisionstabellen |
| `{{content}}` | Rapportens kapitler |

## Tips

- Skriv de generelle bemærkninger og konklusionen til sidst, når issues er
  på plads.
- Brug *Draft*, mens der skrives, og *Pages* før eksporten for at kontrollere
  sideskift.
- Send prøvetryk med *Foreløbigt tryk* slået til, og udsend revisionen, før
  den gældende PDF sendes, så den sendte version forbliver uændret.
- Start en ny fase frem for en ny rapport, når projektet går videre:
  Teksterne følger med, og revisionstabellen fortæller hele forløbet.

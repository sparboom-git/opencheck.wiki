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
2. Angiv *Name* (som standard `K&K-rapport`) og *First revision* (`A` eller
   projektets egen betegnelse, f.eks. `P01`).
3. Klik på *Create*.

En ny rapport starter med kapitlerne fra C402: *Indledning*, *Grundlag* med
*Bygningsmodeller* og *Software*, *Konsistens- og kollisionskontrollen* med
*Generelle bemærkninger*, *Egenskaber*, *Geometri*, *Kollisioner* og
*Visuelle kontroller* samt *Konklusion*.

## Blokke

Rapporten består af blokke. Vælg en blok under *Contents* (eller klik på den
i forhåndsvisningen) for at redigere den.

- *Add block* tilføjer en blok efter den valgte.
- Pilene flytter den valgte blok op eller ned.
- Skraldespanden sletter den (*Delete block…*). Tidligere revisioner
  beholder deres.

| Blok | Indhold |
|---|---|
| *Tekst* | En overskrift og fri tekst |
| *Indledning* | Projekt, udarbejdet af, kontrolleret af, firma, fag og fase med en tekst |
| *Bygningsmodeller* | Revisionens modelfiler med versioner og virksomheder |
| *Software* | OpenCheck-versionen og regelsættene med en tekst om, hvordan kontrollen er udført ud over OpenCheck |
| *Afsnit: Egenskaber* | Issues om manglende information |
| *Afsnit: Geometri* | Issues om dubletter og afstande |
| *Afsnit: Kollisioner* | Issues om kollisioner |
| *Afsnit: Visuelle kontroller* | De [dokumenterede kontroller](Dokumenterede-kontroller) |
| *Issues* | Issues valgt alene ud fra filtre |

Alle blokke har:

| Indstilling | Betydning |
|---|---|
| *Heading* | Overskriften. Kapitler og afsnit nummereres (1, 2, 2.1 osv.) |
| *Level* | *Chapter* eller *Section* |
| *Start on a new page* | Sideskift før blokken, i PDF og i Word |
| *Text* / *Comment above the data* | Teksten i en tekstblok eller kommentaren over data i de øvrige. En tom linje starter et nyt afsnit |

Blokke med issues har desuden **Show issues** med filtre for *Criticality*,
*Status*, *Responsible* og *Rulesets*. Er intet valgt i en række, vises alt.
Nedenunder kan hvert issue fravælges eller få en *Comment in the report*.

Dato og revision i indledningen kommer fra revisionen. De øvrige felter
bevares til rapportens næste revisioner.

## Revisioner

En rapport har sine revisioner (A, B osv. eller egne betegnelser). Hver
revision fastfryser sine data, når den oprettes: issues med billeder,
modellerne, regelsættene og de dokumenterede kontroller. Alle revisioner
bliver i projektet og kan åbnes og eksporteres igen.

**Udsend en revision**

1. Klik på *Issue revision…*.
2. Udfyld *Issued by* og *Change* (f.eks. "Opdateret efter kontrollen
   14/11").
3. Klik på *Issue and lock*. Revisionen låses og ser ens ud fremover.

**Nye data, ny revision**

1. Kør kontrollen igen på de nye modeller, og opdatér issues.
2. Klik på *Update data → new revision*. Tekster og valg føres videre, mens
   issues, billeder og modeller hentes på ny.
3. Er den aktuelle revision stadig en kladde, vælges mellem *Renew the data
   of …* (bliv i kladden) og *Lock …, then a new revision*.

Listen under *Revisions* viser hver revision med status. Klik på en revision
for at åbne den. Rapportens første side har en tabel over revisionerne.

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

Billederne af issues tages før eksporten, når det er nødvendigt. OpenCheck
sætter selv PDF'en, så der skal ikke bruges andre programmer.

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
| `{{revision}}` | Revisionsbetegnelse, f.eks. A |
| `{{date}}` | Revisionens dato (udsendt, eller oprettet mens den er kladde) |
| `{{status}}` | Udsendt eller Kladde |
| `{{prepared_by}}` | Udarbejdet af |
| `{{checked_by}}` | Kontrolleret af |
| `{{company}}` | Firma |
| `{{disciplines}}` | Fag |
| `{{phase}}` | Fase |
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
- Udsend revisionen, før PDF'en sendes, så den sendte version forbliver
  uændret.

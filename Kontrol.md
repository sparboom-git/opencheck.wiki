# Kontrol (regelsæt)

[English](Check) · **Dansk**

[Brugervejledning](Brugervejledning) › Kontrol

Fanen **Check** kører regelsæt mod de indlæste modeller: kollisioner,
dubletter, informationskrav (LOD) og IDS-filer. Regelsættene står til
venstre, 3D-visningen i midten og resultaterne til højre.

## Tilføj regelsæt

Et nyt projekt har ingen regelsæt.

1. Klik på **Add** under *Rulesets*.
2. Vælg et indbygget regelsæt eller et af de øvrige punkter:

| Punkt i *Add* | Funktion |
|---|---|
| *Clash: between disciplines* | Hver indlæst model mod de andre |
| *Clash: within each model* | Hver model kontrolleres for sig. Fittings, armaturer og spjæld, der er forbundet med kanal eller rør i deres eget system, og beklædninger som isolering bliver ikke meldt |
| *Model quality: duplicates* | Elementer i samme model med samme form, der ligger oven i hinanden |
| *Information: LOD DK* | Bygningsdele skal have den information, deres LOD-niveau kræver |
| *Work in progress* | *Clearance: MEP near structure*, *Electrical: cable tray clearances*, *Ventilation: clearances*. Ikke færdige: Reglerne kan overse ting eller melde for meget |
| *Import ruleset file…* | Et regelsæt som `.toml`-fil |
| *Import IDS…* | En buildingSMART IDS 1.0-fil, som kontrolleres som en informationsregel |
| *Download ruleset guide for AI…* | En beskrivelse af regelsætformatet i Markdown. Giv den til en sprogmodel sammen med kravene, og importér den TOML-fil, den skriver |
| *Export LOD requirements as IDS…* | De indbyggede informationskrav på projektets niveau som IDS 1.0-fil til andre programmer |

Regelsættene gemmes i projektet. Regelsæt mærket **WIP** er under
udvikling, og resultaterne skal bruges med forsigtighed. De tilbydes kun,
når *Use features under development* er slået til under
*File → Settings… → WIP*, se
[Indstillinger og projektfiler](Indstillinger-og-projektfiler).

## Regelsættets kort

Hvert tilføjet regelsæt har et kort:

| På kortet | Betydning |
|---|---|
| Afkrydsningsfelt | Slå regelsættet til eller fra. Et fravalgt regelsæt køres ikke, men beslutninger og issues bevares |
| *Runs on* | *All models* eller kun de modeller, der sættes flueben ved |
| *Level* | Kun på informationsregelsæt: projektets LOD-niveau (se nedenfor) |
| *Classification* | Kun på *Information: LOD DK*, med WIP slået til: kontrollér også selve klassifikationskoderne mod det klassifikationssystem, der vælges ved siden af fluebenet (se nedenfor) |
| *Where to look…* | Kun på informationsregelsæt: hvor hver oplysning læses fra |
| *Leave out…* | Udelad elementer af kontrollen (se nedenfor). Antallet af aktive rækker står i parentes |
| *… rules* | Fold ud for at se reglerne med alvorlighed og en kort beskrivelse |

Der er ingen knap til at fjerne regelsættet på kortet. Et regelsæt fjernes i
Ruleset Manager med en advarsel (se nedenfor).

## Udelad elementer (Leave out…)

**Leave out…** på et regelsæts kort åbner en tabel, hvor hver række udelader
elementer af kontrollen, f.eks. isolering, møbler i en model eller elementer
med et bestemt typenavn. Knappen findes på alle regelsæt undtagen
informationsregelsættene.

1. Klik på **Leave out…** på kortet.
2. Klik på *Add row*.
3. Udfyld rækken fra venstre mod højre:

| Kolonne | Betydning |
|---|---|
| *Model* | Det fag, hvis modeller rækken gælder for, eller *Any model* |
| *Category* | Slags element, f.eks. *Walls*, *Ducts*, *Coverings (insulation, ceilings)*, *All installations*, *Any category* eller *Other IFC class* |
| *Property* | Valgfri: *Name*, *Type*, *Material*, *System*, *Tag*, *Description*, *GlobalId* eller en egenskab som *Set.Property*. Der kan søges i de egenskaber, der findes i modellerne |
| *Operator* | *contains*, *is*, *is not*, *starts with* eller *exists* |
| *Value* | Den tekst, der sammenlignes med (bruges ikke med *exists*) |
| *Leaves out* | Hvor mange elementer med geometri i de indlæste modeller rækken udelader |

Afkrydsningsfeltet forrest i rækken slår rækken fra uden at slette den.
Skraldespanden sletter rækken. Kør kontrollen igen for at se virkningen.

Den samme tabel vises under hver regel i Ruleset Manager som *Leave out*.
Rækkerne gemmes i projektet og i eksporterede `.toml`-filer som
`[[rule.exclude]]`.

## Kør kontrollen

1. Sæt flueben ved de regelsæt, der skal køres.
2. Klik på **Run check**. En statuslinje vises under kørslen.
3. Er der sat et arbejdsområde (*Edit view* under fanen Model), viser linjen
   over knappen, hvor mange elementer der kontrolleres. *Reset* fjerner
   området.

Kør kontrollen igen efter ændringer i modeller, regelsæt eller
arbejdsområde. Beslutningerne om fundene bevares mellem kørslerne.

## Resultater

Panelet til højre har tre faner: **Results**, **Issues** og **Pre-sort**.
Issues er beskrevet under [Issues og BCF](Issues-og-BCF).

**Results** har en fane pr. regelsæt og *All* med et afsnit for hvert
regelsæt. For kollisionsregelsæt vises:

- **Overview (discipline vs discipline)**: en matrix med fund pr. fagpar.
- **Findings per pair**: fundene for hvert fagpar, grupperet efter slags
  komponent (vægge, kanaler, rør osv.). *Group by* vælger, hvilket af de to
  fag grupperne følger.

Resultaterne grupperes efter det fag, hver model har i OpenCheck, og ikke
efter regelsættet.

Filtre øverst: status (*Open*, *Accepted*, *Rejected*, *Issues*), kategori
(C1, C2, C3, *No category*), alvorlighed og regel. Tallet viser, hvor mange
fund der passerer filtrene.

### Gennemgå et fund

1. Klik på et fund. De to elementer vises i deres modellers farver, resten af
   modellen bliver gennemsigtig, og fundet åbnes i et vindue.
2. Gå videre med *Next finding* og *Previous finding*.
3. Afgør fundet: **Accept** (et rigtigt problem, der skal håndteres) eller
   **Reject** (ikke et problem). *Reset* fjerner beslutningen.

### Flere fund ad gangen

Sæt flueben ved fund med Ctrl+klik eller Shift+klik, eller ved en hel
gruppe. Linjen nederst giver derefter disse muligheder:

| Knap | Funktion |
|---|---|
| *Add to issues* / *Add as one issue (n)* | Saml de afkrydsede fund i ét issue |
| Pilen ved siden af | *As n separate issues* eller *Add to an existing issue* |
| *Accept* / *Reject* | Afgør alle afkrydsede fund |
| *Approve suggestions (n)* | Godkend de foreslåede kategorier (se Pre-sort) |
| *Show* | Vis de afkrydsede fund i 3D |
| *Clear* | Fjern alle flueben |

## C1, C2, C3 og forsortering

OpenCheck bruger kritikalitetskategorierne fra dansk praksis for
konsistens- og kollisionskontrol:

| Kategori | Betydning | Ved godkendelse |
|---|---|---|
| C1 | Ikke kritisk. Al støj (aftalte og teoretiske overlap) er C1 | Fundet markeres som *not a problem* (Reject) |
| C2 | Kritisk: påvirker kvalitet, økonomi, tid eller udførelse | Et issue med kritikalitet C2 |
| C3 | Meget kritisk: håndteres først | Et issue med kritikalitet C3 |

**Forsortering** markerer kendt støj som C1-forslag, så støjen ikke skal
gennemgås manuelt. Den indstilles pr. kollisionsregel i Ruleset Manager
under *Pre-sorting*:

| Indstilling | Betydning |
|---|---|
| *Suggest known noise as C1 after each check* | Til: Forsorteringen køres efter hver kontrol. Fra: Knappen *Pre-sort* under fanen Pre-sort kører den efter behov |
| *Shallower overlaps are noise* | Overlap med mindre dybde end dette er støj (0: fra) |
| *Insulation around its own pipe or duct* | Isolering, der kolliderer med det rør eller den kanal, den sidder på |
| *The same element in two models* | Samme element modelleret i to modeller |
| *Penetrations at a planned opening* | Ved et `IfcOpeningElement` eller elementer med navne som provision for void, opening, udsparing eller hulafsætning |
| *Clashes you marked as noise* | Slags kollisioner, der er tilføjet med *C1 pre-sort* i et fund (*Same types* eller *Same classes*). *No longer noise* fjerner en |

Fanen **Pre-sort** viser fundene med deres forslag: et mærke som `C2 80%`
og forslaget med begrundelse, når fundet åbnes. Filtrér med *With a
suggestion*, *Suggested noise*, *Suggested C1* osv. Derefter:

- ét fund: *Approve* eller *Approve as* en anden kategori;
- de afkrydsede fund: *Approve suggestions*;
- mange på én gang: *Approve* ved antallene, f.eks. *Noise, 90 % sure or
  more*;
- *Dismiss* fjerner et forslag.

Forslag kan også komme fra Claude Desktop via *File → Claude connection…*.
Claude foreslår, brugeren godkender. Se
[Claude-forbindelse](Claude-forbindelse).

## Ruleset Manager

**Ruleset Manager** under fanen Check opretter og redigerer regelsæt og
regler. Den åbnes som en dialog, der kan flyttes ud i sit eget vindue.

Listen til venstre har tre dele:

- **In this project**: projektets regelsæt. *New ruleset* opretter et tomt.
- **Built-in**: OpenChecks regelsæt, som ikke kan ændres. *Add to project*
  tilføjer et, og *Duplicate* laver en redigerbar kopi med eget id.
  Regelsæt under udvikling er mærket **WIP**.
- **My library**: egne regelsæt, gemt på computeren til brug i andre
  projekter. *Save to library* på et projektregelsæt lægger det her.

For et valgt regelsæt: *Run only this*, *Export…* (som `.toml`),
*Duplicate*, *Save to library* og *Remove from project…*.

**Fjernes et regelsæt**, vises en advarsel med det, der går tabt: fundene i
de aktuelle resultater, accepterede og afviste fund, kategorier og forslag
samt issues lavet ud fra fundene, som mister dem. Det kan ikke fortrydes.
Sæt flueben ved *I understand that this is lost*, og klik på *Remove
ruleset*. Skal regelsættet blot ikke køres, fjernes fluebenet på kortet i
stedet. Så bevares alt.

### Redigér en regel

> Formularerne til kollisionsregelsæt bliver snart lavet om. Afsnittet er
> derfor holdt kort.

| Felt | Betydning |
|---|---|
| *Name* | Reglens navn |
| *Check* | *Clash*, *Clearance*, *Duplicates*, *Information*, *Free zone* eller *Script* |
| *Severity* | *Critical*, *Moderate* eller *Low* |
| *Tolerance* | Kollision: Se bort fra gennemskæringer op til denne dybde. Afstand: Meld par, der er tættere end dette. Dubletter: største forskydning mellem to kopier |
| *Compare* | *Between models*, *Within a model* eller *Any pair* |
| *Group A* / *Group B* | Hvilke elementer der kontrolleres mod hvilke: fag, IFC-klasser (inkl. undertyper), undtagne klasser og egenskabsbetingelser |
| *Advanced → Rule id* | Skal holdes uændret, da beslutningerne om fundene er knyttet til det |

**Try the rule** viser, hvor mange elementer hver gruppe rammer. *Show
matches in 3D* viser dem, og vælges et element i 3D-visningen, forklares
det, hvorfor elementet er med i en gruppe eller ej.

Frirum og scriptregler er beskrevet i
[ruleset-authoring.md](https://github.com/sparboom-git/opencheck/blob/main/docs/ruleset-authoring.md)
og [rule-scripts.md](https://github.com/sparboom-git/opencheck/blob/main/docs/rule-scripts.md)
(på engelsk). For scriptregler giver *Copy prompt* en sprogmodel det, den har
brug for, og *Use the answer* sætter dens kode og parametre ind.

## Informationskrav (LOD)

Regelsættet *Information: LOD DK* kontrollerer, at bygningsdelene har den
information, deres informationsniveau kræver: klassifikation, type,
dimensioner, etage osv.

1. Tilføj *Information: LOD DK*.
2. Angiv projektets niveau under *File → Project information level* eller
   *Level* på regelsættets kort. Niveauerne er LOD 200 DK, LOD 300 DK og
   LOD 325 DK.
3. Har en model et andet niveau: ⋮ på modellens kort under fanen Model →
   *Information level*. Modeller uden eget niveau følger projektet.
4. Kør kontrollen.

Resultaterne viser **Information: fill rate per building part** pr.
IFC-fil med andelen af krævede værdier, der er udfyldt, for hver bygningsdel
og egenskab, og **Missing information per discipline** med hvert element og
det, der mangler.

Med WIP slået til kan der sættes flueben ved **Classification** på kortet.
Så kontrolleres også selve koderne mod et klassifikationssystem i en navngiven udgave, indtil
videre BIMTypeCode 2022 DK: at koden findes i listen, at type-ID'et
begynder med den, og at den passer til elementet, f.eks. ingen rørkode på
en væg. Klassifikationskoden og type-ID'et læses så kun der, hvor systemet
har dem, og en CCS- eller CCI-kode alene tæller ikke længere. Resultaterne
får **Classification: BIMTypeCode 2022 DK** og **Wrong classification per
discipline** mellem de to andre dele. Se
[Klassifikationskoder](Informationskrav-LOD#klassifikationskoder-wip).

Den samme information kan ligge forskellige steder i forskellige projekter
(en egenskab, en klassifikation, typenavnet osv.). **Where to look…** på
kortet åbner et vindue, hvor kilderne til hver egenskab vælges, for alle
bygningsdele eller for én, hvor det kan accepteres, at en egenskab ikke er i
modellerne, og hvor det ses, hvor den blev fundet. *Apply* bruger valgene
fra næste kontrol. Den fulde vejledning med resultater, redigeringsvinduet
og rapportblokken står under [Informationskrav (LOD)](Informationskrav-LOD).

## IDS

1. Vælg *Add → Import IDS…* og en IDS 1.0-fil (`.ids` eller `.xml`).
2. Filen gemmes i projektet og køres som en informationsregel.
3. Den anden vej: *Add → Export LOD requirements as IDS…* gemmer de
   indbyggede krav på projektets niveau som IDS-fil.

## Tips

- Start med *Clash: between disciplines* og *Information: LOD DK*. Tilføj
  *Clash: within each model*, når modellerne er stabile.
- Reject er ikke det samme som at slette: Et afvist fund forbliver afvist i
  senere kørsler.
- Slå forsortering til på kollisionsreglerne før den første kørsel på et
  stort projekt.

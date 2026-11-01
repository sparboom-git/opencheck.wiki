# Issues og BCF

[English](Issues-and-BCF) · **Dansk**

[Brugervejledning](Brugervejledning) › Issues og BCF

Et **issue** er et problem, som nogen skal løse: et eller flere fund med en
titel, en kritikalitet, ansvarlige fag og et viewpoint. Det er issues, der
kommer med i rapporten, BCF-filen, Excel-projektmappen og Dalux.

Issues ligger under fanen **Issues** i panelet til højre under fanen Check.

## Opret issues

1. Sæt flueben ved fundene under *Results* (Ctrl+klik, Shift+klik eller hele
   grupper).
2. Klik på *Add to issues* (eller *Add as one issue*). Pilen ved siden af
   giver *As n separate issues* og *Add to an existing issue*.
3. Udfyld dialogen, og klik på *Create issue*.

| Felt | Betydning |
|---|---|
| *Title* | Dannes automatisk ud fra fundene, hvis der ikke skrives en titel. Oprettes flere issues på én gang, får hvert sin titel |
| *Criticality* | C1 ikke kritisk, C2 kritisk, C3 meget kritisk |
| *Status* | *Open*, *In progress*, *Resolved*, *Closed* |
| *Responsible* | De ansvarlige fag. Som standard fagene for de modeller, elementerne kommer fra. Klik på et fag for at tilføje eller fjerne det |
| *Assigned to* | Én person angivet med initialer (f.eks. `ABC`). Initialer, der er brugt før, bliver foreslået igen, og med BCF Live også personerne i Dalux-projektet |
| *Description* | Hvad der skal gøres, og af hvem |

Issuet gemmer viewpointet, som det er, da issuet oprettes: kamera, snitplan,
skjulte elementer og om resten af modellen var gennemsigtig. Hvert objekt
beholder sit IFC GlobalId og sit Revit Element ID.

Hvert issue viser, hvem der har oprettet det, under **Issued by** i
detaljerne: ens initialer (*File → Settings… → You*, som standard ens
Windows-brugernavn med store bogstaver, når det er kort, f.eks. `DSP`) eller
*Claude* for issues, Claude har oprettet gennem
[Claude-forbindelsen](Claude-forbindelse), med et ✦ i listen. Issues fra før
version 0.3.1 viser `–`.

## Arbejd med issues

Klik på et issue i listen for at åbne det. Ud over felterne ovenfor vises:

- **Findings**: de fund, der er samlet i issuet. Vis et fund i 3D, eller tag
  det ud af issuet.
- **Components**: elementerne med Revit ID og IFC GlobalId.
- *Update view*: gem det, der vises på skærmen nu, som issuets visning.
- **Issued by**: hvem der har oprettet issuet, og hvornår.
- *Remove*: slet issuet.
- *Comments on the server*: hent og skriv kommentarer med BCF Live.

**Filter** øverst til højre under fanen Issues viser kun de issues, én
person (eller Claude) har oprettet, eller som er oprettet på én bestemt dag,
med antallet ud for hvert valg. *Showing x of y issues* over listen viser,
at et filter er slået til, og *Show all* slår det fra. Med et filter slået
til eksporterer *Export* uden afkrydsede issues de viste issues.

Issues lægges sammen ved at sætte flueben ved to eller flere og klikke på
*Merge into one issue*. Det første afkrydsede issue beholder sin titel, og
fund og komponenter lægges sammen.

**Solved by update.** Når en model opdateres (*Update model…*), og ingen af
et issues fund findes længere, bliver issuet markeret *Solved by update* i
stedet for at blive slettet.

## Eksport

*Export* nederst under fanen Issues eksporterer de afkrydsede issues eller
alle, hvis ingen er afkrydset.

| Punkt | Resultat |
|---|---|
| *BCF file (.bcfzip)…* | BCF 2.1 med billeder og viewpoints til andre BCF-programmer |
| *Excel (.xlsx)…* | En projektmappe i A4 stående: én række pr. issue med felterne, et billede og objekternes Revit ID og GlobalId samt et ark med de modelfiler, kontrollen bygger på |

Der tages et billede af hvert issues viewpoint før eksporten, så den tager
lidt tid.

### Excel-skabelonen

Projektmappen laves ud fra en skabelon: OpenChecks standardskabelon eller en
egen skabelon med firmaets navn og layout.

1. *File → Settings… → Excel export → Save standard template…* gemmer
   standardskabelonen.
2. Ret den i Excel: logo, farver, skrifttyper, kolonner og deres
   rækkefølge, sidehoved og sidefod, papir og retning. Gem den som `.xlsx`.
3. Vælg *File → Settings… → Choose template…* og filen. Eksporterne bruger
   den fremover. *Use the standard template* går tilbage til standarden.

Felter skrives som `{{navn}}` i en celle, i sidehovedet eller i sidefoden.
En række med et issuefelt (`{{issue.title}}`, `{{issue.image}}` osv.)
gentages for hvert issue, og en række med et filfelt (`{{file.name}}` osv.)
for hver modelfil. *Fields a template can use* under Settings viser dem
alle, og
[excel-templates.md](https://github.com/sparboom-git/opencheck/blob/main/docs/excel-templates.md)
(på engelsk) beskriver reglerne. Rækker, der gentages, skal stå i
almindelige celler og ikke i en Excel-tabel.

## BCF Live (Dalux)

BCF Live deler issues direkte med en BCF API 2.1-server. Dalux er den
første. Kun i desktopprogrammet.

### Forbind

1. Fanen Issues → **Connect to Dalux…**.
2. Kontrollér **Url**: den BCF-adresse, Dalux oplyser, f.eks.
   `https://node1.field.dalux.com/service/`.
3. **Authenticate** åbner Dalux' loginside i browseren. Log ind der, så
   vender browseren tilbage til OpenCheck. OpenCheck ser aldrig adgangskoden.
4. Hent listen under **Projects** (↻), og vælg projektet.

Login gemmes for din Windows-bruger og aldrig i projektfilen. Projektfilen
husker kun, hvilket BCF-projekt issues hører til. **Advanced** (client id,
client secret, login port, PKCE) ændres kun, hvis serverens ejer har givet et
client id til OpenCheck.

### Værdikobling

Første gang et projekts værdier hentes, kobles OpenChecks værdier med
serverens under **Value mapping**: hver status, kritikalitet (C1-C3),
emnetype, fase og hver person, der er brugt i issues. *Automatic* kobler
efter navn, og initialer kobles også til en e-mailadresse, der begynder med
dem. Klik på **Save mapping**. Koblingen gemmes i projektet, så alle, der
åbner det, sender de samme værdier. *Reset to automatic* glemmer koblingen.

**Responsible per discipline**: en standardperson pr. fag. Et issue uden
egen tildelt person går til personen for det første ansvarlige fag.

### Send og synkronisér

| Knap | Funktion |
|---|---|
| *Send changes (n)* / *Send ticked (n)* | Opretter et emne for hvert nyt issue og opdaterer emnerne for ændrede issues. Nye emner får viewpoint og billede |
| *Sync* | Henter status, tildelt person, titel og prioritet for alle sendte issues, projektets personer og statusser og kommentarerne til det åbne issue |
| *Open connection log* | Alle forespørgsler til serveren og svarene, uden adgangskoder og tokens |
| *Stop sharing with this project* | Afbryd forbindelsen mellem projektfilen og BCF-projektet |

Vinduet viser dine rettigheder i projektet. Uden ret til at oprette emner
bliver nye issues ikke sendt. Spørg projektadministratoren i Dalux. Se
[bcf-live.md](https://github.com/sparboom-git/opencheck/blob/main/docs/bcf-live.md)
(på engelsk).

## Tips

- Saml fund, som én person løser på én gang, i ét issue, f.eks. alle
  kollisioner mellem en kanal og bjælkerne på en etage.
- Brug *Update view* til at give issuet et tydeligt billede før eksporten.
- Udelad `{{issue.image}}` i Excel-skabelonen for at få en hurtig eksport
  uden billeder.

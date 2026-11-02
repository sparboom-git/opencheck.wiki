# Modeller og 3D-visning

[English](Models-and-3D-view) · **Dansk**

[Brugervejledning](Brugervejledning) › Modeller og 3D-visning

Fanen **Model** rummer projektets modeller: modellisten og modeltræet til
venstre, 3D-visningen i midten og egenskaberne for det valgte element til
højre.

## Indlæs modeller

1. Brug *File → Add IFC models…*, knappen **Add models** øverst til højre,
   eller træk IFC-filerne ind i vinduet. IFC2x3, IFC4 og IFC4x3 kan blandes.
2. Hver fil bliver sin egen model med et kort i listen under **Models**.
3. Kontrollér **faget** i rullelisten på hvert kort. Faget bliver gættet ud
   fra filnavnet (f.eks. `ARK`, `KON` eller `K`, `VVS`, `VENT`, `EL`, også
   med `Z` foran som i `ZEL`) og ellers ud fra elementklasserne i modellen.

Faget har betydning: Kollisionsresultaterne grupperes efter fag, regelsæt og
visuelle kontroller vælger modeller efter fag, og issues får deres
ansvarlige fag herfra.

| Fag (som i programmet) | Kode |
|---|---|
| Architectural | ARC |
| Structural | STR |
| Ventilation | VEN |
| Plumbing | PLU |
| Electrical | ELE |
| Sprinkler | SPR |
| Landscape | LAN |
| Infrastructure | INF |
| Unknown | UNK |

### Modellens kort

| På kortet | Funktion |
|---|---|
| Øje | Skjul eller vis hele modellen |
| Farveprik | Modellens farve: navnet i modeltræet, elementerne i kollisioner og faget i resultaterne. Klik for at vælge en anden. Farven gemmes i projektet |
| Rulleliste med fag | Angiv faget |
| `rev … · … · … elements` | Revision i projektet, dato og antal elementer. Hold musen over for at se, hvornår modellen sidst blev opdateret |
| ↻ / *Update model…* | Indlæs en nyere version af samme IFC-fil. Kontrollerne køres igen, og issues, hvis kollisioner er forsvundet, bliver markeret **Solved by update** i stedet for at blive slettet (kun desktop) |
| ⋮ → *Information level* | LOD-niveau for denne model eller *Same as project*. Se [Kontrol](Kontrol#informationskrav-lod) |
| × / *Remove model* | Fjern modellen fra projektet |

## Modeltræ og egenskaber

**Model tree** viser den rumlige opbygning af hver model: projekt, grund,
bygning, etager og elementerne på dem, grupperet efter klasse. Søgefeltet
finder elementer efter navn, klasse eller GlobalId.

Højreklik på en etage, en klasse (f.eks. alle bjælker på en etage) eller et
element i træet: *Isolate (hide everything else)*, *Hide*, *Show*, *Select*
eller *Zoom to*.

**Properties** til højre viser det valgte element: navn, klasse, GlobalId,
predefined type, object type, beskrivelse, tag, type, etage, model og fag og
derefter egenskabssæt, mængder, klassifikationer, materialer og systemer.
Klik på en værdi for at kopiere den. Er flere elementer valgt, vises de i en
liste, og et klik viser det enkelte element. Under fanerne Check og Visual
Check åbnes egenskaberne i et vindue fra knappen *Properties of the selected
element* på værktøjslinjen.

## Navigation

| Input | Handling |
|---|---|
| Venstre træk | Drej om punktet under markøren |
| Højre eller midterste træk | Panorér |
| Scroll | Zoom mod markøren |
| Klik / Ctrl+klik | Vælg / føj til det valgte |
| Dobbeltklik | Zoom til element |
| F, Home | Zoom til det valgte, zoom til alt |
| W A S D (eller piletasterne), Q E | Flyt, ned / op (Shift = hurtigere) |
| Esc | Stop gåtur eller måling, ryd det valgte eller vis alt |

## Tastaturgenveje

| Tast | Handling |
|---|---|
| H | Skjul det valgte |
| Shift+H | Vis alt |
| I | Isolér det valgte |
| X | X-ray (med fund vist: gør resten af modellen omkring dem gennemsigtig, eller vis den igen) |
| C | Snit lige over det valgte |
| P | Parallelvisning uden perspektiv |
| M | Lasermåling |
| Delete | Fjern målingerne (under måling) |
| K | Kollisionsmarkører (efter en kontrol) |
| Ctrl+N, Ctrl+O, Ctrl+S, Ctrl+Shift+S | Nyt, åbn, gem, gem som projekt |
| F12 | Billedtid og skærmskalering i statuslinjen |

Den samme liste vises i kort form i egenskabspanelet, når intet er valgt.

## Værktøjslinjen i 3D

Værktøjslinjen ligger i 3D-visningen. Fra venstre mod højre:

| Knap | Funktion |
|---|---|
| Hus | *Fit everything in view (Home)* |
| Hjørner | *Zoom to selection (F)* |
| Parallel view | Ingen perspektiv, som en opstalt eller en plan (P). Pilen ved siden af giver de faste visninger: *Top (plan)*, *Front, from the south*, *Back, from the north*, *Left, from the west*, *Right, from the east*. Sidevisningerne er altid parallelle |
| Isolér | *Isolate selection (I)* |
| Øje med streg | *Hide selection (H)* |
| Øje | *Show everything (Shift+H)* |
| X-ray | *X-ray (X)*: Alt bliver gennemsigtigt. Med fund vist giver et klik et valg for resten af modellen: *Shown* (vist), *Ghosted* (svag og grå) eller *Hidden* (kun fundenes elementer tegnes). Billeder til issues og eksport er altid med gennemsigtig rest |
| Saks | *Section: cut just above the selected object (C)* |
| Lineal | *Measure (M)* |
| Halv firkant | *Show spaces*: vis eller skjul rummene (`IfcSpace`) |
| Person | *Walk* |
| Sigtekorn | Kollisionsmarkører (K), efter en kontrol |
| Liste | *Properties of the selected element* (fanerne Check og Visual Check) |

### Snit

1. Vælg et element, og tryk på **C** (eller saksen). Modellen bliver
   snittet lige over elementet.
2. Træk i saksen for at flytte snittet op og ned. Dobbeltklik på saksen for
   at fjerne snittet.
3. Et lodret snit laves ved at højreklikke på en flade i 3D-visningen, f.eks.
   en væg, og vælge *Section parallel to this face*. Træk i saksen for at
   flytte snittet vinkelret på planet.

### Måling

1. Tryk på **M**. Laseren virker som en håndholdt laserafstandsmåler: Den
   sidder på fladen under markøren og måler vinkelret ud fra den til den
   næste flade. Aflæsningen følger markøren.
2. Klik for at beholde en aflæsning.
3. Ctrl+klik på to punkter for at måle fra punkt til punkt. Punkterne
   snapper til hjørner og kanter.
4. **Delete** fjerner aflæsningerne. **Esc** eller **M** afslutter målingen.

### Gåtur

1. Klik på personknappen.
2. Klik på et gulv for at stå der.
3. Gå i øjenhøjde med W A S D (Shift = hurtigere), træk for at se dig
   omkring, scroll for at tage et skridt, og Ctrl+klik på et gulv for at
   flytte dertil. **Esc** stopper gåturen.

### Etagefilter

Når der er indlæst modeller, kan rullelisten øverst til venstre i
3D-visningen vise én etage ad gangen eller *All storeys*.

### Kollisionsmarkører

Efter en kontrol viser **K** (eller sigtekornsknappen) en cirkel ved hver
kollision i nærheden: inden for 15 m af øjet under en gåtur og ellers af det
punkt, der ses på. Farven er kategorien (C3 rød, C2 orange, C1 grå). Et
flueben eller et flag betyder, at kollisionen er afgjort eller ligger i et
issue. Hold musen over for at se kollisionen, og klik for at åbne den i et
vindue med de samme handlinger som under fanen Check. Højreklik på knappen
for at vælge, hvilke kollisioner der vises (filtrene fra fanen Check), og
afstanden. *Only the ticked findings* viser kun markører for de fund, der er
sat flueben ved i listen under fanen Check, uanset afstand. Ctrl+klik (eller
Shift+klik) på markører vælger flere kollisioner: de får et sigtekorn, og
*n picked in 3D* i fundvinduet og under listen på fanen Check accepterer,
afviser eller samler dem i ét issue på én gang. Fluebenene i listen bliver,
som de er, så de kollisioner, man ser på, bliver i visningen, og afgjorte
kollisioner vises på deres markør. Et almindeligt klik på en markør åbner den
ene kollision og starter valget forfra. Et klik på et element viser dets
egenskaber.

### Højreklik i 3D-visningen

Genvejsmenuen har kollisionsmarkørerne og deres afstand, fundvinduet,
egenskabsvinduet, *Zoom to selection*, *Section above selection*, *Section
parallel to this face*, *Isolate*, *Hide* og *Show all*.

## Arbejdsområde (Edit view)

Afgræns det, der vises og kontrolleres, til den del af bygningen, du har
ansvaret for. IFC-filerne bliver ikke ændret.

1. Klik på **Edit view** nederst i modellisten. Visningen skifter til **Top
   view**.
2. Træk et rektangel omkring det område, der skal med. Træk inde i
   rektanglet for at flytte det, træk i kanterne for at ændre størrelsen,
   eller tegn et nyt.
3. Valgfrit: Klik på *Align to element* og derefter på et element, f.eks. en
   væg. Visningen og rektanglet drejes efter elementet.
4. Valgfrit: Skift til **Side view** for at afgrænse i højden. Træk i den
   nederste og øverste linje (de snapper til etagerne), eller vælg *From* en
   etage *to* en anden.
5. Klik på *Save*. Kun elementer, der rører området, bliver vist og
   kontrolleret. Modellisten viser hvor mange.

*Reset view* viser og kontrollerer hele modellen igen. *Clear* fjerner
rektanglet under redigeringen, og *Cancel* (eller Esc) afslutter uden
ændringer. Fanen Check viser arbejdsområdet over *Run check* med sin egen
*Reset*.

## Tips

- Angiv fagene før den første kontrol. Ændres de senere, ændres
  grupperingen af resultaterne.
- Skjulte elementer og elementer uden for arbejdsområdet indgår heller ikke
  i de visuelle kontroller.
- *File → Theme* skifter mellem det lyse design (Grafit) og et mørkt.

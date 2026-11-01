# Visuel kontrol

[English](Visual-Check) · **Dansk**

[Brugervejledning](Brugervejledning) › Visuel kontrol

Fanen **Visual Check** farver modellen, så et mønster, eller et brud på det,
kan ses med det samme, og viser problemerne i en liste. Kontrollerne og
deres indstillinger står til venstre, resultaterne til højre.

## Brug af en visuel kontrol

1. Klik på **Add** under *Visual checks*, og vælg en kontrol. Kontrollerne
   tilføjes enkeltvis, da det ikke altid giver mening at køre dem alle.
2. Indstil kontrollen (se de enkelte kontroller nedenfor). *Models* vælger de
   fag, hvis modeller indgår. Er der ingen model af de fag, angives faget
   under fanen Model.
3. Vælg *Selection*: *All elements in these models* eller *Selected
   elements only*.
4. Klik på **Analyse**. Modellen bliver farvet.
5. Læs resultatet til højre: først problemerne, derefter farverne. Klik på
   et problem eller en farve for at vælge og zoome til elementerne.
6. Valgfrit: Brug *Document check…* til at skrive resultatet ned. Se
   [Dokumenterede kontroller](Dokumenterede-kontroller).

| Indstilling | Betydning |
|---|---|
| *Name* | Kontrollens navn, som det står i listen og i rapporten |
| *Run with autorun* | Kontrollen køres også med [autorun](Autorun-og-dashboard), og problemerne bliver til fund |
| *Keep the colours on the other tabs* | Ellers vises farverne kun under fanen Visual Check |
| *Show the other elements normally* | Ellers bliver de elementer, kontrollen ikke farver, gennemsigtige, så farverne træder frem |
| *Clear colours* | Fjern farverne |

Skjulte elementer og elementer uden for arbejdsområdet indgår ikke. Et
arbejdsområde afgrænser derfor en kontrol til en del af bygningen. Ændres
indstillingerne efter en analyse, viser panelet det, og kontrollen skal
analyseres igen.

## Alignment of walls and columns (flugt)

Kontrollerer, at bærende vægge og søjler står i flugt fra etage til etage.

| Farve | Betydning |
|---|---|
| Samme farve | Flugter med hinanden inden for tolerancen |
| Rød | Ude af flugt: Der står en væg eller søjle over eller under, men elementet flugter ikke med nogen af dem |
| Grå | Intet over eller under at flugte med |

| Indstilling | Standard | Betydning |
|---|---|---|
| *Models* | Structural | De fag, hvis modeller indgår |
| *Elements* | Walls, Columns | Vægge sammenlignes med vægge, søjler med søjler |
| *Check alignment* | *Centerline alignment* | *Centerline alignment*: vægge efter centerlinje, søjler efter centerpunkt. *Face alignment*: En tyndere væg, der flugter med den ene side af væggen nedenunder, regnes som i flugt |
| *Tolerance* | 0 mm | Største forskydning, der stadig regnes som flugt. Hold den lille (0-3 mm) for at fange små forskydninger |

Buede vægge måles ud fra det omskrevne rektangel. To buede vægge med
forskellig længde på samme kurve kan derfor blive vist som ude af flugt.

## Dimensions in pipe and duct systems (dimensioner)

Et system starter normalt stort ved skakten eller ventilationsaggregatet og
bliver mindre ud mod forbrugerne. Kontrollen farver hver slags system i sin
egen dæmpede farve og markerer med rødt et rør eller en kanal, der er større
end stykket før, set fra systemets start, f.eks. Ø160 efter Ø125.

| Indstilling | Standard | Betydning |
|---|---|---|
| *Models* | Ventilation, Plumbing, Sprinkler | De fag, hvis modeller indgår |
| *Elements* | Pipes, Ducts | Det, der måles |
| *Tolerance* | 5 % | Større end dette regnes som et spring, så afrunding ikke giver falske problemer |
| *Connections* | 10 mm | Løse elementer, der mødes inden for denne afstand, regnes som forbundet |

Sådan virker kontrollen:

- Elementer med forbundne porte (`IfcRelConnectsPorts`) forbindes via
  portene, løse elementer der, hvor deres ender mødes.
- Et system starter ved sit udstyr (aggregat, ventilator, pumpe osv.) eller,
  uden udstyr, ved de største stykker.
- Runde stykker sammenlignes efter diameter, rektangulære kanaler efter
  areal. 400×200 til 300×300 er derfor ikke et spring.
- Hvor retningen ikke er entydig, markeres et stykke, der er mindre end
  stykkerne på begge sider af det.

## Fall of drain pipes (fald på afløb)

Farver afløbsrørene efter deres fald og markerer rør, der ligger vandret
eller falder den forkerte vej. Andre rør, som godt må stige, indgår ikke.

| Farve | Betydning |
|---|---|
| Grøn | Tilstrækkeligt fald i den rigtige retning |
| Gul | Rigtig retning, men mindre fald end krævet |
| Rød | Vandret eller fald den forkerte vej |
| Grå | Faldstammer (stejlere end 45°) og fittings |

| Indstilling | Standard | Betydning |
|---|---|---|
| *Models* | Plumbing, Ventilation | De fag, hvis modeller indgår |
| *Least fall* | 10 ‰ | For alle dimensioner, medmindre en grænse efter rørdimension passer |
| *Limit by pipe size* | ingen | Et andet mindste fald for rør op til en udvendig diameter, f.eks. op til 110 mm mindst 20 ‰ |
| *Tolerance* | 0,5 ‰ | Mindre fald end dette regnes som vandret |
| *Connections* | 10 mm | Løse rør, der mødes inden for denne afstand, regnes som forbundet |
| *Drain systems* | afløb, spildevand, regnvand, kloak, dræn, sanitary, drain, waste, sewage, storm, soil | Systemer, hvis navn eller art indeholder et af ordene, er afløb |

Panelet viser modellernes rørsystemer, som kontrollen ser dem. Sæt eller
fjern flueben ved et system for at angive det manuelt. Sæt mindste fald
efter projektets krav (DS 432 og egen praksis).

Retning: Afløb løber ned mod udløbet, så røret skal falde mod det laveste
punkt i de forbundne afløbsrør. Et rør, der ikke er forbundet med andre
afløbsrør, bedømmes kun efter faldets størrelse.

## Storeys (etager)

Finder elementer, der står på en anden etage end den, de hører til, f.eks.
en væg på 4. sal, der ligger i stueetagen.

| Farve | Betydning |
|---|---|
| En dæmpet farve pr. etage | Står på sin egen etage |
| Rød | Står på en anden etage. Teksten siger hvilken |
| Lilla | Hører ikke til nogen etage |

| Indstilling | Standard | Betydning |
|---|---|---|
| *Models* | Alle fag | De fag, hvis modeller indgår |
| *Tolerance* | 500 mm | Hvor langt et element må række ned under sin etage, så dæk, gulvopbygninger og bjælker under dækket ikke giver falske problemer |
| *May stand anywhere* | | IFC-klasser, der ikke bedømmes, f.eks. `IfcBeam`, når bjælker er modelleret på etagen ovenover |

Et element bedømmes efter sin underside, også når det går gennem flere
etager (søjler, faldstammer, trapper).

## Rooms (rum)

Kontrollerer, at der er et rum (`IfcSpace`) alle steder, hvor vægge omslutter
et areal.

| Farve | Betydning |
|---|---|
| Grøn | Rum |
| Grå | Vægge, døre, vinduer, søjler |
| Rød | Væggene omkring et areal uden rum |

| Indstilling | Standard | Betydning |
|---|---|---|
| *Models with the rooms* | Architectural | Hvor rum og etager kommer fra |
| *Models with the walls* | Architectural, Structural | Hvor vægge, døre, vinduer og søjler kommer fra |
| *Cut* | 1200 mm | Højde over hver etages gulv, hvor væggene snittes |
| *Areas without a room* | 1 m², 1200 mm | Mindste areal, der meldes (mindre arealer er skakte og hulrum), og den bredde, hvorunder åbninger lukker væggene, for døre og vinduer uden geometri |

Resultat: et problem pr. areal uden rum med areal og etage (et klik vælger
væggene omkring det) og en tabel med rum og arealer uden rum pr. etage.

**Plans.** Under *Plans* er der en knap pr. etage. Den viser etagen i plan:
modellen snittet i samme højde over gulvet og set lige oppefra. Rummenes
numre (Name) og navne (LongName) står i rummene, hvor der er plads. *3D* går
tilbage til hele modellen.

## Levels (koter)

Kontrollerer, at modellerne er enige om koterne: ét navn og én højde pr.
kote.

| Indstilling | Standard | Betydning |
|---|---|---|
| *Models* | Alle fag | De modeller, der sammenlignes |
| *Tolerance* | 10 mm | Etager inden for denne afstand regnes som samme kote |
| *Master model* | None | Den model, de andre holdes op mod. *None*: Modellerne sammenlignes med hinanden |

- **Uden mastermodel** er det et problem, når etagerne på samme kote har
  forskellige navne (store og små bogstaver, mellemrum, punktummer og
  bindestreger tæller ikke), og når samme navn bruges i forskellige højder.
- **Med mastermodel** holdes hver etage i de andre modeller op mod
  mastermodellen. Den er forkert, når mastermodellen har navnet i en anden
  højde, en etage i samme højde med et andet navn eller ingen af delene.

Resultat: en tabel med en række pr. kote og en kolonne pr. model og i
3D-visningen hver etage tegnet som et rektangel omkring bygningen i sin
højde, en farve pr. model og rød, hvor noget er forkert. Ingen elementer
bliver farvet.

## Tips

- Brug et arbejdsområde til at kontrollere én del af bygningen ad gangen på
  store modeller.
- Kontrollerne af rør og kanaler kræver, at systemerne hænger sammen: via
  porte eller ved at enderne mødes inden for forbindelsestolerancen.
  Resultatet viser, hvor mange forbindelser der kom fra hver.
- Flere detaljer om, hvordan hver kontrol måler, står i
  [visual-checking.md](https://github.com/sparboom-git/opencheck/blob/main/docs/visual-checking.md)
  (på engelsk).

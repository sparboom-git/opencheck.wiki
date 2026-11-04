# Informationskrav (LOD)

[English](Information-requirements-LOD) · **Dansk**

[Brugervejledning](Brugervejledning) › [Kontrol (regelsæt)](Kontrol) › Informationskrav (LOD)

Regelsættet *Information: LOD DK* kontrollerer, at bygningsdelene i
modellerne har den information, deres informationsniveau kræver:
klassifikationskode, type, dimensioner, etage, materiale osv. efter den
danske bygningsdelsspecifikation på LOD 200, 300 og 325 DK. Modsat
kollisionsreglerne ses der på ét element ad gangen, og resultatet er en
udfyldningsgrad, ikke en liste over kollisioner.

Denne side er den fulde vejledning. Den korte udgave står under
[Kontrol (regelsæt)](Kontrol#informationskrav-lod).

## Hvad der kontrolleres

Den indbyggede standard har en liste over **egenskaber**
(Klassifikationskode, Typenavn, Tykkelse, Højde, Længde, Bredde, Kote,
Placering, Materiale, Etage m.fl.) og en liste over **bygningsdele**
(vægge, dæk, fundamenter, døre, kabelbakker, kanaler, rør m.fl.). For hver
bygningsdel angiver standarden, hvilke egenskaber den skal have på hvert
niveau. En bygningsdel gælder for de elementer, dens udvælgelse rammer
(IFC-klasser, fag, navne, materialer). Et element hører til den første
bygningsdel, der rammer, og dele af samlinger (curtain wall-paneler,
trappeløb i en trappe) følger samlingen.

En egenskab er **udfyldt**, når blot én af dens kilder har en værdi: en
egenskab eller mængde, en IFC-attribut, typenavnet, en klassifikation, et
materiale, et system, etagen eller geometrien. Tomme tekster tæller ikke.

Tre egenskaber aflæses af **geometrien** og ikke af en parameter: *Kote*,
*Centerkote* og *Placering*. Specifikationen kræver elementets kote og
placering, ikke en parameter med det navn, og OpenCheck tager dem fra, hvor
elementet ligger i modellen. Disse egenskaber markeres med en lille trekant
i rapporten.

Mange eksporter udelader dimensionerne. OpenCheck måler derfor hvert
element med geometri, når modellen indlæses, og tilføjer mængdesættet
**Dimensions (measured by OpenCheck)** med `Length`, `Width`, `Height`,
`Thickness` og `LayerThickness` (lagene i en væg, et dæk eller et tag).
Dimensionsegenskaberne finder disse, så en væg uden eksporterede
basismængder stadig har sin tykkelse.

## Kør kontrollen

1. Vælg *Add → Information: LOD DK* under fanen **Check**.
2. Angiv projektets **niveau** på regelsættets kort (*Level*) eller under
   *File → Project information level*: LOD 200 DK, LOD 300 DK eller
   LOD 325 DK. Standard er LOD 300 DK.
3. Har en model et andet niveau: ⋮ på modellens kort under fanen Model →
   *Information level*. Modeller uden eget niveau følger projektet.
4. Klik på *Run check*. Niveauerne gemmes med projektet.

LOD-niveauet gælder ikke IDS-regler; de har deres egne krav.

## Læs resultaterne

Regelsættets resultatpanel har to dele.

**Information: fill rate per building part** er oversigten, delt pr.
IFC-fil:

- En overskrift pr. fil med antal kontrollerede elementer,
  udfyldningsgraden og en bjælke. Klik på overskriften for at folde filen
  sammen.
- Derunder en række pr. bygningsdel med antal elementer, udfyldningsgrad og
  bjælke. Graden er andelen af de krævede værdier, der er udfyldt, over
  alle bygningsdelens egenskaber og elementer: en bygningsdel, hvis
  elementer har fire af fem egenskaber, står til 80 %. Hold musen over
  procenttallet for tallene, bl.a. hvor mange elementer der har det hele.
- Under hver bygningsdel en række pr. egenskab med antal elementer, der har
  den (`udfyldt/krævet`), og en bjælke. Hold musen over egenskaben for at se,
  hvor den blev fundet (*found in Pset_WallCommon.Reference* o.l.) og på
  hvor mange elementer pr. sted, så en forkert parameter springer i
  øjnene.
- Egenskaber, projektet har accepteret som manglende, står som **OK** med
  blåt, og bygningsdelens bjælke bliver blå, hvor den ellers ville være
  for kort. Det blå betyder: ikke udfyldt, men aftalt.
- Et klik på en egenskab åbner *Where to look…* på netop den egenskab og
  bygningsdel.

**Missing information per discipline** viser hvert element, der mangler
noget, pr. fag og bygningsdel, med de manglende egenskaber. Det er fund
som alle andre: Accept eller Reject, vælg dem i 3D, og *Add to issues*
laver et issue, der nævner de manglende egenskaber.

## Tilpas, hvor egenskaberne findes

Projekter lægger den samme information forskellige steder. En
klassifikationskode kan være en `IfcClassificationReference`, en
`CCSClassCode`-egenskab i et firmaspecifikt egenskabssæt eller
`BIM7AATypeCode` i et `BIM7AA`-sæt. Standarden har derfor flere **kilder**
til en egenskab, og projektet kan ændre dem. *Where to look…* på
regelsættets kort åbner redigeringsvinduet:

| Del af vinduet | Funktion |
|---|---|
| **Items** (venstre) | Standardens egenskaber. En blyant markerer egenskaber, projektet har ændret; et flueben markerer egenskaber accepteret som manglende |
| **Required at** | De bygningsdele, der kræver egenskaben, med en kolonne pr. niveau; projektets niveau er fremhævet. Vælg en række for kun at redigere kilderne for den bygningsdel. *All building parts* redigerer egenskabens egne kilder, som alle bygningsdele uden egne bruger |
| **Sources** | Hvor egenskaben aflæses: en egenskab (evt. med egenskabssæt), en IFC-attribut, typenavnet, en klassifikation, et materiale, et system, etagen eller geometrien. Navne sammenlignes præcist uden hensyn til store og små bogstaver, mellemrum og understreger. Sæt flueben ved *Pattern* for at skrive et regulært udtryk i stedet. Flere kilder er alternativer: egenskaben er udfyldt, når én af dem har en værdi |
| **Accept that the models lack the item** | Et flueben over *Last check*, for den valgte bygningsdel eller for alle. Se nedenfor |
| **Last check** | Hvor egenskaben blev fundet på hvor mange elementer i sidste kørsel |
| **Elements** (højre) | *List elements* viser de elementer, egenskaben kontrolleres på, de manglende først, med antal pr. model. Vælg ét, eller det element der er valgt i 3D, for at se dets egenskabssæt og attributter med værdier; det, egenskaben blev fundet i, er markeret. *+* ved en egenskab tilføjer den som kilde. *Show in 3D* vælger og indrammer elementet |
| **All properties** | Alle egenskaber og attributter, bygningsdelens elementer har, med antal; *+* tilføjer en som kilde |
| *Apply* / *Back to standard* | *Apply* bruger kilderne fra næste kontrol. *Not applied yet* markerer ændringer, der endnu ikke er i brug. *Back to standard* fjerner projektets ændring for egenskaben |

En typisk runde: kør kontrollen, åbn egenskaben med den lave grad, se under
*Last check* og *All properties*, hvad rådgiveren faktisk har eksporteret,
tilføj den egenskab med *+*, klik på *Apply*, og kør igen.

Når rådgiverne lægger den samme information forskellige steder, tilføjes
hvert sted som kilde: alle modeller går så igennem, og antallene pr. model
under *Elements* viser, hvornår alle filer er dækket.

Vinduet kan minimeres til en bjælke, mens modellen ses.

### Accepter, at en egenskab ikke er i modellerne

Nogle oplysninger er aftalt ikke at ligge i projektets modeller, f.eks. en
markering af lastbærende, som konstruktionsingeniøren holder andetsteds.
Sæt flueben ved **Accept that the models lack the item** i
redigeringsvinduet, for én bygningsdel eller for alle. Fra næste kontrol:

- rapporteres elementer uden egenskaben ikke længere som fund;
- regner udfyldningsgraderne egenskaben som i orden og viser den som **OK**
  med blåt, så læseren ser, at den er accepteret og ikke udfyldt;
- skriver rapportblokken *Informationsniveau*, at accepterede egenskaber er
  markeret sådan, og viser dem som *OK*.

Fjern fluebenet for at kræve egenskaben igen.

### Hvad der gemmes

Ændringerne gemmes i projektet som `requirements/<standard-id>.toml` med
kun ændringerne, så forbedringer af den indbyggede standard stadig når
projektet. Filen kan kopieres til et andet projekt. Formatet er beskrevet i
[information-requirements.md](https://github.com/sparboom-git/opencheck/blob/main/docs/information-requirements.md)
(på engelsk).

## I rapporten

Blokken **Afsnit: Informationsniveau** sætter oversigten ind i rapporten,
efter *Egenskaber* i nye rapporter (se [Rapporter](Rapporter)). For hver
informationskontrol i sidste kørsel skrives på dansk:

- fakta: standarden, niveauet pr. model og omfanget (elementer, modeller,
  fund);
- en tekst om, hvordan kontrollen er foretaget, skrevet af OpenCheck, med
  en linje om accepterede egenskaber og, når der er nogen, en linje om
  egenskaber aflæst af geometrien (markeret med en trekant);
- udfyldningsgraderne pr. IFC-fil og bygningsdel med alle egenskaber som
  bjælker og procenter, accepterede egenskaber med blåt.

En revision fastfryser kontrollerne, som de var, da den blev oprettet. Hver
kontrol kan fravælges i blokken.

## Kommandolinje

```text
opencheck check ARK.ifc KON.ifc --ruleset information-lod-dk.toml --level 300
```

skriver udfyldningsgraden pr. bygningsdel, egenskaberne med de hyppigste
steder, de blev fundet, og de egenskaber, der er accepteret som manglende.
`export-ids` gemmer standarden som IDS-fil, se [Kontrol (regelsæt)](Kontrol#ids).

## Tips

- Angiv niveauet før første kørsel; graderne ændrer sig med det.
- Se under *Last check*, før der tilføjes kilder: en egenskab fundet på 0 af
  243 elementer betyder som regel en parameter med et andet navn, ikke
  manglende data.
- Acceptér det, projektet har aftalt at udelade, i stedet for at se bort
  fra det, så rapporten viser aftalen.
- Lav kun issues fra *Missing information per discipline*, når nogen skal
  handle på dem; oversigten i rapporten dokumenterer tilstanden i sig selv.

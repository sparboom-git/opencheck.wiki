# Kom i gang

[English](Getting-started) · **Dansk**

Programmets brugerflade er på engelsk. Knapperne er derfor nævnt med deres
engelske navne nedenfor.

## 1. Hent OpenCheck

**I browseren** (hurtigst): Åbn <https://sparboom-git.github.io/opencheck/> i
en nyere Chrome eller Edge. Browseren skal understøtte WebGPU. IFC-filerne
bliver åbnet i browseren og bliver aldrig uploadet. Browserversionen kan lidt
mindre end desktopprogrammet og er langsommere på store modeller.

**På Windows** (anbefales til rigtige projekter):

1. Åbn [Releases-siden](https://github.com/sparboom-git/opencheck/releases),
   og hent `OpenCheck-<version>-windows-x64.zip` under den nyeste udgivelse.
2. Pak filen ud et vilkårligt sted. Der bliver ikke installeret noget.
3. Dobbeltklik på `opencheck-app.exe`.

Programmet er endnu ikke kodesigneret. Windows SmartScreen kan derfor vise
"Windows protected your PC" første gang. Klik på **More info** og derefter
**Run anyway**.

## 2. Indlæs modellerne

Træk IFC-filerne ind i vinduet, eller brug *File → Add IFC models*. Hver fil
bliver sin egen model. Faget (ARC, STR, VEN osv.) bliver gættet ud fra
filnavnet og kan ændres på modellens kort, hvis gættet er forkert.

Har du ikke selv nogen modeller? buildingSMART's eksempelmodeller er et godt
sted at starte. Scriptet `scripts/fetch-testdata.sh` i repoet henter dem.

## 3. Navigér i 3D

| Input | Handling |
|---|---|
| Venstre træk | Drej om punktet under markøren |
| Højre eller midterste træk | Panorér |
| Scroll | Zoom mod markøren |
| Klik / dobbeltklik | Vælg / zoom til element |
| H, Shift+H, I | Skjul, vis alt, isolér |
| C | Snit lige over det valgte |
| M | Lasermåling |

Den fulde liste står i
[README](https://github.com/sparboom-git/opencheck#viewer).

## 4. Afgræns kontrollen til dit område (valgfrit)

Klik på *Edit view* nederst i modellisten, og træk et rektangel i planvisning
omkring det område, du vil kontrollere. Efter *Save* bliver kun de elementer,
der rører området, vist og kontrolleret. *Reset view* viser hele modellen
igen. IFC-filerne bliver ikke ændret.

## 5. Kør en kontrol

1. Åbn fanen **Check**.
2. Klik på **+ Add**, og vælg et regelsæt, f.eks. *Clash: between
   disciplines* eller *Information: LOD DK*.
3. Klik på **Run check**.
4. Klik på et fund i resultaterne. De to elementer bliver vist i deres
   modellers farver, og resten af modellen bliver gennemsigtig.
5. Vælg **Accept** for rigtige problemer og **Reject** for resten.
   Beslutningerne bliver gemt mellem kørslerne.

Et regelsæt tilpasses i **Ruleset Manager**. Skal en sprogmodel skrive et nyt
regelsæt, hentes vejledningen under *+ Add → Download ruleset guide for AI*.

## 6. Lav issues og del dem

Sæt flueben ved fundene, og vælg **Add to issues**. Angiv kritikalitet
(C1-C3), ansvarlige fag og hvem issuet er tildelt. Under fanen Issues (i
panelet til højre under fanen Check) kan *Export* lave en BCF-fil eller en
Excel-projektmappe, og BCF Live sender issues direkte til Dalux. Den
illustrerede rapport laves under fanen Report.

## 7. Gem projektet

*File → Save* gemmer én `.opencheck`-fil med IFC-filerne, regelsættene,
beslutningerne og issues. Send filen til en kollega, så ser vedkommende
præcis det samme som dig.

## Næste skridt

[Brugervejledningen](Brugervejledning) beskriver hver del af programmet, og
hvordan den sættes op.

## Virkede noget ikke?

Det er nyttigt at vide. Se [Meld en fejl](Bidrag#meld-en-fejl).

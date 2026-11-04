# Brugervejledning

[English](User-guide) · **Dansk**

Vejledningen beskriver, hvordan OpenCheck bruges, og hvordan de enkelte dele
af programmet sættes op. Den følger programmet, som det er nu. Programmets
brugerflade er på engelsk, og knapper, menuer og faner er derfor nævnt med
deres engelske navne.

Er du ny i OpenCheck, så start med [Kom i gang](Kom-i-gang). Siden fører dig
fra download til den første kontrol på få minutter.

## Programmets dele

OpenCheck har menuen **File** og fire faner øverst i vinduet:

| Fane / menu | Bruges til | Side |
|---|---|---|
| **Model** | Indlæse IFC-modeller, angive fag, se modeltræ og egenskaber, afgrænse arbejdsområdet | [Modeller og 3D-visning](Modeller-og-3D-visning) |
| **Check** | Regelsæt: kollisioner, dubletter, informationskrav (LOD), IDS. Resultater, forsortering, issues | [Kontrol (regelsæt)](Kontrol) og [Issues og BCF](Issues-og-BCF) |
| **Visual Check** | Kontroller, der farver modellen: flugt, dimensioner, fald, etager, rum, koter | [Visuel kontrol](Visuel-kontrol) og [Dokumenterede kontroller](Dokumenterede-kontroller) |
| **Report** | Den skriftlige rapport med revisioner, eksporteret som PDF eller Word | [Rapporter](Rapporter) |
| **File → Autorun…** | Planlagte kontroller uden at åbne programmet, med dashboard | [Autorun og dashboard](Autorun-og-dashboard) |
| **File → Settings…** og projektfilen | Ens initialer, Excel- og Word-skabeloner, tema, `.opencheck`-filen | [Indstillinger og projektfiler](Indstillinger-og-projektfiler) |
| **File → Claude connection…** | Lad Claude Desktop sortere fund og oprette issues i det åbne projekt | [Claude-forbindelse](Claude-forbindelse) |

3D-visningen er fælles for alle faner undtagen Report. Værktøjslinjen,
navigationen og tastaturgenvejene er beskrevet under
[Modeller og 3D-visning](Modeller-og-3D-visning).

## Fra modeller til rapport

En typisk modelkontrol forløber sådan:

1. **Indlæs modellerne.** Brug *File → Add IFC models…*, knappen **Add
   models**, eller træk IFC-filerne ind i vinduet. Kontrollér, at hver model
   har det rigtige fag på sit kort under fanen Model.
2. **Afgræns området (valgfrit).** Brug *Edit view* nederst i modellisten,
   hvis du kun har ansvaret for en del af bygningen.
3. **Angiv informationsniveauet.** Brug *File → Project information level*,
   hvis informationskravene skal kontrolleres (LOD 200, 300 eller 325 DK),
   se [Informationskrav (LOD)](Informationskrav-LOD).
4. **Tilføj regelsæt, og kør dem.** Under fanen Check: *Add*, vælg
   regelsættene, *Run check*.
5. **Gennemgå resultaterne.** Vælg Accept for rigtige problemer og Reject for
   resten. Brug *Pre-sort* til at markere kendt støj.
6. **Lav issues.** Sæt flueben ved fundene, og vælg *Add to issues*. Angiv
   kritikalitet C1-C3, ansvarlige fag og hvem issuet er tildelt.
7. **Kør de visuelle kontroller.** Under fanen Visual Check: tilføj
   kontrollerne, klik på *Analyse*, se farverne, og brug *Document check…*
   til at skrive resultatet ned med billeder.
8. **Del issues.** Som BCF-fil, som Excel-projektmappe eller direkte til
   Dalux med BCF Live.
9. **Skriv rapporten.** Under fanen Report: *Create report* for fasen,
   udfyld blokkene, *Issue revision…* og *Export PDF…* eller *Export
   Word…*.
10. **Gem projektet.** *File → Save* gemmer én `.opencheck`-fil med det hele.

Når der kommer nye modelversioner, opdateres hver model (*Update model…* på
dens kort), kontrollen køres igen, og i rapporten bruges *Update data → new
version*.

## Desktop og browser

Vejledningen beskriver desktopprogrammet til Windows.
[Browserversionen](https://sparboom-git.github.io/opencheck/) har de samme
faner, men ikke: opdatering af en model, BCF Live, autorun,
Claude-forbindelsen, dialoger i egne vinduer og egne Excel- og
Word-skabeloner (browseren bruger standardskabelonerne).

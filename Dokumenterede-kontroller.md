# Dokumenterede kontroller

[English](Documented-checks) · **Dansk**

[Brugervejledning](Brugervejledning) › Dokumenterede kontroller

En visuel kontrol giver ingen fund, der kan accepteres eller afvises. For at
vise, at modellerne er kontrolleret, og hvordan, kan en visuel kontrol
**dokumenteres**: skrives ned som udført med resultat, beskrivelse og
billeder af visningen. De dokumenterede kontroller kommer med i rapporten.

## Dokumentér en kontrol

1. Kør kontrollen med **Analyse** under fanen Visual Check.
2. Drej og zoom 3D-visningen, så det væsentlige ses.
3. Klik på **Document check…** i resultatpanelet til højre. Dialogen åbnes
   med et første billede af visningen.
4. Udfyld felterne (se tabellen).
5. Tilføj flere billeder: Drej visningen, og klik på *Add picture of the
   view*. På store modeller kan der tages et billede fra hver side eller af
   hver etage.
6. Klik på **Save**.

| Felt | Betydning |
|---|---|
| *Title* | Overskriften i rapporten. Som standard kontrollens navn |
| *Result* | Et trafiklys: **Approved** (grøn), **Approved with remarks** (orange) eller **Not approved** (rød). Som standard Approved, når kontrollen ikke fandt problemer, og ellers Approved with remarks |
| *Checked by* | Hvem der har udført kontrollen. Som standard rapportens forfatter |
| *What the check does* | Skrives af OpenCheck på dansk ud fra kontrollens indstillinger, da teksten kommer med i rapporten. Kan rettes |
| *What was checked, and how* | Egen tekst, f.eks. "set fra alle fire sider; de røde vægge på 3. sal ligger i issue #12". En tom linje starter et nyt afsnit |
| *Show the colours in the report* | Vis farveforklaringen i rapporten. Udelad den, når billederne siger nok. Som standard fra for kontroller med en tabel (rum, koter) |
| *Colours* | Analysens farver og antallet af elementer med hver farve |
| *Pictures* | Billederne af visningen. *Remove* fjerner et billede |

Registreringen gemmer også modellerne med deres versioner. Der gemmes ingen
elementer: En kontrol af alle søjler handler om søjlerne og ikke om hver
enkelt. Fundne problemer gøres til issues som sædvanligt, under fanen Check
eller som en henvisning i teksten.

## Listen over dokumenterede kontroller

De dokumenterede kontroller står under **Documented checks** under fanen
Visual Check med resultatfarve og antal billeder. Klik på en kontrol for at
åbne og rette den. *Delete…* og derefter *Delete for good* sletter den, og
*Keep it* fortryder.

De dokumenterede kontroller gemmes i projektfilen.

## I rapporten

Rapportens afsnit *Afsnit: Visuelle kontroller* viser revisionens
dokumenterede kontroller: titel, resultat, hvad kontrollen gør, hvordan den
er udført, farverne (én kort linje med højst 16 farver) og billederne.

1. Dokumentér kontrollerne under fanen Visual Check.
2. Brug *Update data → new revision* under fanen Report (eller forny data i
   kladderevisionen). En revision fastfryser de dokumenterede kontroller,
   som de er på det tidspunkt.
3. Fjern fluebenet ved en kontrol i blokken *Visuelle kontroller* for at
   udelade den af rapporten.

Se [Rapporter](Rapporter).

## Tips

- Tag billederne med farverne slået til og resten af modellen gennemsigtig.
  Det er det, læseren skal se.
- Brug resultatfarven ærligt: *Approved with remarks* med en kort tekst er
  ofte mere brugbart end et rødt lys uden forklaring.

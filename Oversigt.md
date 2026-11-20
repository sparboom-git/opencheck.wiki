# OpenCheck

[English](Overview) · **Dansk**

OpenCheck er et open source-program til modelkontrol af IFC-filer. Det samler
projektets fagmodeller i én fællesmodel, viser dem i en 3D-viewer, der ikke
kræver oplæring, kontrollerer dem for kollisioner og manglende information og
gør fundene til issues, rapporter og BCF.

IFC er det mest åbne format i byggebranchen, men kontrol af IFC-modeller
foregår for det meste i lukket software. OpenCheck er et forsøg på at ændre
det, bygget af folk, der selv laver modelkontrol.

## Start her

| Jeg vil… | Gå til |
|---|---|
| Prøve OpenCheck med det samme, uden at installere noget | [Browserversionen](https://sparboom-git.github.io/opencheck/) |
| Installere det og køre min første kontrol | [Kom i gang](Kom-i-gang) |
| Lære, hvordan de enkelte dele virker og sættes op | [Brugervejledning](Brugervejledning) |
| Hjælpe med at bygge det, med eller uden kode | [Sådan hjælper du](Bidrag) |
| Finde svar på de typiske spørgsmål | [Ofte stillede spørgsmål](OSS) |
| Se hvad der er planlagt | [Roadmap](https://github.com/sparboom-git/opencheck/blob/main/docs/ROADMAP.md) (på engelsk) |

## Det kan OpenCheck i dag

- Flere IFC-filer (IFC2x3, IFC4 og IFC4x3) i én fællesmodel, én fil pr. fag.
- 3D-viewer med snitplan, lasermåling, gåtur, X-ray og modeltræ.
- **Edit view**: Afgræns det område af modellen, du har ansvaret for. Kun det
  område bliver vist og kontrolleret.
- Regelsæt for kollisioner, frirum og dubletter, egne regelsæt og
  scriptregler, som en sprogmodel kan skrive.
- Informationskrav efter den danske bygningsdelsspecifikation (LOD 200, 300
  og 325 DK) og IDS 1.0. En kontrol af klassifikationskoderne mod
  BIMTypeCode 2022 DK er under udvikling (WIP).
- Issues med kritikalitet C1-C3, eksport til BCF 2.1, en illustreret rapport
  på dansk og BCF Live til Dalux.
- **Autorun**: Planlagte kontroller uden at åbne programmet, med historik og
  et dashboard over nye og løste fund.

[Brugervejledningen](Brugervejledning) beskriver, hvordan de enkelte dele
bruges og sættes op. Alle funktioner er beskrevet i
[README](https://github.com/sparboom-git/opencheck#readme) (på engelsk).

## Status

OpenCheck er tidligt i udviklingen, men kan bruges. Der vil være fejl og
ting, der ikke er færdige. Meld dem gerne, for hver fejlmelding gør
programmet bedre. Se [Sådan hjælper du](Bidrag).

## Licens

MIT eller Apache-2.0 efter eget valg. Programmet er gratis, også til
kommerciel brug.

Listen over koder i BIMTypeCode 2022 DK, udgivet af BIM7AA, indgår uændret
under [CC BY-ND 4.0](https://creativecommons.org/licenses/by-nd/4.0/).

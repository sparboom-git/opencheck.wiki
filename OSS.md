# Ofte stillede spørgsmål

[English](FAQ) · **Dansk**

### Er OpenCheck gratis?

Ja. Programmet er open source under MIT eller Apache-2.0, også til
kommerciel brug.

### Kan det erstatte de kommercielle programmer til modelkontrol?

Ikke endnu, og måske kommer det aldrig til at dække alt. Målet er et
program til modelkontrol, der klarer de daglige kontroller godt, som kan
tilpasses ens egen måde at arbejde på, og hvor man kan se og ændre, hvordan
hver regel virker.

### Kan jeg stole på resultaterne?

Ikke uden selv at efterprøve dem. OpenCheck er under udvikling og er endnu
ikke klar til produktion, og ingen kontrol er fuldstændig: Programmet kan
overse kollisioner og andre fejl, og en kontrol uden fund viser ikke, at
modellerne er fejlfri. Den, der bruger OpenCheck, har ansvaret for at
efterprøve resultaterne og for de beslutninger, der træffes på grundlag af
dem. Programmet leveres uden garanti, og forfattere og bidragydere hæfter
ikke for tab eller skade som følge af brugen. Se [Ansvar](Oversigt#ansvar).

### Bliver mine modeller uploadet nogen steder?

Nej. Desktopprogrammet læser filerne på din computer. Browserversionen åbner
dem i browseren, og de forlader aldrig din maskine. Kun to funktioner, man
selv slår til, sender noget: BCF Live sender issues (med billede og
viewpoint, ikke modellen) til den server, du logger ind på, f.eks. Dalux,
og [Claude-forbindelsen](Claude-forbindelse) lader Claude Desktop læse
elementnavne, typer, systemer, størrelser og koordinater for fundene og
billeder af dem. Se
[Sikkerhed og fortrolighed](Arkitektur#sikkerhed-og-fortrolighed) for præcis,
hvad der sendes.

### Hvilke IFC-versioner virker?

IFC2x3, IFC4 og IFC4x3.

### Hvor store modeller kan det klare?

Desktopprogrammet er testet med de største IFC-filer, vi har kunnet finde.
Browserversionen er langsommere og har mindre hukommelse, så forvent ikke,
at den kan åbne IFC-filer på flere hundrede MB.

### Hvad bygger det på?

Rust. Indlæsning og geometri af IFC kommer fra
[ifc-lite](https://github.com/LTplus-AG/ifc-lite). 3D-vieweren er OpenCheck's
egen renderer i wgpu (DirectX 12 eller Vulkan på desktop, WebGPU i
browseren), og brugerfladen er lavet i egui.

### Kører det på Mac eller Linux?

Browserversionen kører overalt, hvor WebGPU er understøttet. De færdige
downloads er til Windows. På Linux kan programmet bygges med `cargo build
--release` (CI bygger og tester det der). Mac er ikke afprøvet endnu, så
meld gerne tilbage, hvis du prøver.

### Windows siger "Windows protected your PC". Er det sikkert?

Programmet er endnu ikke kodesigneret, så Windows kender det ikke. Klik på
**More info** og **Run anyway**. Kildekoden og build-workflowet er offentlige
på GitHub.

### Kan jeg skrive mine egne regler?

Ja. I Ruleset Manager med formularer, som TOML-filer eller som scriptregler
skrevet af en sprogmodel. Se
[ruleset-authoring.md](https://github.com/sparboom-git/opencheck/blob/main/docs/ruleset-authoring.md)
og [rule-scripts.md](https://github.com/sparboom-git/opencheck/blob/main/docs/rule-scripts.md)
(på engelsk).

### Hvilke issue-servere understøttes?

BCF-filer virker med alle programmer, der kan læse BCF 2.1. BCF Live virker
med Dalux i dag, og flere servere står i roadmappen.

### Jeg vil gerne hjælpe, men jeg kan ikke programmere.

Perfekt. Se [Sådan hjælper du](Bidrag). Test på rigtige projekter,
fejlmeldinger og regelsæt er det, projektet har mest brug for.

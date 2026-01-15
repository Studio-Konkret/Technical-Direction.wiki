## Vad är en solver?

Hjärnan i ett simuleringssystem kallas för en solver. Det som kännetecknar en solver är att den kan ta data från den tidigare framen för att påverka beteendet över tid. Man kan jämföra en solver med en ForLoop with Feedback, där iterationen är framenumret. I ett partikelsystem tar solvern partikelns position från förra framen och adderar med velociteten för att förflytta partikeln över tid. 

Majoriteten av simuleringar som sker i Houdini, sker inom DOP-kontexten.

I DOP kontexten behöver solvern ha i huvudsak tre saker:
* Object - Innehållande all fysisk data som ska appliceras på det som simuleras.
* Source - Hämtar in/Skapar geometrin som ska simuleras
* Microsolvers - Extra effekter som påverkar simuleringsobjektets betéende.


## Substeps

Varje solver ger en möjlighet att bestämma antalet substeps. En substep betyder hur många uträkningar som sker per frame. Man kan öka antalet substeps för att öka precitionen för solvern. Om man exempelvis har en väldigt snabb partikel som ska kollidera med ett objekt kan det finnas risk för att solvern inte hinner märka att partikeln har passerat igenom objektet, och med fler substeps ger man solvern fler kollision-detection-möjligheter.

## SOP Solvern

<img src="https://github.com/user-attachments/assets/0490bfef-19c3-4953-b1b6-a7942dd06dd2" align="right" width="400">
På SOP-nivå har du möjlighet att bygga ditt egna simuleringssystem med noden [Solver](https://www.sidefx.com/docs/houdini/nodes/sop/solver.html). Du dubbelklickar för att hoppa in i noden. Noden “Prev_Frame” innehåller all data från framen innan och Input_x hämtar in det vi stoppar in i Solverns inputs. Tänk på att om du enbart använder dig av Prev_Frame kommer solvern inte ta hänsyn till första inputens ändringar över tid, utan kommer bara använda sig av första framen. Och vice versa kommer solvern inte ta hänsyn till den tidigare framen och kommer bara ge exakt samma resultat varje frame. Detta innebär att du måste injicera data från inputen för att påverka flödet. SOP Solvern är annorlunda layoutad jämfört med DOP, eftersom den måste följa SOP-kontextens linjära flöde. 

## DOP Collision

Houdini:s DOP har två typer av kollisions-objekt: Surface och Volume.

**Surface** använder sig av polygonal geometri och används inom POP, Vellum och RBD. By default representeras geometrin som “Convex Hull”, vilket innebär att geometrin får en slags shrinkwrap för att enbart bestå av konvexa ytor. Att representera geometrin på det sättet är mycket lättare att simulera, men har risk att kollisionen ser inkorrekt ut. Om du t.ex. skulle ta in torus som ett kollisionsobjekt till RBD skulle hålet fyllas som på bilden nedan. För att göra det möjligt för andra objet att kunna passera igenom hålet kan du ändra representationen till “Concave”, vilket kan tynga ner simuleringen en hel del. Ett mer optimerat sätt är att göra en voronoi fracture och i kollisionsobjektet klicka i “Create Convex Hull per Set of Connected Primitives”. På så sätt shrinkwrappas varje frakturbit separat. 

##### Untampered surface collision geo

Input Geo:
<img src="https://github.com/user-attachments/assets/3ad20fda-7cf4-4c01-bda8-02384fd6aa22" align="center" width="200">

Collision Geo:
<img src="https://github.com/user-attachments/assets/89e3a41a-9697-4846-8724-bc11b7145f94" align="center" width="200">

##### Fractured surface collision geo

Input Geo:
<img src="https://github.com/user-attachments/assets/edda03de-df5b-493a-8a1e-c477c6ae0cdc" align="center" width="200">

Collision Geo:
<img src="https://github.com/user-attachments/assets/923ab136-c938-49d8-b43d-0503ffd61e1a" align="center" width="400">

&nbsp;

**Volume** tar in en surface-volym (SDF) och är generellt mest relevant för volymbaserade simuleringssystem som t.ex pyro och flip, men den fungerar även för de andra systemen. Här spelar convexitet ingen roll. 

## Resources
- [**SideFX - Solver SOP**](https://www.sidefx.com/docs/houdini/nodes/sop/solver.html)
- [**SideFX - Dynamics**](https://www.sidefx.com/docs/houdini/dyno/index.html)
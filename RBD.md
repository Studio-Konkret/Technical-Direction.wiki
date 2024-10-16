
<img src="https://github.com/user-attachments/assets/c5a87104-44ec-4244-9628-8ae5200a6691" align="right" width="300">

* **R**igid **B**ody **D**ynamics  
* Har möjlighet att ta in packade objekt för ökad optimering  
  * Unika namn-attribut på punkter per connected piece rekommenderas, men är obligatoriskt om du ska använda constraints.  
  * När du använder “Pack” måste du specificera ett namnattribut för att den ska packa var fragment för sig, annars packar den hela till ett objekt. Om du använder “Assemble” för att packa så tar den automatiskt hänsyn till connected pieces.

&nbsp;

&nbsp;

&nbsp;

## Constraints

RBD har möjlighet att använda sig av constraints för att bestämma relationen mellan geometrierna. Det finns tre typer av constaints: Glue, Soft och Hard.

**Glue** gör att bitarna hålls samman och kan inte stretcha. Ger dig även möjlighet att sätta Strength för att bestämma hur mycket constraintsen kan ansträngas innan de breakar.

**Hard** fungerar likt Glue med skillnaden att den inte kan breaka av ansträngning.

**Soft** försöker hålla sin originala längd men har möjlighet att stretchas.

Constraints representeras av polylines kopplade mellan bitarna och har namnattribut på punkterna som matchar med geometrin som constrainten ska påverka. 

Voronoi Fracture har en rosa output för constraints som den skapar. För att använda dessa behöver du föra in den i en “RBD Constraint Properties” för att konfigurera vilken constraint typ den skall vara samt övriga constraint parametrar som strength och stiffness.

Du kan bygga egna constraints genom att extrahera centroid-punkten för varje fraktur och se till att behålla namnet på punkten, och sedan använda en “Connect Adjacent Pieces” för att bygga upp polylines mellan de närliggande punkterna. 
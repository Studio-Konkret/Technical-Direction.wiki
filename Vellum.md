
## Constraints

<img src="https://github.com/user-attachments/assets/c3020914-35ac-4f1c-a95b-c3f109994dbf" align="right" width="300">

* **Cloth**
  * Gör att geometrin beter sig som tyg och inkluderar styvhet i både streching och bending.  
* **Pin**
  * Pinnade punkter behåller sin ursprungliga position  
  * Det finns tre typer av pins:  
    * Permanent: Hard Constraints och de pinnade punkterna är aldrig dynamiska.
    * Stopped: Också hard constraints men de pinnade punkterna har möjlighet att bli frisläppta och dynamiska under simuleringen.  
    * Soft: Bildar stretchbara constraints  
  * Om du har animerad geometri kan du klicka i “Match Animation” för att de pinnade punkterna animeras under simuleringen  
* **Glue**
  * Constraints som gör att närliggande punkter hålls ihop  
  * Likt flera andra constraints kan man ge dem en breaking condition som gör att constrainten försvinner när den stretchas för mycket.  
    * Obs. mycket beroende av substeps  
* **Pressure (Balloon)**
  * Skapar stretch-constraints som ständigt försöker behålla volymen. Om en del trycks ihop kommer en annan del att expandera.  
  * Används i samband med Cloth Constraint  

<img src="https://github.com/user-attachments/assets/b2c373e4-25cc-45c9-b628-729b7aee9678" align="right" width="250">

* **Struts (Softbody)**
  * Skapar stretch-constraints från varje punkt till en punkt på motsatt sida av geometrin för att ständigt försöka behålla formen.  
  * Används i samband med Cloth Constraint  
* **Tetrahedral (Softbody)**
  * Mer korrekt form av softbody. I det här fallet är det obligatoriskt att konvertera geometrin till tetrahedrons, vilket är att den genererar polygoner inuti geometrin.  
    * Du kan konvertera geometrin till tetrahedrons med en “Tet Conform”  
* **Hair**
  * För att simulera hår.  
  * Förväntar sig polylines  
  * Pinnade punkter behåller sin orientation  
* **String**
  * Fungerar på samma sätt som Hair, men har lite annorlunda preset-värden och de pinnade punkterna behåller inte sin orientation, utan kan roteras fritt.  

<img src="https://github.com/user-attachments/assets/4ab0f9b3-16ab-45f6-8aa8-7795de1c1655" align="right" width="400">

* **Grains**
  * För att simulera bl.a. sand
  * Ingen constraint utan mer en configurering av hur Vellum hanterar punkterna.  
  * Punkterna kan kollidera med varandra och storleken är baserad på f@pscale  
* **Fluid**
  * Ingen constraint på samma sätt som grains  
  * Punkter kan intersecta varandra och beter sig som vätska  
* **Attach to Geometry**
  * Skapar constraints mellan vellum geometrin och valfri geometri.  
  * Du kan välja vilket geometri den ska fästas till genom att antingen koppla in i Collision geo inputen eller specificera en SOP-path  
  * Constrainten kommer att behålla avståndet till geometrin, så om du vill ändra det kan du ta ner “Rest Scale” under Stretching  
* **Shapematch (ARAP)**
  * **A**s **R**igid **A**s **P**ossible och försöker se till att ingen bending eller stretching sker. Om geometrin innehåller många polygoner eller om det är för få Substeps finns det stor risk att den misslyckas att behålla formen. Därför är det rekommenderat att fylla geometrin med grain-partiklar, ta in dem i Shapematch, simulera och sedan använda “Vellum Transform Pieces” för att föra över transformationerna till original geometrin. Då krävs färre punkter och simuleringen blir snabbare och mer stabil. (Se: https://www.sidefx.com/docs/houdini/vellum/shapematching.html#sphere-packing)  
* **Weld**
  * Inte riktigt en constraint utan mer ett sätt för vellum att räkna två punkter som en punkt.  
  * Bra om du har använt en edge fracture och vill att geometrin ska sitta ihop tills de breakar.  
  * Vellum post-process kan ta hänsyn till weldade punkter och se till att de fusas ihop, och koppla ifrån om weld-attributet har breakat.  
* **Stitch**
  * Skapar stretch-constraints som håller ihop punkter i samma geometri.  
  * Behöver inte vara polygonalt kopplade.

## Bra att känna till

* Resultatet av en vellum simulering är mycket beroende av geometrins upplösning samt antalet substeps och beteendet på constraints kan ändras drastiskt. T.ex. en tygbit med stretchstiffness på max och hög polycount kan stretchas om du har för få substeps.  
* Vellum kan ibland ha lite svårt med kollision och om en punkt hamnar inuti ett kollisionsobjekt kan den fastna där.  
* Eftersom vellum simulerar över punkter har du möjlighet att använda dig av POP microsolvers, t.ex. POP Wind.
* Beroende på mängd styvhet (stiffness) vill vellum-objekt alltid återgå till sin rest-state. Dvs. Den form geometrin hade innan constraintsen konfigurerats.

### Resources:

https://www.sidefx.com/docs/houdini/vellum/index.html

https://tokeru.com/cgwiki/HoudiniVellum.html
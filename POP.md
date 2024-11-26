# POP (Partikelsimulering)

<img src="https://i.giphy.com/media/v1.Y2lkPTc5MGI3NjExN3dpN3B0Z2xzeXZuNTNoNXZqdWg2MmF4MWViYTAzNHpud2U5ZjA2NCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/vKowvNkkITZk3PymMJ/giphy.gif">

POP är Houdini:s inbyggda partikelsimuleringssystem och kör inom DOP-kontexten. Varje simuleringssystem består i sin grund av en solver som fungerar som hjärnan för simuleringen. Solvern behöver i huvudsak ha tre saker:
* Object - Innehållande all fysisk data som ska appliceras på det som simuleras.
* Source - Hämtar in/Skapar geometrin som ska simuleras
* Microsolvers - Extra effekter som påverkar simuleringsobjektets betéende.

I SOPs kan du lägga ner ett POP Network, som ger dig ett DOP-nätverk med POP-systemet färdigt uppbyggt åt dig.

## Microsolvers:

Dessa är de mer vanligt använda microsolvers

* **POP Force**  
  * Applicerar en accelrerande kraft i en bestämd riktning och/eller baserat på ett noise  
* **POP Wind**  
  * Byggd lik POP Force men skiljer sig i hur velociteten påverkas. SideFX beskriver “Unlike POP Force, which continuously accelerates particles, POP Wind instead acts as a drag pulling particles to the ambient wind speed.” Man  
* **POP Drag**  
  * Ger effekten av luftmotstånd. Varje sekund multipliceras velociteten med 1-airresist. Så med en airresist på 0.1 kommer velociteten multipliceras med 0.9, alltså hastigheten minskas med 10% varje sekund.  
* **POP Curve Force**  
  * Ger partiklarna force eller wind utifrån en given kurva som du har ritat ut.   
* **POP Axis Force**  
  * Ger partiklarna force eller wind utifrån en axel du väljer.   
* **POP Attract**  
  * Applicerar en kraft som letar sig till en given position eller partiklar med matchande ID  
* **POP Fluid**  
  * Gör att partiklarna efterliknar hur vätskor formar sig.   
* **POP Wind Shadow**  
  * Samma som POP Wind men ger dig möjlighet att bestämma ett objekt som ser till att vind inte appliceras på partiklar bakom objektet.  
* **POP Torque**  
  * Applicerar en accelererande spin-kraft på partiklarna.  
  * Obs. Microsolvers som påverkar “spin” genererar ett orient attribut på partiklarna som kan användas för att bestämma rotationen vid copy to points.  
* **POP Drag Spin**  
  * Samma som en vanlig drag men appliceras enbart på partikelns spin.  
* **POP Speed Limit**  
  * Är som en clamp på velociteten och/eller spin. Velociteten kan alltså varken gå över eller under de givna värdena.  
* **POP Kill**  
  * Dödar partiklar baserat på givna regler. Kan antingen vara en expression som if(@P.y\<0) för att döda partiklar som befinner sig under 0 i y-axeln. Det kan också vara om en partikel passerar in eller ut från en bounding box, efter att ha uppnått en viss ålder etc.  
* **POP Flock**  
  * Gör att partiklarna flockas likt hur fåglar beter sig. Du kan bestämma antalet kluster osv.  
* **POP Wrangle**  
  * Manipulerar partiklarna med VEX-kod.   
  * Tänk på att om du använder dig av funktioner som kräver att du specificerar geo-input, ex. point(**0**,”name”,@ptnum), måste du ställa in vad varje input är i tabben “inputs”.   
    * **SOP** hämtar från en given SOP-nod utanför.  
    * **Myself** tar simuleringspartiklarna  
    * **_N_ Context Geometry** tar geometrin som är inkopplad i DOP-nodens inputs  
* **POP VOP**  
  * Manipulerar partiklarna genom VOP  
  * Samma input specificeringar behöver du göra som i POP Wrangle  
* **POP Advect by Volume**  
  * Applicerar kraft/förflyttar partiklarna baserat på en velocitesvolym. Det skulle kunna vara ett vector-fält du själv skapat, eller velociteten från en pyro-simulering.  
* **POP Replicate**  
  * Genererar nya partiklar från redan existerande partiklar.  
  * Var försiktig med denna eftersom den har risk att exponentiellt öka antalet partiklar och krasha programmet om du inte ställer in särsklida omständigheter för replikeringen samt antalet

### Hur du pluggar in
Microsolvers pluggar du in på två sätt, antingen mergar du ihop dem, då utvärderas de från vänster till höger av inkopplingsordningen i en merge, eller så kopplar du dem efter varandra, och då utvärderas dem från upp till ner. Det är bara en smaksak hur du vill lägga upp det.

![order_01](https://github.com/user-attachments/assets/2055b77c-dc0f-4a4d-95f9-0c7469d1edbd)

&nbsp;

![pop_order_02](https://github.com/user-attachments/assets/7dc93991-645d-44bd-96b6-615141cc8e48)



## POP Attributes

POP-systemet har ett antal redan deklarerade attribut du kan läsa eller skriva till. Beroende på attributet kan det användas innan, under eller efter simuleringen. Om det är innan ställer du in initiala värden (t.ex initial velocitet) eller för att skriva över ett attribut som annars automatiskt sätts av solvern (t.ex livslängd). 

* f@life  
  * partikelns livslängd i sekund  
* f@age  
  * partikelns ålder i sekund  
* f@nage  
  * normalized age. Är alltså partikelns ålder remappat mellan 0.0 till 1.0. Attributet går inte att skriva till, utan är bara en representation av om du tar agelife  
* v@v  
  * velocity  
  * den initiala velociteten om attributet existerar på source-partiklarna  
* v@w  
  * angular velocity / spin  
  * den initiala spinnen om attributet existerar på source-partiklarna  
* p@orient  
  * orientationen  
  * den initiala orientationen om attributet existerar på source\_partiklarna  
* i@id  
  * partikelns index.   
  * ersätter i@ptnum och är användbart om du vill randomisera per partikel. I ett partikelsystem där punkter föds och dör hela tiden, dvs inte är constant pointcount, kan du inte använda dig av i@ptnum då partikelns punktnummer ändras konstant och ger därför ett inkonsekvent resultat. i@id är däremot konsekvent genom partikelns livslängd och är därför ett bättre alternativ för seed.

### Resources:

https://wiki.johnkunz.com/index.php?title=VEX_Attribute_Glossary#DOP_Particle_Attributes

https://tokeru.com/cgwiki/HoudiniDops.html#pops 

https://www.sidefx.com/docs/houdini/dopparticles/index.html
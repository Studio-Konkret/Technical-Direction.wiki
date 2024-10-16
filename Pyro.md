Pyro är ett system för att simulera fluid-beteende volymer så som rök, eld, explosioner osv. Du kommer se begreppet “Fields” användas flitigt inom volume dynamics. Ett field är en volym, det är bara ett annat namn som används i det här sammanhanget, likt hur man kallar punkter för “partiklar” inom simulering.

## Sourcing

<img src="https://github.com/user-attachments/assets/45a8c9f9-05e0-4a26-97f3-56f3d67174ac" align="right" width="170">


Pyro solvern importerar volymer från SOP för att överföra till solverns fields. Det finns ett flertal fields Pyro Solver SOP kan läsa in:

* density (float)  
  * Rök/Sot  
* temperature (float)  
  * Styr bl.a mängd buoyancy och turbulence  
* burn (float)  
  * Eldflamma  
* divergence (float)  
  * Expansion  
* v (vector)  
  * Velocitet

Det vanligaste sättet att skapa dessa volymfält är genom att generera punkter (t.ex scatter eller points from volume), ge punkterna attribut (t.ex attribute noise) med samma namn som fälten och sist lägga ner “Volume Rasterize Attributes”. Den skapar volymer baserat på punkterna och dess attribut du väljer att rasterisera. 

## Shape

Dessa är microsolvers som är inbyggda i SOP Pyro Solvern och styr formen på pyron

* Buoyancy  
  * Röken stiger baserat på temperaturen   
* Wind  
  * Vindriktning  
* Disturbance  
  * Bryter upp röken och ger mer detailjer  
  * “Base Block Size” styr stoleken på uppbrytningarna  
* Turbulence  
  * Ger pyron curly rörelse baserat på temperaturen.  
  * Generellt vill du ha hög swirl size och förlita dig på disturbance och shredding för de småskaliga detaljerna.  
* Shredding  
  * Som disturbance för flame  
* Flame Expansion  
  * Gör att röken får extra divergence från flame och expanderar.  
* Viscosity  
  * Blurrar velociteten så att pyron hålls ihop mer.  
  * Bra att höja om du ska göra cigarettrök

## Fields

Under tabben “Fields” i SOP Pyro Solvern kan vi ställa in beteended på fieldsen.

* Dissipation  
  * Hur mycket density som försvinner varje sekund  
* Cooling Rate  
  * Hur mycket temperaturen minskas  varje sekund  
* Flame Lifespan  
  * Hur lång tid det tar för elden att minska med 1 per sekund  
* Speed  
  * Lägger till ett “speed” field som är en scalar field och innehåller length(vel).  
  * Kan användas i control fields för att t.ex bestämma att röken får högre disturbance ju snabbare den är  
* Emit From Flame  
  * Gör så att ny density/temperature emittas från flame-fieldet

## Control Fields

Innebär att man kan använda fieldsen för att bestämma amplituden av olika microsolvers, som en mask. När du expandar microsolvers kan du välja att aktivera control-fields och skriva in vilket fält som ska påverka microsolvens amplitud. 

## Microsolvers

Likt alla andra simuleringssystem kan du lägga till extra microsolvers för att customiza pyrons beteende. Eftersom vi använder oss av SOP Pyro Solver behöver man dubbelklicka på solvern för att hoppa in till DOP-nivå där du kan koppla in valfria microsolvers. Eftersom Pyro jobbar med volymer kan vi inte använda oss av POP microsolvers, utan måste istället använda så kallade “GAS microsolvers”. Av dessa har vi några som redan är inbyggda i SOP Pyron, ex. GAS Disturbance, GAS Turbulence, GAS Dissipation etc. De flesta andra är något advancerade att jobba med så de enda vi rekommenderar att testa är följande:

* GAS Vortex Confinement  
  * Boostar vortices, aka curly rörelser  
* GAS Blur  
  * Blurrar valfritt field  
* GAS Axis Force  
  * Fungerar som POP Axis Force  
* Gas Curve Force  
  * Fungerar som POP Curve Force

## Resources:

https://www.sidefx.com/docs/houdini/pyro/intro.html

https://www.sidefx.com/docs/houdini/nodes/sop/pyrosource.html

https://www.sidefx.com/docs/houdini/pyro/index.html 

https://www.youtube.com/watch?v=iD9e5V3dIIg (Pyro Comparison)
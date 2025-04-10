## Vad är attribut

Attribut är värden som sparas över punkter, primitiver, vertecies eller hela objektet (se [[elementtyper\klasser]]). Attributet P, till exempel, beskriver positionen för varje punkt i 3D-space. 

## Datatyper
* **Float** - Decimalvärde t.ex. 1.456
   * f@attrib
* **Integer** - Heltal t.ex 3,1,4 eller 124412
   * i@attrib
* **Vector** - Tre floats t.ex {0,3,1.2}
   * v@attrib
* **String** - Text t.ex. "Hej" 
   * s@attrib

De flesta attribut ni kommer använda är floats som endast består av ett värde, men vissa attribut som position och normal som beskriver en koordinat eller riktning behöver beskrivas med 3-värden, dvs. en vektor.

Se mer om [[Datatyper]]

## Kända attribut

Vissa attribut har Houdini redan kännedom om hur de ska användas. Till exempel värden som skrivs till `v@P` kommer påverka punkternas position, värden till @Cd kommer ändra geometrins färg. Kända attribut är följande:

### Geometri
* `v@P` - Position i world-space
* `v@N` - Normaler
* `v@v` - Velocitet
   * Renderingsmotorn använder detta attribut för att räkna ut motionblur. Om attributet inte redan existerar kan du räkna ut det med hjälp av Trail SOP
* `i@ptnum` - punktens unika nummer
   * Ej skrivbart utan räknas ut av houdini automatiskt och används i VEX/VOPS för att identifiera vilken punkt som koden körs över.
   * Varje punkts i@ptnum värde kan ändras om antalet punkter ändras. 
* `i@numpt` - antalet punkter
   * Ej skrivbart utan räknas ut av houdini automatiskt
* `i@id` - punktens identifierings-siffra
   * Skrivbar, påverkas inte av förändring i antalet punkter och används bland annat i partikelsimulering för att hålla reda på varje punkt även om punktnummret ändras.
* `s@name` - används ofta för att identifiera primitiver. 
   * När du ska packa geometri så kan s@name användas för att identifiera vilka primitiver som hör till samma objekt, annars packas alla till samma objekt även om de är topologiskt separata
* `v@uv` - UV

### Instansiering
* `f@pscale` - Uniform skala
   * Används för att etablera skalningsfaktorn vid Copy To Points SOP, men även radien vid Sweep SOP, och dessutom radien för en partikel i Grain Simulation
* `v@scale` - Skala per axis
* `v@up` - Används tillsammans med `v@N` för att etablera orentationen för varje instans och sätts oftast med värdet {0,1,0}

### Övriga
* `f@Frame` - det nuvarande frame-nummret
* `f@Time` - den nuvarande tiden

## SOP-noder som jobbar med attribut
* Attribute Create - Skapar attribut
* Color - Genererar färg-attributet (`v@Cd`)
* Attribute Adjust Float - Versitil nod för att skapa eller justera float-attribut.
   * Om du vill skapa ett linjärt ramp-attribut kan du ändra "Pattern Type" till "Bounding Box" och klicka i X, Y eller Z för riktningen.
* Attribute Adjust Vector - Samma men för vektor-attribut
* Attribute Noise - Genererar eller justerar ett attribut baserat på ett noise.
* Attribute Remap - Justerar ett float attributs värde med en ramp och in och out range.
* Attribute Paint - Ger dig möjlighet att måla ett attribut på geometrin
* Attribute Randomize - Ger ett slumpmässigt värde över varje element.
* Distance from Target - Kan ge dig en radial ramp där värdet står för varje punkts avstånd från den position du väljer i noden.
* Attribute Transfer - Överför attribut från input 2 till input 1 baserat på avstånd mellan punkterna/primitiverna.
* Attribute Combine - Kombinerar två eller fler attribut genom addition, subtraktion multiplikation etc.

## Användningområden
Attribut är väldigt användbara om du vill att en nods effekt ska ha olika skalor per punkt. 

### Ge kurvor tjocklek
Ett exempel är med Sweep noden som automatiskt läser in `f@pscale` för att skala radien per punkt längst kurvan. Ett vanligt workflow med kurvor är att använda Resample SOP på en kurva och klicka i "Curve U". Då genereras attributet `f@curveu` som är ett värde som går från 0 till kurvans start, till 1 vid kurvans slut. Detta attribut kan du ta till en Attribute Remap SOP där du väljer curveu som "Original Name" och pscale i "New Name" och på så sätt kan du mappa om värdet för att skala radien längst kurvan med hjälp av rampen. Och därefter kopplar du till en Sweep.

## Geometry Spreadsheet
En lista över alla punkter/polygoner med alla attribut och dess värden.
<img src ="https://github.com/user-attachments/assets/04309182-c499-4643-9a16-0debb8265624" align="right" width="600">

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

## Resources

- [**SideFX - Geometry Components**](https://www.sidefx.com/docs/houdini/model/attributes.html#geometry-components)
- [**John Kunz - Attribute Glossary**](https://wiki.johnkunz.com/index.php?title=VEX_Attribute_Glossary)

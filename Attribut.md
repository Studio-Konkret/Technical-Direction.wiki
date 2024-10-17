## Vad är attribut

Attribut är värden som sparas över punkter, primitiver, vertecies eller hela objektet. Attributet P, till exempel, beskriver positionen för varje punkt i 3D-space. 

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

## Kända attribut

Vissa attribut har Houdini redan kännedom om hur de ska användas. Till exempel värden som skrivs till @P kommer påverka punkternas position, värden till @Cd kommer ändra geometrins färg. Kända attribut är följande:

### Geometri
* v@P - Position i world-space
* v@N - Normaler
* v@v - Velocitet
   * Renderingsmotorn använder detta attribut för att räkna ut motionblur. Om attributet inte redan existerar kan du räkna ut det med hjälp av Trail SOP
* i@ptnum - punktens unika nummer
   * Ej skrivbart utan räknas ut av houdini automatiskt och används i VEX/VOPS för att identifiera vilken punkt som koden körs över.
   * Varje punkts i@ptnum värde kan ändras om antalet punkter ändras. 
* i@numpt - antalet punkter
   * Ej skrivbart utan räknas ut av houdini automatiskt
* i@id - punktens identifierings-siffra
   * Skrivbar, påverkas inte av förändring i antalet punkter och används bland annat i partikelsimulering för att hålla reda på varje punkt även om punktnummret ändras.
* s@name - används ofta för att identifiera primitiver. 
   * När du ska packa geometri så kan s@name användas för att identifiera vilka primitiver som hör till samma objekt, annars packas alla till samma objekt även om de är topologiskt separata
* v@uv - UV

### Instansiering
* f@pscale - Uniform skala
   * Används för att etablera skalningsfaktorn vid Copy To Points SOP, men även radien vid Sweep SOP, och dessutom radien för en partikel i Grain Simulation
* v@scale - Skala per axis
* v@up - Används tillsammans med v@N för att etablera orentationen för varje instans och sätts oftast med värdet {0,1,0}

### Övriga
* f@Frame - det nuvarande frame-nummret
* f@Time - den nuvarande tiden
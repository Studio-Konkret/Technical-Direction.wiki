## ForLoop

<img src="https://github.com/user-attachments/assets/f79412c0-2900-428f-b0c8-666f894f8a89" align="right" width="250">

En forloop är utförandet av en process över flera iterationer.   
I houdini:s SOP består en forloop av ett block med en begin och end nod (input och output). 

Det finns två typer av gathermetoder:

- Feedback Each Iteration  
- Merge Each Iteration


**Feedback** menas att när iterationen når slutet förs resultatet tillbaka till  
början och processas igen.  
	Användbart om operationen ska vara rekursiv.

**Merge** börjar varje iteration på nytt och mergar ihop resultaten istället.   
	Anändbart om du ska skapa ett antal geometrier med variationer för varje iteration, ex. stenar med randomiserad noise offset baserat på iterationen som seed.

<img src="https://github.com/user-attachments/assets/7170dbe8-cbb8-4b1a-8aed-6fb13f28af6c" align="center" width="750">

> *För att förtydliga: "Process" är i det här fallet ett samlingsnamn för de SOP-noder inom loop-blocket som opererar över din input vid varje iteration.*

## ForEach

I en ForLoop bestämmer du själv hur många iterationer som ska genomföras, medan i en ForEach loopar den över varje enskilt geometriskt element. Det finns överlag fyra stycken ForEach-block presets du kan lägga ner;

- ForEach Point  
- ForEach Primitive  
- ForEach Named Primitive  
- ForEach Connected Piece

**ForEach Point** loopar över varje punkt. Varje iteration isolerar en punkt och applicerar nodernas effekter på dem enskilt. Notera att om du inputar polygonal geometri så kommer alla polygoner att försvinna eftersom punkterna splittas upp.

**ForEach Primitive** loopar över varje primitiv. Dvs. varje polygon eller ihopkopplad kurva. Notera att om primitivernas punkter ursprungligen är ihopkopplade med andra primitiver så kommer de att splittas upp, så vill du koppla ihop dem igen så behöver du använda “Fuse”.

**ForEach Named Primitive** loopar över alla primitiver med samma namn. Alltså om du t.ex. har använt en “Voronoi Fracture” och har ett namn-attribut för varje fraktur kommer varje iteration innehålla hela frakturbiten.

**ForEach Connected Piece** fungerar på exakt samma sätt som “Named Primitive”, förutom att den först skapar en “Connectivity” nod som ger ett “class” integer attribut som ger varje primitiv en siffra som identifierar alla primitiver som är ihoppkopplade med varandra.

## Metadata


<img src="https://github.com/user-attachments/assets/29df37c7-0c85-4cdb-902c-f4df22bdc00a" align="right">

Alla ForLoopar ger möjlighet till att komma åt metadata. Den metadatan som förmodligen är mest relevant för de flesta är “iteration”. Det är alltså ett detail attribut som representerar iterationsnumret för varje omgång. Metadatan genereras från en nod som skapas från en knapp på “Begin” noden som heter “Create Meta Import Node”. För att komma åt iterations-attributet och föra in det i en parameter, ex. i Offset i en mountain, kan vi skriva:

`detail(“../metadata_nodens_namn”,”iteration”,0)`

Första delen är pathen till noden vi vill åt (en punkt betyder “innuti den här noden” och två punkter betyder “ett steg ovanför”, alltså nätverket där mountain-noden befinner sig). Därefter namnet på attributet vi vill åt, i detta fall “iteration”. Och till sist väljer vi vilken komponent vi vill åt. Om attributet hade varit en vektor kan vi specificera vilken vektor-komponent vi vill åt genom att skriva 0, 1, eller 2\. Men eftersom iteration är en integer så skriver vi bara 0 som betyder “första komponenten”.

### Tips:

Det kan vara lite omständigt att behöva skriva in pathen till noden varje gång vi ska referera till attributet så om man vill kan man göra det på ett lite lättare sätt genom en Spare Input.

<img src="https://github.com/user-attachments/assets/0ccb148a-7ce3-435f-85c8-5a2f2f3caa18" align="center" width="250">
<img src="https://github.com/user-attachments/assets/1e8f3180-9749-415e-8568-41746c0bfb01" align="center" width="250">
<img src="https://github.com/user-attachments/assets/a867732a-8f74-4642-b709-86b0c716bc97" align="center">

Klickar du på det lilla kugghjulet längst upp till höger kan du klicka i “Add Spare Input”. Då skapas en ny parameter längst ner där du kan bara drag-and-droppa metadata-noden. Detta ger dig möjlighet att skriva detail(-1,”iteration”,0) istället för hela pathen.

Så det som händer nu är att Offset parametern ändrar sitt värde för varje iteration så att varje iteration får varierande resultat  

<img src="https://github.com/user-attachments/assets/6db102ca-7ab5-400d-bc22-0fcb05a3734e">


***


Resources:

https://tokeru.com/cgwiki/ForLoops.html 

https://www.sidefx.com/docs/houdini/model/looping.html 
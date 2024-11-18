## Float - Skalär

Floats är värden som beskrivs med ett enda tal och kan innehålla decimaler.

Exempel: 1.0 0.25 3.14 -33.52

## Integer - Heltal

En integer är ett heltalsvärde och är användbart för att räkna antal av någonting, eller som ett index-värde för att identifiera olika objekt.

Exempel: 1 -5 36 1111111111111112

## String - Sträng

En datatyp som innehåller text istället för siffror. Användbart för att identifiera olika objekt. Houdini använder sig av en sträng för att koppla material till geometrin genom att skriva ut primitiv-attributet `s@shop_materialpath` där värdet är sökvägen till materialet (ex. "/mat/my_material").

Exempel: "katt" "hello world"

## Vector - Vektor

En vektor i Houdini är en samling av floats, vanligtvis 3st, vi skriver ut den på följande vis {float0, float1, float2}

Vektorn kan representera en rad olika saker såsom en position, en färg eller en riktning. Ni har redan jobbat väldigt mycket
med vektorer när ni tex gjort färger eller normaler. Även UV är en typ av vektor där bara två av komponenterna används. 
När man pratar om en vektor som en position så kallar man oftast komponenterna för x,y & z medan i färgsamanhang pratar
man om RGB eller ibland HSV. Det som är viktigt att förstå är att det bara är data som är packad på ett visst sätt och en 
färgvektor kan lika gärna läsas som en positionsvektor. 

## Resources
[SideFX Data Types](https://www.sidefx.com/docs/houdini/vex/lang.html#data-types)

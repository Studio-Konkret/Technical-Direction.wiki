VEX är Houdini:s egna inbyggda scripting-språk. Löst baserat på C/C++. Störst användning vid manipulering av attribut. 

## Basics

### Struktur
VEX-kod brukar generellt bestås av:
1. **Deklarationer**: Etablera variabler.
2. **Funktioner**: Inbyggda kommandos för att manipulera geometin.
3. **Statements**: Kod-logik, ofta i loopar eller conditionals.

En kodrad avslutas med `;`.

Exempel på en vanlig VEX-kod:

`int number = 10;` _//Etablerar (deklarerar) en heltalsvariabel och tillsätter värdet 10_

`number += 5;` _//Adderar 5 till variabeln_



### Attribut
Du kan läsa eller skriva till attribut genom att skriva f@attributets_namn. f@ innebär att vex förväntar sig att attributet är en float (se [datatyper](https://github.com/Studio-Konkret/Technical-Direction/wiki/Attribut#datatyper)).

Exempel:

`v@Cd = {0.5,0.5,1};` _//Skriver ut attributet Cd med värdet R:0.5 G:0.5 B:1.0_

### Lokal variabel
Variabler deklareras i koden, och till skillnad från attribut så är de enbart lokala till koden, skrivs alltså inte ut till geometrin som ett attribut. 

Exempel:

`vector color = {0.5,0.5,1};` _//Deklarerar variabeln color med värdet R:0.5 G:0.5 B:1.0_

`vector color = v@Cd;` _//Läser värdet från attributet `v@Cd` och skrivs till variabeln `color`_

## Inbyggda Attribut/Variabler
Dessa värden kan du nästan alltid komma åt i VEX:
- `i@ptnum`  -   Punktnumret
- `i@numpt`  -   Totala antalet punkter
- `f@Time`   -   Nuvarande tiden i sekunder
- `f@Frame`  -   Nuvarande frame-numret
- `i@primnum`  -   Primitivnumret
- `i@numprim`  -   Totala antalet primitiver

## Grundläggande Funktioner
Dessa är några av de vanligast använda funktionerna:
- `fit(value,old_min,old_max,new_min,new_max)` - remappar om värdet från en range till en annan.
     > Exempel: För att mappa om ett värde som går mellan -5 och 20 till att det går från 0 till 1 skriver du `fit(value,-5,20,0,1)`
- `rand(seed)` - genererar ett random värde mellan 0-1 baserat på seed-värdet du stoppar in. Vanligtvis använder du `i@ptnum` som seed, vilket ger varje punkt ett unikt randomiserat värde.
- `sin()`,`cos()` - Trigonomiska funktioner. Gör om ett ökande värde till ett oscillerande värde. Används oftast för att skapa vågor.
- `length(vector)` - Mäter ut längden av en vektor (aka. vektormagnituden). 
     > Exempel: `length(v@v)` räknar ut hastigheten utifrån velocitets-vektorn
- `distance(vector_a,vector_b)` - Mäter avståndet mellan två vektorer.

## Ordlista:
* **Snippet**: Skriven kod. Ofta en eller flera rader som utför ett specifikt syfte.
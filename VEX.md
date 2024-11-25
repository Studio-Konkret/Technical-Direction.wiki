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

## Ordlista:
* **Snippet**: Skriven kod. 
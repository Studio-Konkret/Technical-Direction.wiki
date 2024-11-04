VEX är Houdini:s egna inbyggda scripting-språk. Löst baserat på C/C++. Störst användning vid manipulering av attribut. 

## Basics

### Attribut
Du kan läsa eller skriva till attribut genom att skriva f@attributets_namn. f@ innebär att vex förväntar sig att attributet är en float (se datatyper).

Exempel:

`v@Cd = {0.5,0.5,1};` 

### Intern variabel
Variablar deklareras i koden, och till skillnad från attribut så är de enbart interna, skrivs alltså inte ut till geometrin som ett attribut.

Exempel:

`vector Cd = {0.5,0.5,1};
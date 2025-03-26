## Vad är en volym?

<img src="https://github.com/user-attachments/assets/aa33d197-6e82-424e-859a-f6c5a704ae61" align="right" width="100">

En volym är ett fält uppbyggt av [voxlar](https://en.wikipedia.org/wiki/Voxel), som är ungefär som tre-dimensionella pixlar, där varje voxel innehåller ett värde.

&nbsp;

&nbsp;

## Volymklasser

<img src="https://github.com/user-attachments/assets/22d21340-1598-4936-82a7-e1c40f0f6cf3" align="right" width="350">

Houdini har primärt två olika typer av volymer, Fog och SDF.

&nbsp;

&nbsp;

&nbsp;

&nbsp;

<img src="https://github.com/user-attachments/assets/d9483494-db42-4095-9d24-0d371baf5732" align="right" width="350">

### Fog

Fog-volymer är ni nog mest bekanta med. Volymen representeras som om den vore en rök och varje voxels värde representerar volymens densitet. Man kan också se det som att varje voxel har en opacitet, ju högre densitet, desto tjockare och opakare blir volymen.

Fog volymer används för att skapa moln, vid pyro-simulering, environment fog etc. 

### SDF

<img src="https://github.com/user-attachments/assets/04219d19-e432-420c-bb89-ecef5f4624d6" align="right" width="250">

<img src="https://i.giphy.com/media/v1.Y2lkPTc5MGI3NjExZGw4azR2N283aWdjNXB3ajl5OTNkajFpbHpkOWEyNXMzcW9tb2g0MCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/HtBniDRf6bTYBFeMKU/giphy.gif" align="right" width="300">

SDF, eller Signed Distance Field är också uppbyggd av voxlar, men istället för att dess värden representerar volymens opacitet så representerar de istället avståndet från ytan. 

Voxlar med negativa värden betyder att de befinner sig innanför ytan, positiva betyder att de ligger utanför, och voxlar med värde 0 är där ytan befinner sig. Värdet är också distansen till ytan i world-space units.

Du kan addera eller subtrahera SDF-värdet för att offsetta ytan. Så med noises som opererar över värdet kan du applicera intressanta displacements med topologi som ändras dynamiskt. 

&nbsp;

&nbsp;

<img src="https://i.giphy.com/media/v1.Y2lkPTc5MGI3NjExbWxzZ2RjeWp6aWhldzZnazBtbHZvMjR1ZnJ4NmU1Y3o3MjUybHkwYyZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/VgiT13NnAQtJY009UI/giphy.gif" align="right" width="200">

&nbsp;

&nbsp;

Din SDF kan du rasterisera tillbaka till polygoner med hjälp av Convert VDB (Convert om det är en Grid volym).

På bilden till höger kan du även se möjligheterna med sdf-modelering jämfört med polygonal geometri, i huvudsak det faktum att topologin ändras dynamiskt. Noises kan generera hål och strukturer som inte är polygonalt kopplade till varandra.

&nbsp;

<img src="https://github.com/user-attachments/assets/6171fcb1-6e93-4ef5-8551-b82a04af14ba" align="right" width="200">

SDF:ens värde kan även samplas av annan geometri för att få varje given punkts avstånd från sdf:ens yta. Detta värde är avståndet i worldspace och används bl.a. för collision detection, fluid simulation och du kan dra in värdet till en sinus för att få ripples.

&nbsp;

&nbsp;

## VDB vs Houdini Standard Volume

Houdini erbjuder två olika frameworks för volymoperationer, VDB och Houdini Standard volymer. Dessa olika framworks har sina egna noder kompatibla med respektive typ. De urskiljer sig med prefixet/suffixet respektive "VDB" eller "Volume". Du kan se i [Info-fönstret](https://github.com/Studio-Konkret/Technical-Direction/wiki/UI-&-Noder#info) om ett objekt består av en VDB- eller Grid-volym.

### Houdini Standard Volumes (Grid Volumes)

En standard volym består av en bounding box, uppdelad i voxlar, där varje voxel innehåller värden. 

Native volymer kan vara tvådimensionella, alltså ett platt plan. Ett [heightfield](https://github.com/Studio-Konkret/Technical-Direction/wiki/HeightFields) är en 2D-volym. Dessa går även att läsas in i compositing som om volymen vore en bild.

### VDB

Byggd på OpenVDB ramverket och är ett mer optimerat sätt att representera över volymer eftersom enskilda voxlar kan vara aktiva eller inaktiva. De inaktiva voxlarna tar inte upp någon minnesplats (till skillnad från Standard Volymer där alla voxlar innanför bounding boxen är aktiva).

&nbsp;

<img src="https://i.giphy.com/media/v1.Y2lkPTc5MGI3NjExMTF3cDV6eGhoMDY1bzdxOWdwZThhOGc4a2psZGFkanVhZm45OGMyNiZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/4Ay627CJYDP42611He/giphy.gif" align="right" width="500" title="VDB volyms aktiva voxlar representerade som boxar">

#### Aktiva voxlar

I videon till höger kan ni se en sfär rasteriserad till en VDB SDF volym. De boxar ni ser är en representation av de aktiva voxlarna (extreriöra voxlar är röda och interiöra är vita). 

&nbsp;

&nbsp;

<img src="https://i.giphy.com/media/v1.Y2lkPTc5MGI3NjExZXVlbHlzNjlhaDgwcWF2eHRxc3JscXB5NG10NTJjaHJ6M3p2dXRwbSZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/VFAYubciCPkKP04PL7/giphy.gif" align="right" width="500">

&nbsp;

Detta förklarar varför volymen ibland kan bli ihålig om du t.ex. har ett för starkt noise som displacar sdf:en, eftersom det inte längre finns aktiva voxlar att tillsätta ett värde så långt utanför originalgeon.

&nbsp;

## Resources
[**SideFX - Volumes**](https://www.sidefx.com/docs/houdini/model/volumes.html)
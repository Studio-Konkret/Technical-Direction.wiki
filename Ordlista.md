## Houdini Specific

**SOP**	Surface operator- En nod som existerar på objekt nivå, tex en transformation, extrude, bend eller liknande

**VOP**	Vector operator . något som påverkar på en lägre nivå än en sop, och itererar över samtliga punkter, vertesies, volumer eller primitives. Nod versionen av vex

**VEX**	Programspråket som används i Houdini för att påverka geometri, volumer, shading mm

**CHOP**	Channel operator - något som opererar på en kanal och läser in den temporalt, dvs den ser en kanals förändring över tid, liknande en ljudprogram

**COPS/Copernicus**	Compositing operator - Houdinis compositing context där man arbetar med rasteriserade 2d objekt likt nuke

**SHOPS**	Shading operators Houdinis system för att bygga shaders, har till viss del ersatts av MAT kontexten (och även LOPS) men används fortfarande för 3:e-parts renderare 

**LOPS**	Ligting operators - Houdinins nya look dev context

**TOPS**	Task operator network - Houdinis pdg (procedrual dependecy graph) system, ett system för att automatisera arbetsflöden

**DOPS**	Dynamic operators, en kontext för simuleringar

**Promote (Geometri)** Konverterar ett attribut/grupp från en elementtyp till en annan. Till exempel från punkter till primitiver.

**Promote (Parameters)** Flyttar upp en given parameter från en nod till sin parent-nod. 

## Universal
	
**Point**	Grundläggande byggsten för att bygga geometri, har en vector position

**Vertex**	Liknande en punkt men har ingen egen position utan referar bara till en given punkt. Flera vertesies kan referara till samma punkt men en vertex kan aldrig referara till mer än en punkt

**Polygon**	Ett plan i 3d rymd, bestående av referenser till flera vertesies, minst två

**Polyline**	En polygon med bara två vertesies. Ett streck

**Triangle**	En polygon med tre vertesies

**Primitve**	En grundläggande form, kan vara en polygon, en volym, etc men också en form av fördfinierat objet tex en sfär eller en packad geometri

**Packed prims**	En geometri som fördefinerats och sparats och som sedan används som instans. 

**Volume**	Ett rasteriserat fält som antingen beskriver en densitet (tex ett moln) eller en yta

**Sdf**	Signed distance field en volym som beskriver en yta där 0 är ytan, negativt är insidan och positivt är utsidan

**VDB**	Volymformat opensource

**Field** Ett sätt att beskriva värden eller en funktion som tilldelar ett värde över ett område ([se här om du är en visual learner](https://www.reddit.com/media?url=https%3A%2F%2Fpreview.redd.it%2Fyfm29qabdst91.png%3Fwidth%3D259%26format%3Dpng%26auto%3Dwebp%26s%3D8489aa15fdddd678b82bef57002a3ff41bf75e17)). I Houdini kan vi använda volymer som beskriver ett field. Inom simulering bygger vi [vector fields](https://www.youtube.com/watch?v=vAbAbfeg8gg) för att göra intressanta rörelser till simuleringar.

**Icke-destruktivt (Non-destructive)** Att arbetet är utfört med all historik tillgänglig så att man har möjlighet att gå tillbaka till start om man ska ändra något.

**Procedurellt** Att en struktur eller () byggs på specifika regler och gör att ändringar du gör automatiskt justerar resultatet mot ett konsekvent mål. Till exempel en skyskrapa baserad på en kub ska du kunna ändra skalan och proportionerna på och din procedurella setup ska kunna placera taket på rätt plats och sätta dit fönster och annat greeble proportionerligt till formen. 



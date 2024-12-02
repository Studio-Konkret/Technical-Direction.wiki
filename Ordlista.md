**SOP**	Surface operator- En nod som existerar på objekt nivå, tex en transformation, extrude, bend eller liknande

**VOP**	Vector operator . något som påverkar på en lägre nivå än en sop, och itererar över samtliga punkter, vertesies, volumer eller primitives. Nod versionen av vex

**VEX**	Programspråket som används i Houdini för att påverka geometri, volumer, shading mm

**CHOP**	Channel operator - något som opererar på en kanal och läser in den temporalt, dvs den ser en kanals förändring över tid, liknande en ljudprogram

**COPS/Copernicus**	Compositing operator - Houdinis compositing context där man arbetar med rasteriserade 2d objekt likt nuke

**SHOPS**	Shading operators Houdinis system för att bygga shaders, har till viss del ersatts av MAT kontexten (och även LOPS) men används fortfarande för 3:e-parts renderare 

**LOPS**	Ligting operators - Houdinins nya look dev context

**TOPS**	Task operator network - Houdinis pdg (procedrual dependecy graph) system, ett system för att automatisera arbetsflöden

**DOPS**	Dynamic operators, en kontext för simuleringar

**VEX**         Vector EXpressions. Houdini:s egna programeringsspråk och används för en mängd olika kodbaserade operationer. Används främst i Wrangle 
                som är den nod du använder för att skriva och använda VEX-kod
	
**Point**	Grundläggande byggsten för att bygga geometri, har en vector position

**Vertex**	Liknande en punkt men har ingen egen position utan referar bara till en given punkt. Flera vertesies kan referara till samma punkt men en vertex kan aldrig referara till mer än en punkt

**Polygon**	Ett plan i 3d rymd, bestående av referenser till flera vertesies, minst två

**Polyline**	En polygon med bara två vertesies. Ett streck

**Triangle**	En polygon med tre vertesies

**Primitve**	En grundläggande form, kan vara en polygon, en volym, etc men också en form av fördfinierat objet tex en sfär eller en packad geometri

**Packed prims**	En geometri som fördefinerats och sparats och som sedan används som instans. 

**Volume**	Ett rasteriserat fält som antingen beskriver en densitet (tex ett moln) eller en yta

**Sdf**	Signed distance field en volym som beskriver en yta där 0 är ytan, negativt är utsidan och positivt är insidan

**VDB**	Volumformat opensource

**Promote (Geometri)** Konverterar ett attribut/grupp från en elementtyp till en annan. Till exempel från punkter till primitiver.

**Promote (Parameters)** Flyttar upp en given parameter från en nod till sin parent-nod. 



# COP (Copernicus)

<img width="853" height="479" alt="image" src="https://github.com/user-attachments/assets/f198326c-2f05-45bd-a921-a12a9bf0891d" />

COPs är Houdinis inbyggda bildhanterings-kontext och används framförallt till Compositing, Procedurell Textur-Generering och Texture Baking. 

Arbetssättet i COPs påminner en hel del om Substance Designer, men har möjligeten att rasterisera geometri och attribut likt Substance Painter och Mari.

## Bakgrund
COPs bilder är i grunden 2D-volymer, alltså voxlar som kan bestå av float värden, eller Vector3-värden för att beskriva färg, eller Vector4 för RGBA. Det faktum att bilden är representerad som en 2D-volym, kanske inte rakt av verkar särskilt anmärkningsvärt, 

## Datatyper
COPs, likt attribut, jobbar mellan olika datatyper. Ni har redan bekantat er med de flesta, men i COPs kan de ha andra termer, så nedan kommer en liten lathund:

| COPs datatyp | Allmän term | Beskrivning |
|--------------|-------------|-------------|
| Mono | Float | Ett skalärt värde |
| RGB | Vector3 | Beskriver primärt färg, men kan även användas för att beskriva Position eller Normal | 
| RGBA | Vector4 | Färg med en extra kanal för Alpha |
| UV | Vector2 | En tvådimensionell färg som används för projicering, likt UV på geometri |
| ID | Integer | Beskriver heltal och kan användas för att randomisera operationer för varje del med unikt integer-värde. T.ex. färg, offsets etc. Visualiseras som slumpmässiga färger|
| Geometry | N/A | Du kan importera geometri från SOPs som du kan använda för att förhandsvisa hur texturer representeras på den, eller för att rasterisera attribut från geometrin. (SOP Import noden används för detta) |

## Layer Properties
Varje lager innehåller metadata som beskriver två områden om hur lagret hanteras vid operationer. 
### Border type
Om du transformerar ett lager för att exponera pixlar som ligger utanför bildens ramar så används lagrets Border Type för att beskriva hur de exponerade pixlarna genereras.

| Border Type | Beskrivning | Exempel |
|-------------|-------------|---------|
| Constant | Sätter pixlarna utanför ramens värde till 0 | <img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/e77a0044-234c-4d21-a112-f47b4f037b7a" /> |
| Clamp | Applicerar kantens värde till alla nya pixlar | <img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/96c3464d-5317-4d19-9708-28c3a090427b" /> |
| Mirror | Repeterat speglar lagret | <img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/ad863805-e3f2-4c00-aa0c-109a9bbf2230" /> |
| Wrap | Tilear/Repeterar lagret. | <img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/d8dd3db0-2afb-4b8f-b246-ed1c5a087f8a" /> |
| Clip | Oklart vad skillnaden är mellan denna och Constant.  | <img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/5136999c-edda-4973-bbad-0054bf50b150" /> |

Värt att känna till är att noder som Transform COP har en parameter där man kan specificera Border behavior. By default kör den på Auto, vilket innebär att den väljer den Border type som lagret har som attribut. Man kan ställa in lagrets Border Type med en Layer Properties COP.

### Type Info
Lagrets type påverkar inte något värde i lagret, utan enbart hur lagret visualiseras i viewporten. 
Generellt inget ni behöver bry er om, de flesta noder sköter detta åt er. Läs mer om olika Types på SideFX [dokumentation](https://www.sidefx.com/docs/houdini/copernicus/glossary.html#type_info)

## Baking
COPs har likt Substance Painter sätt att baka attribut från geometrier till texture-maps. 

### Attribute baking (exempel-workflow)
1. Börja med att etablera ett attribut på din UV-mappade geometri. I detta exemplet ritar jag attributet `f@mask`.
<img width="400" alt="image" align="right" src="https://github.com/user-attachments/assets/e8337b7a-61ad-4eed-a45e-6276f7ad387c" />

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

***

2. Skapa ett COP nätverk och lägg ut en SOP Import nod, och i parametern "SOP Path" väljer du noden med geometrin och ditt custom attribut.
<img width="400" alt="image" align="center" src="https://github.com/user-attachments/assets/77f69401-a4fd-4802-89b4-e857daafadbd" />
<img width="400" alt="image" align="center" src="https://github.com/user-attachments/assets/65c89253-0e73-4aee-b0a4-33759b49b2f8" />

&nbsp;

&nbsp;

&nbsp;

***

3. Innan du rasteriserar attributen måste geometrin läggas i COPs texture space (vilket bara innebär att geometrin måste ligga inom -1 till 1 i X-axeln och -1 till 1 i Y-axeln). Geometrin måste även plattas ut i förhållande till dess UV-mappning. Båda dessa operationer görs med en "Rasterize Setup" COP, och i parametern "Space" ställer du in UVs.
<img width="1698" align="right" alt="image" src="https://github.com/user-attachments/assets/bde0017b-c4d5-4fb5-9848-e11946c37994" />

&nbsp;

&nbsp;

***

4. Nu för att rasterisera attributen till bild-pixlar kopplar du in en "Rasterize Geometry" COP. För att lägga till nya attribut att rasterisera klickar du på plus-tecknet vid "Number of Attributes". ställer in korresponderande datatyp (i det här fallet "Mono", eftersom attributet mask är en float) och sedan skriver in "mask" i "Name".
<img width="1822" align="right" alt="image" src="https://github.com/user-attachments/assets/974b7c12-0f23-4656-a0b7-c02d22cf1f21" />

&nbsp;

***

5. Om du vill förhandsvisa texturen som ett material på geometrin så kan du lägga ut en "Preview Material" COP, där du kopplar in geometrin från SOP Import i inputen "geo" och texturen för mask in i "basecolor".
<img width="1407" align="right" alt="image" src="https://github.com/user-attachments/assets/50cf2f76-f0fa-4924-a650-3183837eb937" />

&nbsp;

***

6. Nu kanske du märker en del svarta linjer som ser off ut. Detta händer pga att pixlar vid kanten av UV-shells blendas med tomma pixlar utanför. Detta är ett känt problem vid texturering och den vanligaste metoden för att lösa detta är expandera kant-pixlarna ut över kanten. Program som Substance Painter gör detta med ett knapp-tryck vid export, men i Houdini måste man använda en nod som heter "Extrapolate Boundaries"

Denna nod kräver två inputs, source: bild-lagret som ska expanderas, och fillarea: som är en svartvit mask som beskriver vad som är och inte är del av uv-shellsen, så att Extrapolate Boundaries vet var kanten befinner sig. By default så outputar "Rasterize Geometry" ett laer som heter "intrinsic:alpha". Denna kan du använda till "fillarea". 

Tänk på att parametern "Edge Offset" tenderar att vara för hög. Ofta får jag ett bättre resultat när jag stället in den på `-0.001`.

&nbsp;

<img width="1767" align="right" alt="image" src="https://github.com/user-attachments/assets/6d02691c-6966-4857-8c18-7df71817d4ce" />

&nbsp;

&nbsp;


***


### High-/Low-poly baking (exempel-workflow)

<img width="450" align="right" alt="image" src="https://github.com/user-attachments/assets/a480601f-9c8f-4a3a-89c6-524e4234e339" />

När du gör assets (ofta till spel) förekommer det att du sculptar fram detaljer på en high-poly geometri, som du sedan bakar ner som en Normal-map och/eller Displacement-map som du kan använda på en low-poly variant av geometrin. På så sätt kan du jobba med en optimerad geometri men behålla detaljerna. 

En quick rundown för den konventionella processen är att man har tre varianter av geometrin: en High-poly, en Low-poly och en Cage. 

Low poly: Den slutgiltiga geometrin och är den som innehåller UVn

High poly: Geometrin med alla detaljer

Cage: Ett hölje runt geometrin. Används för att skicka ut rays för att mäta height, normaler, ambient occlusion m.m. Kan skapas exempelvis genom att ta 
geometrin och lägga en "Shrinkwrap" SOP, och dra lite i "shrink amount" så att höljet ligger strax utanför geometrin. Du kan även ta low-polyn och lägga en "Peak" SOP för att trycka ut geometrin och använda som Cage.



&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

Nu till själva workflowet:

1. Skapa en high-poly geometri med mycket detaljer. I detta exemplet gör jag en sfär och använder SDF operationer för att etablera detaljerna.

<img width="1441" align="right" alt="image" src="https://github.com/user-attachments/assets/67eb7a7c-a772-409e-bf4d-feb3c504775d" />

Sedan behöver du preppa de tre varianterna av geometrin innan vi tar in dem i COPs.

&nbsp;

<img width="1457" align="right" alt="image" src="https://github.com/user-attachments/assets/7097e740-1240-4215-b6ab-b07a26fda342" />

&nbsp;


***


2. Vi börjar med Low (du behöver inte göra något med High). Först tar jag high-poly geometrin till en "Poly Reduce" SOP och ställer in så att den bara behåller 2% av polygonerna. Den siffran är oviktig, det var bara något som funkade i just denna situation. Det är en balansgång mellan att få geometrin så low-poly man kan, utan att siluetten ser för kantig ut.

<img width="1871" align="right" alt="image" src="https://github.com/user-attachments/assets/5cf849b2-0e73-4484-9454-f075c4e6e576" />

&nbsp;

***

3. Ni märker säkert att vissa kanter är för skarpa. Detta kommer orsaka problem när vi renderar denna eftersom den kommer få konstig shading. Vi löser detta enklast med en "Normal" SOP och sätter Cusp Angle till 180 grader så att alla normaler smoothas.

<img width="1801" align="right" alt="image" src="https://github.com/user-attachments/assets/61cfb707-f533-4e1c-89ac-28cb07fa1fae" />

&nbsp;

***

4. Nu behöver vi UV-mappa geometrin. 

<img width="400" src="https://media1.tenor.com/m/Bi5t9IXWlEkAAAAd/funny-sad-emoji-getting-disintegrated-into-dust.gif">

jk, det är faktiskt inte jättesvårt. 

När man bakar detaljer på det här sättet är det inte suuuper viktigt att UVn har snygga edge-flows, så länge alla shells är så lite distortade som möjligt. I Houdini 21.0 kom en ny nod vid namn "UV Flatten from Points" SOP som tar punkter från input 2 och splittar upp geometrin i UV-shells likt en [Voronoi](https://en.wikipedia.org/wiki/Voronoi_diagram) operation. Punkterna till input 2 kan skapas med en "Scatter" SOP, och i mitt fall gör jag att den genererar 15 punkter. Det tyckte jag var en sweet spot så att den generar tillräckligt många shells så att det blir så lite distortion som möjligt, men få nog att det inte blir för många kanter.

<img width="1606" align="right" alt="image" src="https://github.com/user-attachments/assets/d114fb9c-898d-4bd7-ac4a-ec2816f62ae0" />

&nbsp;

***

5. Nu är vi klara med Low-polyn och kan gå over till Cage. I det här fallet körde jag en "Shrinkwrap" SOP och därefter en "Peak" SOP för att trycka ut höljet en liten bit utanför geometrin. 
<img width="1591" align="right" alt="image" src="https://github.com/user-attachments/assets/2a814b78-8e95-4089-99fb-7856751c6741" />

&nbsp;

***

<img width="450" align="right" alt="image" src="https://github.com/user-attachments/assets/72db5091-c429-4894-9a22-10921923eb5f" />

6. Skapa ett COP nätverk. För att utfära bakningen har SideFX annordnat ett nod-recept med en färdig setup, vilket du kommer åt genom att lägga ner en "Bake Setup" COP. Då ser du att du får ut 3 stycken "SOP Import" COP, inkopplade till en Bake Geometry Texture. Gå in till varje "SOP Import" COP och hänvisa till respektive geometri.

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

***

<img width="450" align="right" alt="image" src="https://github.com/user-attachments/assets/7be144aa-0b61-4eaf-9a23-61254102a8c9" />

7. Glöm inte att aktivera "Enable UV Boundary Filling" för att slippa knasiga kanter.

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

***

<img width="450" align="right" alt="image" src="https://github.com/user-attachments/assets/ac037331-7376-4e78-9e42-5551f1b79fb1" />

**Resultat**

Mer om [Bake Geometry Textures](https://www.sidefx.com/docs/houdini/nodes/cop/bakegeometrytextures.html) på SideFX dokumentation.


&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;


***
## SDF-shapes
_WIP_

När man skapar former i COPs använder man sig av SDF:er. Ni känner säkert igen den termen från [[Volymer]], och i COPs är det byggt på precis samma grund. En SDF är under huven en float gradient som går positivt och negativt. De pixlar med värdet 0 beskriver var kanten befinner sig, positiva pixlar beskriver hur långt utanför kanten de beffinner sig och vice versa.

Nedan ser ni hur SDF:er visualiseras i COPs, respektive hur samma bild ser ut när man tittar på den i dess råa värden

<img width="350" alt="image" src="https://github.com/user-attachments/assets/7e139acd-7070-441e-a005-271f689f1453" />
<img width="350" alt="image" src="https://github.com/user-attachments/assets/c1b52734-2cad-4092-b3f7-13663b752e92" />

Här kommer ett par användbara SDF-noder:

| Nod | Beskrivning |
|-----|-------------|
| SDF Shape | Skapar en SDF form och har ett helt bibliotek med olika presets |
| SDF Blend | Tillåter dig att utföra boolean operationer mellan två olika SDF shapes |
| SDF to Mono | Konverterar din SDF Shape till en svartvit mask |
| Mono to SDF | Bygger en SDF shape från en svartvit mask |

**Tips:**

Jag tycker det är smidigt att använda "Layer Properties" COP och sätta SDF shapen till "None", och därefter lägga ut en "Remap" COP för att använda rampen och remappa till lite kul höjdskillnader. 

<img width="900" alt="image" src="https://github.com/user-attachments/assets/e5564505-94ae-4424-8dbd-e776e1c7197b" />


***

## Cables

Kort och gott så är cables en "ny" datatyp i COPs som gör det möjligt att lägga ihop flera lager till en och samma connection.

Säg att du har alla dina texture-maps, Base Color, Roughness, Normal och Displacement, och du behöver blurra alla maps. Förr så behövde man lägga ut en Blur nod för varje map och se till att alla blurrar samma mängd. Men nu med cables har du möjlighet att packa ihop alla maps till en koppling och blurra alla samtidigt. Fett va!

Även ett smidigt sätt att kunna blenda olika material på textur-nivå

<img width="900" alt="image" src="https://github.com/user-attachments/assets/706eedad-6fe5-4464-934b-dac88da1c4b3" />


***

## Spaces
_Coming soon_

***

## Slap Comp
_Coming soon_

***

## Export
_Coming soon_

***

## UDIMs
_WIP_

COPs har börjat introducera sätt att hantera UDIMs i arbetsflödet,

Säg att du har en modell vars UV är utspridd över ett par UDIMs.

<img width="1290" align="right" alt="image" src="https://github.com/user-attachments/assets/ac9e97fa-4121-41fe-bf2e-d3773ad7889a" />

Det du behöver göra i COPs är att du lägger ut en "Layer" COP som bara skapar ett tomt lager, och kopplar in den i en "Match UDIM" COP. Detta gör det möjligt för COPs image space att flytta sig 1 unit i X för att kunna hämta in nästa UDIM. Det som gör det lite bökigt i Houdini är att man bara kan titta på en UDIM i taget.

<img width="1734" align="right" alt="image" src="https://github.com/user-attachments/assets/fe85f998-292a-4b4e-802f-7ffed15a7d00" />

Det som gör det ännu jobbigare är att "Preview Material" COP har inte möjlighet att kunna läsa in alla UDIMs samtidigt. Detta kan komma att ändras i kommande versioner men nu när jag skriver detta (Jan 2026) så är det inte möjligt.  



***

## Unreal Engine Material

Säg att du jobbar på en procedurellt asset tool som är tänk att användas i Unreal och den behöver en någorlunda custom textur. Då är det så enkelt som att inom samma HDA låta geometrin gå in i COPs, applicera dina texturer med en "Preview Material" COP och sen låta detta COP-nätverk gå in till output för HDAn. 

<img height="350" align="left" alt="image" src="https://github.com/user-attachments/assets/1dbd9a1e-a8f1-438c-b4d5-34aef2342294" />

<img height="350" align="center" alt="image" src="https://github.com/user-attachments/assets/85870f40-7397-4db5-9609-ec382e468adf" />

Då kommer detta materialet, genererat i COPs automatiskt appliceras på din geometri i Unreal Engine i samma process

<img width="1200" height="477" alt="image" src="https://github.com/user-attachments/assets/af2e2c67-5f10-4df0-ace8-f1e5ae87af05" />

<img src="https://media3.giphy.com/media/v1.Y2lkPTc5MGI3NjExeWN2N3Q3N2l4bWp1OTNldjlrZHlzcGNwNTlpcnBkamQzejQweWg3dSZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/OWQhsPnDDDwVvYEaiq/giphy.gif">



***


## COPs Caveats

* COPs är fortfarande relativt nytt och tenderar att vara någorlunda instabilt. I min erfarenhet börjar Houdini sluta ge respons varje 10-30 minuter. Därför ser jag till att alltid ha en tom houdini session uppe i bakgrunden så att när Houdini inte vill samarbeta så kan jag spara, stänga ner och öppna snabbt i den andra sessionen. 

* Det finns inget inbyggt sätt att manipulera tiden i COPs, som t.ex. en TimeShift. 

* Stamp Points COP, Scatter on Curves COP och Scatter Shapes har bara möjlighet att ta in upp till 8 olika shapes åt gången.

* 
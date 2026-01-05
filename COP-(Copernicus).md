# COP (Copernicus)

COPs är Houdinis inbyggda bildhanterings kontext och används framförallt till Compositing, Procedurell Textur-Generering och Texture Baking. 

Arbetssättet i COPs påminner en hel del om Substance Designer, men har möjligeten att rasterisera geometri och attribut.

## Bakgrund
COPs bilder är i grunden 2D-volymer, alltså voxlar som kan bestå av float värden, eller Vector3-värden för att beskriva färg, eller Vector4 för RGBA. Det faktum att bilden är representerad som en 2D-volym, kanske inte rakt av verkar särskilt anmärkningsvärt, 

## Datatyper
COPs, likt attribut, jobbar mellan olika datatyper. Ni har redan bekantat er med de flesta, men i COPs kan de ha andra termer, så nedan kommer en liten lathund:

| COPs datatyp | Allmän term | Beskrivning |
|--------------|-------------|-------------|
| Mono | Float | Ett skalärt värde, oftast mellan 0-1 |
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

2. Skapa ett COP nätverk och lägg ut en SOP Import nod, och i parametern "SOP Path" väljer du noden med geometrin och ditt custom attribut.
<img width="400" alt="image" align="center" src="https://github.com/user-attachments/assets/77f69401-a4fd-4802-89b4-e857daafadbd" />
<img width="400" alt="image" align="center" src="https://github.com/user-attachments/assets/65c89253-0e73-4aee-b0a4-33759b49b2f8" />

&nbsp;

&nbsp;

&nbsp;

3. Innan du rasteriserar attributen måste geometrin läggas i COPs texture space (vilket bara innebär att geometrin måste ligga inom -1 till 1 i X-axeln och -1 till 1 i Y-axeln). Geometrin måste även plattas ut i förhållande till dess UV-mappning. Båda dessa operationer görs med en "Rasterize Setup" COP, och i parametern "Space" ställer du in UVs.
<img width="1698" align="right" alt="image" src="https://github.com/user-attachments/assets/bde0017b-c4d5-4fb5-9848-e11946c37994" />

&nbsp;

&nbsp;

4. Nu för att rasterisera attributen till bild-pixlar kopplar du in en "Rasterize Geometry" COP. För att lägga till nya attribut att rasterisera klickar du på plus-tecknet vid "Number of Attributes". ställer in korresponderande datatyp (i det här fallet "Mono", eftersom attributet mask är en float) och sedan skriver in "mask" i "Name".
<img width="1822" align="right" alt="image" src="https://github.com/user-attachments/assets/974b7c12-0f23-4656-a0b7-c02d22cf1f21" />

&nbsp;

5. Om du vill förhandsvisa texturen som ett material på geometrin så kan du lägga ut en "Preview Material" COP, där du kopplar in geometrin från SOP Import i inputen "geo" och texturen för mask in i "basecolor".
<img width="1407" align="right" alt="image" src="https://github.com/user-attachments/assets/50cf2f76-f0fa-4924-a650-3183837eb937" />

&nbsp;

6. Nu kanske du märker en del svarta linjer som ser off ut. Detta händer pga att pixlar 
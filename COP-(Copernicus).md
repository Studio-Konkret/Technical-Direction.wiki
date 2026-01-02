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
| Constant | Sätter pixlarna utanför ramens värde till 0 | <img width="505" height="505" alt="image" src="https://github.com/user-attachments/assets/e77a0044-234c-4d21-a112-f47b4f037b7a" /> |



# När du startar Houdini

… möts du av de tre viktigaste panelerna: Nod-nätverket, parameterfönstret och viewporten. Parametrarna speglar de inställningar du kan ändra på noden du har selectat i nätverksfönstret och viewporten visar resulatet.   
Nu befinner vi oss i OBJ-kontexten. För att utföra geometriska processer kan vi börja med att hovra musen över nätverkfönstret (node network), tryck TAB för att få upp listan med noder du kan lägga ner, och skriv “geo” och tryck ENTER. 

<img src="https://github.com/user-attachments/assets/768317f6-5e12-42c4-ac11-70b348be6646">

<img src="https://github.com/user-attachments/assets/2cce6fce-6136-47da-b048-f3d2aff523d0">

***

# Context-systemet

Houdinis kontext-system separerar olika arbetsuppgifter i olika arbetsmiljöer. (Tänk skillnaden mellan Shader Graph och Geometry nodes i Blender).

Dessa kontexter innefattar:

## <img src="https://github.com/user-attachments/assets/90616096-31c7-4929-8ffa-17749d5a07f0"> **Object (OBJ)** 

Här är scenen där du sätter ihop allt som ska synas i bild, geometri, ljussättning etc.

## <img src="https://github.com/user-attachments/assets/f618e257-75ce-44f7-bf6e-2c63deaae5cf"> **Geometry (SOP)**

Detta är den kontext de flesta håller sig till majoriteten av tiden. Här skapar och manipulerar du geometri och utför processer som påverkar dessa. Modelerings-kontexten kan man se det som.

## <img src="https://github.com/user-attachments/assets/a72c7665-fb9e-4767-8453-afda359796dc"> **Dynamics (DOP)**

Simulerings-kontexten

## <img src="https://github.com/user-attachments/assets/c3f12f53-0c7e-40c9-9f9e-f7307a3682af"> **Shading (SHOP/MAT)**

SHOP och MAT är båda kontexter för shading. MAT har ersatt SHOP för att efterlikna VOP-kontexten.

## <img src="https://github.com/user-attachments/assets/2a05c165-ddd9-4f61-8a87-12deafcca136"> **Rendering (ROP)**

Här kan du använda dig av renderingsnoder ex. Mantra, Redshift, Octane etc. för att exportera ditt verk. Vissa ROP noder finns även i SOP för att exportera geometrisk data, t.ex. ROP Geometry Output, ROP Alembic osv.

## <img src="https://github.com/user-attachments/assets/deb408ab-85af-43e8-b06b-5dda34140346" width="50"> **Compositing (COP/Copernicus)**

Där du manipulerar bilder. Kan användas både till compositing eller för att skapa texturer. Copernicus är det nya systemet från och med 20.5

## <img src="https://github.com/user-attachments/assets/3eb992f1-64fb-4320-a288-60031c060c1f"> **VEX (VOP)**

VOPs är nodbaserad kodning och använder sig av VEX-språket. VOP noder går även att använda för shading-syften.

## <img src="https://github.com/user-attachments/assets/719c1d25-0b19-4f53-8cc3-3f68f778488c"> **Channel (CHOP)**

Används för att påverka animationsdata. Ett exempel på applikation är att lägga animationseffekter på redan existerande keyframes, t.ex. spring, jiggle, smoothing etc. Kan även användas för att bygga constraints mellan flera kanaler.

## <img src="https://github.com/user-attachments/assets/a17860f0-8581-40dd-b56d-db761a3bc450"> **Layout (LOP)**

Uppfyller samma syfte som OBJ-kontexten. Är ett nyare assemble/layout miljö som är kompatibelt med USD-workflowet och låser upp möjlighet att rendera i den nya Karma renderaren.

## <img src="https://github.com/user-attachments/assets/287279be-3bef-4e0d-aac7-cd7c44262b14"> **Tasks (TOP)**

Noder för att automatisera vissa flerstegsprocesser. TOPs används främst vid exportering och caching. Även mycket effektivt för att generera wedges, dvs. massa olika varianter på geometrier. En applikation skulle kunna vara att du bygger ett system som skapar en version av en geometri, sätter in den i en turntable, renderar, lägger upp den på FrameIO och skickar mail till kunden, allt i ett knapptryck.

***


# Flaggor

<img src="https://github.com/user-attachments/assets/0b240ec1-642f-4758-8cba-acdf39d5a72d" align="right" width="200">

När du vill att en nod ska synas i viewporten måste du klicka i Display-flaggan. Detta gör du genom at hovra över noden och klicka på det blåa ögat.   
De flaggor du kan använda på SOP-noder är följande:

## **Display**

<img src="https://github.com/user-attachments/assets/fde1af92-062c-4df4-b23b-c64a2c885781" align="right" width="100">

Kortkommando: R  
Syfte: Noden syns i viewporten och i rendering.

## **Template**

<img src="https://github.com/user-attachments/assets/5c3ef17c-6df5-4099-9e59-bde5fa873eab" align="right" width="100">

Kortkommando: E  
Syfte: Noden syns som ghostad wireframe. Du kan ha en nod displayad, och en annan som template, för att se båda samtidigt.

## **Selectable Template**

<img src="https://github.com/user-attachments/assets/b53c50fd-0796-4edd-871c-077f91094c95" align="right" width="100">

Kortkommando: W  
Syfte: Precis samma som som vanlig template, förutom att du ser noden som om den vore fullt displayad.

## **Bypass**

<img src="https://github.com/user-attachments/assets/63154112-3c72-4dc9-bdc0-e1cc3bc5db8a" align="right" width="100">

Kortkommando: Q/B  
Syfte: Noden ignoreras.

## **Info**

Kortkommando: Mittenmusklick  
Syfte: Visa information om noden. Antal element, attribut, grupper, cooking time osv. ~~Inte riktigt en flagga på samma sätt men knappen ligger i samma radiala meny.~~  




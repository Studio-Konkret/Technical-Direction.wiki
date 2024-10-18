Houdini Digital Asset är ett fancy namn för verktyg du kan skapa och utnyttja, oftast i form av en nod. 

En HDA kan vara uppbyggd av ett gäng andra noder och är ett bra sätt att spara och återanvända en process.

Ett exempel skulle kunna vara att du bygger en HDA som gör en turntable utav en valfri geometri du kopplar in, med iställningar för rotationens hastighet.

## **Skapa hdan**

<img src="https://github.com/user-attachments/assets/9e75069c-7616-46f1-aa99-a84aeb052d58" align="right" width="150">

Du börjar med att lägga ner ett subnet, som kommer agera container för HDAn.

Högerklicka och klicka i “Create Digital Asset”.

Du får upp en meny där du kan namnge din asset. 

<img src="https://github.com/user-attachments/assets/889bf0b6-d479-43cb-89db-d5d1f4444234" align="right" width="350">

Tryck Create.

Du får nu upp fönstret “Edit Operator Type Properties” där du skapar slider och andra inställningar. Stäng ner fönstret just nu.

Dubbelklicka din HDA för att dyka in i den. 

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

## **Bygga funktionaliteten**

<img src="https://github.com/user-attachments/assets/27925d71-47bc-44ad-97fc-577e2d923fd1" align="right" width="200">

Mellan Inputen och Outputen, bygg funktionaliteten för HDAn. I vårt exempel kan vi bygga en turntable.

Lägg ner en transform. Skriv in expressionen $T i Y Rotation för att få input geon att roteras runt y-axeln över tid.

&nbsp;

&nbsp;

&nbsp;

## **Parameters**

I mitten är listan med HDAns parametrar, till vänster är de olika formerna av parametrar eller parameterobjekt du kan skapa, och till höger är inställningarna för parametrarna.

För att skapa en parameter drar du över en datatyp från väster till root.

Sätt namn och label. Namn läses internt för att hålla reda på parametrarna, medan Label är det namn som syns utanför.

Om vi nu gör en turntable skulle det passa med en Float för att bestämma hastigheten på rotationen. Namnge den “speed” och label “Speed”.

Tryck Apply för att applicera dina ändringar på HDAn.

Gå till nätverket och klicka dig ur HDAn så att du kan se noden. 

## **Koppla parametrar**

Detta görs på samma sätt som vi gjorde under hscripts. Högerklicka på parent-parametern, “Speed” i vårt fall, och klicka “Copy Parameter”.

Gå till child-parametern, högerklicka och klicka i “Paste Relative References”.

Nu styr alltså parametern du skapat parametern i HDAn.

I vårt fall med en turntable bör vi multiplicera speed med $T för att få geometrin att roterar över tid med en hastighet vi kan styra. 

## **Spara HDAn**

När du känner dig klar eller vill testa din HDA kan du markera din asset gå upp till Assets och klicka i Save Asset och välja din HDA. Därefter gå tillbaka till Assets och klicka i Lock Asset.

## **Tänk på:**

* När du kopplar parametrar för HDAs krävs det att pathen till parametern är relativ. Detta är en absolut path: "/obj/HDA/my\_cute\_lil\_asset1/speed"  
  Det betyder att parametern kommer leta efter en kanal från exakt den här pathen oavsett var asseten befinner sig. En relativ path ser ut så här:   
  "../speed"  
  Vilket betyder att pathen ändras relativt till var asseten befinner sig och kommer alltid kunna hitta den.  
    
* 

## **Överkurs**

### **Inputs**

Under “Edit Operator Type Properties” under “Basic” kan du ställa in antalet inputs och outputs. Minimum Inputs är antalet inputs användaren måste stoppa in för att inte få error. Maximum Inputs är det maximala antalet inputs användaren kan stoppa in. Med Min Inputs på 1 och Max Inputs på 2 måste användaren koppla till första inputen medan den andra inputen är valfri. 

Ett bra exempel på nod som utnyttjar detta är Sweep som kräver en kurva i första inputen, och du har samtidigt möjlighet att stoppa in en profil för sweepen, men detta är valfritt.

### **Sätta Default värde**

För att underlätta för artisten som ska använda ditt verktyg är det viktigt att du sätter bra default värden, så att artisten inte behöver spendera tid  till att gissa sig fram till en bra utgångspunkt.

Under “Edit Operator Type Properties” under “Parameters” om du selectar en av dina parametrar och kollar till höger kan du gå till fönstret “Channels” där du kan ställa in Default värdet.


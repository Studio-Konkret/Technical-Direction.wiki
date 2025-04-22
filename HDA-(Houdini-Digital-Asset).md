Houdini Digital Asset är ett fancy namn för verktyg du kan skapa och utnyttja, oftast i form av en nod. 

En HDA kan vara uppbyggd av ett gäng andra noder och är ett bra sätt att spara och återanvända en process.

Ett exempel skulle kunna vara att du bygger en HDA som gör en turntable utav en valfri geometri du kopplar in, med iställningar för rotationens hastighet.

## **Skapa HDA:n**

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

<img src="https://github.com/user-attachments/assets/c06a1c5c-3248-4772-9d8e-798143a97f1a" align="right" width="400">

I mitten är listan med HDA:ns parametrar, till vänster är de olika formerna av parametrar eller parameterobjekt du kan skapa, och till höger är inställningarna för parametrarna.

För att skapa en parameter drar du över en datatyp från väster till root.

Sätt namn och label. Namn läses internt för att hålla reda på parametrarna, medan Label är det namn som syns utanför.

Om vi nu gör en turntable skulle det passa med en Float för att bestämma hastigheten på rotationen. Namnge den “speed” och label “Speed”.

<img src="https://github.com/user-attachments/assets/acdb50d4-17b9-4fba-bcfd-703b3e50cd30" align="right" width="400">

Tryck Apply för att applicera dina ändringar på HDAn.

Gå till nätverket och klicka dig ur HDAn så att du kan se noden. 

<img src="https://github.com/user-attachments/assets/ce3f76de-ad07-478f-8e40-edf740b379c9" align="left" width="400">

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

## **Koppla parametrar**

<img src="https://github.com/user-attachments/assets/af97a16f-8d90-4abe-a233-63ce204101e6" align="right" width="500">

Detta görs på samma sätt som vi gjorde under hscripts. Högerklicka på parent-parametern, “Speed” i vårt fall, och klicka “Copy Parameter”.

Gå till child-parametern (Rotate Y i Transform i detta exempel), högerklicka och klicka i “Paste Relative References”.

Nu styr alltså parametern du skapat parametern i HDAn.

I vårt fall med en turntable bör vi multiplicera speed med $T för att få geometrin att roterar över tid med en hastighet vi kan styra. 

## **Spara HDA:n**

<img src="https://github.com/user-attachments/assets/8aaf0e19-9495-4509-8325-59c9b44dded7" align="right" width="300">

När du känner dig klar eller vill testa din HDA kan du markera din asset gå upp till Assets och klicka i Save Asset och välja din HDA. Därefter gå tillbaka till Assets och klicka i Lock Asset.

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

## **Ändra inställningar**

<img src="https://github.com/user-attachments/assets/3de86133-29f2-4ee2-b09b-682f20181aa9" align="right" width="300">

För att fortsätta göra ändringar i din HDA, till exempel parametrarna, behöver du öppna fönstret "Edit Operator Type Properties" som du får åtkomst till genom att selecta din hda, klicka på Asset > Edit Asset Properties... > [HDA:ns namn].

&nbsp;

&nbsp;

&nbsp;

&nbsp;

## **Tänk på:**

### Relativa paths
* När du kopplar parametrar för HDAs krävs det att pathen till parametern är relativ. Detta är en absolut path: 

<img src="https://github.com/user-attachments/assets/23043bc9-fae6-4376-b0c6-f2705ca446a0" align="left" width="25">

`"/obj/geo1/my_cute_lil_asset1/speed"`  

Så kan man **inte** göra. Det betyder att parametern kommer leta efter kanalen på exakta platsen du angivit i pathen. Den antar alltså att på OBJ-nivå har du en geo-nod som heter "geo1" och där inne ligger din HDA som dn antar heter "my_cute_lil_asset1". Om dessa krav inte uppfylls så slutar HDA:n fungera. Inte speciellt versitilt.

En relativ path ser istället ut så här:   

<img src="https://github.com/user-attachments/assets/9a247707-6cb2-4893-bebf-3e4535235a6a" align="left" width="25">

`"../speed"`  

Istället för att leta efter en exakt plats så kollar den utifrån var parameten själv befinner sig, `"."` betyder att den kollar på sin egna nod, och `".."` betyder att den kollar på noden ett steg upp i nätverksträdet, allså på HDA:n Vilket betyder att pathen ändras relativt till var asseten befinner sig och kommer alltid kunna hitta den.  
    
* 

## **Misc**

### **Inputs**

Under “Edit Operator Type Properties” under “Basic” kan du ställa in antalet inputs och outputs. Minimum Inputs är antalet inputs användaren måste stoppa in för att inte få error. Maximum Inputs är det maximala antalet inputs användaren kan stoppa in. Med Min Inputs på 1 och Max Inputs på 2 måste användaren koppla till första inputen medan den andra inputen är valfri. 

Ett bra exempel på nod som utnyttjar detta är Sweep som kräver en kurva i första inputen, och du har samtidigt möjlighet att stoppa in en profil för sweepen, men detta är valfritt.

### **Sätta Default värde**

<img src="https://github.com/user-attachments/assets/21f0c825-6476-4521-b3e9-b19356c75a49" align="right" width="300">

För att underlätta för artisten som ska använda ditt verktyg är det viktigt att du sätter bra default värden, så att artisten inte behöver spendera tid  till att gissa sig fram till en bra utgångspunkt.

Under “Edit Operator Type Properties” under “Parameters” om du selectar en av dina parametrar och kollar till höger kan du gå till fönstret “Channels” där du kan ställa in Default värdet.

&nbsp;

&nbsp;

### Var sparas HDA:n?

Era tools sparas som .hda eller .hdalc och hamnar i `Dokument/houdini{din houdini version}/otls`

## Resources

https://www.sidefx.com/docs/houdini/assets/index.html

https://tokeru.com/cgwiki/HoudiniHDA.html

https://www.youtube.com/watch?v=ybk8XWBnO4o

https://www.youtube.com/watch?v=0uCrncu6_cY
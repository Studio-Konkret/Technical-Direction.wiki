# HeightFields

<img src="https://github.com/user-attachments/assets/aa1d2fd5-a81a-4e6b-a680-b9561dbc056c" align="center" width="600">

## Vad är ett Heightfield

Ett heightfield är en 2D-volym, primärt bestånde av fältet "height" som beskriver voxlarnas höjd i 3D-space.

## Varför använda heightfields?

* Kraftfullt workflow för att generera terränger. I och med att ytan består av en volym så slipper man stretchingen som man ofta får om man har för kraftig displacement på polygoner (Notera att stretching fortfarande kan ske om sluttningen är för brant).

* Heightfields är prestandamässigt lättare än motsvarande högupplös polygonal geometri.

* Houdini har en hel drös med noder som opererar över heightfields som är specifikt konfigurerade för att emulera verklighetstrogna terränger.

* Unreal Engine kan läsa in heightfields och använda dess lager till smart materials.

* Unity kan också generera terrains från houdini:s heightfields.

## Begränsningar

* Terrängen kan enbart deformeras upp och ner, och ingen yta kan befinna sig rakt ovanför en annan. Du kan alltså t.ex. inte göra en tunnel med heightfields, och inga överhängande klippor heller.

* Av samma skäl får du mindre detaljrikedom ju brantare sluttningar heightfieldet har.

## Layers

Lager är extra fält du kan lägga till och är heightfields motsvarighet till [[attribut]]. Dessa lager kan användas för att ge olika delar av terrängen olika material. Noden "HeightField Erode" genererar lager automatisk för att urskilja vad den tror är vatten, jord, berggrund.

### Mask

Mask är ett lager som existerar sedan start och kan användas för att styra styrkan på en nod som opererar över heightfieldet. Mask visualiseras med en röd färg över terrängen.

## Heightfield noder

<img src="https://github.com/user-attachments/assets/8ab78c32-13d0-4944-a65d-780aadb36000" align="right" width="250">

* **HeightField**

   * Startpunkten. Här genererar du ditt heightfield och bestämmer skala och upplösning.

      * Det är rekomenderat att hålla sig så nära defaultvärdena som möjligt, eftersom defaultinställningar på alla HeightField noder är anpassade efter den skalan. Om du vill ändra skalan, gör det sist i så fall.

#### (Följande noder har prefixet HeightField)

<img src="https://github.com/user-attachments/assets/fa722f17-bf48-4b87-8fbe-2131cfd93fd0" align="right" width="250">

* **Noise**

   * Lik Mountain SOP och används för att generera bergsstrukturer eller en mask baserad på noiset.

&nbsp;

&nbsp;

&nbsp;

&nbsp;

<img src="https://github.com/user-attachments/assets/f8c4e4b0-2b20-4fc3-abad-37aed348af9a" align="right" width="250">

* **Paint**

   * Måla äver valfritt lager, ex. height eller mask.

&nbsp;

&nbsp;

&nbsp;

&nbsp;

<img src="https://github.com/user-attachments/assets/c33c3d1e-a310-46d5-85bd-01b73c15429c" align="right" width="250">

* **Distort**

   * Förvränger valfritt lager baserat på noise.

&nbsp;

&nbsp;

&nbsp;

&nbsp;

<img src="https://github.com/user-attachments/assets/49daccf5-a896-42cd-a0e4-5cf669583d51" align="right" width="250">

* **Pattern**

   * Genererar mönster. T.ex. vågor eller celler.

&nbsp;

&nbsp;

&nbsp;

&nbsp;

<img src="https://github.com/user-attachments/assets/f97ca098-f014-43d3-ae26-bf158b67747e" align="right" width="250">

* **Blur**

   * Du kan blurra valfritt lager men finns även möjlighet att shrinka eller expandera lagret.

&nbsp;

&nbsp;

&nbsp;

&nbsp;

<img src="https://github.com/user-attachments/assets/5be6a790-135c-4c7e-8bf7-a9fc4bd04b47" align="right" width="250">

<img src="https://github.com/user-attachments/assets/c987f744-32e0-4c60-a240-ed05d2b7b5c3" align="right" width="250">


* **Remap**

   * Som attribute remap.

&nbsp;

&nbsp;

&nbsp;

&nbsp;

<img src="https://github.com/user-attachments/assets/9dc90fce-aa23-432b-a9e6-6e93a3eeda09" align="right" width="250">

* **Mask by Feature**

   * Genererar mask från att analysera terrängegenskaper. Exempelvis mask från specifik höjd-omfång, lutning, rikting, kurvatur.

&nbsp;

&nbsp;

&nbsp;

&nbsp;

<img src="https://github.com/user-attachments/assets/a10d7bff-3a50-4229-b6ee-475d4aa7f019" align="right" width="250">

* **Flatten**

   * Plattar till terrängen till en specifik höjd eller till den genomsnittliga höjden.

&nbsp;

&nbsp;

&nbsp;

&nbsp;

<img src="https://github.com/user-attachments/assets/bedc1451-c21f-4b7e-b3ba-8417b53e341f" align="right" width="250">

* **Project**

   * Projicerar höjden från polygonal geometri.

&nbsp;

&nbsp;

&nbsp;

&nbsp;

<img src="https://github.com/user-attachments/assets/5cac1b58-1859-4586-a426-674f59b646a1" align="right" width="250">

* **Terrace**

   * Ger sluttningar trapp-liknade struktur.

&nbsp;

&nbsp;

&nbsp;

* **Mask Clear**

   * Raderar masken

&nbsp;

* **Layer**

   * Kombinerar två heightfields.

&nbsp;

* **Layer Copy**

   * Ungefär som attribute rename. Du väljer ett lager, t.ex. "mask" och flyttar över den till ett nytt lager. 

   * Bra att använda när du genererar masker med t.ex. "HeightField Mask by Feature" och vill flytta över dem till enskilda lager som senare ska användas i instansing och/eller texturering

&nbsp;

<img src="https://github.com/user-attachments/assets/6579825f-f729-44d7-b25d-c1eb69ab3baf" align="right" width="250">

* **Erode**

   * Simulerar erosion från regn och temperatur över tid. Väldigt användbar för att ge din terräng mer detalj och mer organisk look. Genererar även lager för vatten, jord och berggrund.

&nbsp;

&nbsp;

&nbsp;

&nbsp;

<img src="https://github.com/user-attachments/assets/29a2a61f-1781-406c-ba03-fe407a1b5035" align="right" width="250">

* **Slump**

   * Påverkar height genom att förflytta ett lager för att efterlikna hur jord glider neråt över tid pga sluttning och gravitation och ackumuleras på botten.

&nbsp;

&nbsp;

&nbsp;

&nbsp;

<img src="https://github.com/user-attachments/assets/be58979c-7a91-45d4-be7b-a25eb32b0345" align="right" width="250">

* **Mask by Geometry**

   * Genererar en mask från polygonal geometri. Användbar om du ex. har ett hus och vill använda HeightField Flatten där huset står.

&nbsp;

&nbsp;

&nbsp;

&nbsp;

<img src="https://github.com/user-attachments/assets/9c28b046-d961-4d4a-ade5-978fc7461f61" align="right" width="250">

* **Scatter**

   * Scattrar ut punkter på terrängen baserat på mask.
   * Innehåller inställningar för instansiering som ex. pscale, rotation.
   * Ger dig möjlighet att  lägga till instans-geometri
   * Obs. by default så behåller den både terrängen och instanserna/scatter-punkterna efter operationen. Om du vill enbart behålla instanserna så måste du klicka av "Keep Incoming Terrain"

&nbsp;

* **Output**
   * Exporterar Height och andra lager till texturer som du kan använda som displacement map och vidare texturering av terrängen.

&nbsp;

<img src="https://github.com/user-attachments/assets/7f509c53-b77b-479c-991a-213246f6fb0f" align="right" width="250">

* **Convert**

   * Konverterar HeightFieldet från 2D volym till polygonal geometri. UV genereras automatisk och alla lager skrivs ut som punkt-attribut.

&nbsp;

&nbsp;

## Tips

* Eftersom Height Fields är volymer så kan du använda andra noder som opererar över [Standard volymer](https://github.com/Studio-Konkret/Technical-Direction/wiki/Volymer#houdini-standard-volumes-grid-volumes), t.ex. Volume Wrangle, Volume Analysis, COPs. 
   > _(Gäller ej VDB noder)_

## Resources

[SideFX Height Fields](https://www.sidefx.com/docs/houdini/model/heightfields.html)

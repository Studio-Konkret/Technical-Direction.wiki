## Vad är ett Heightfield

Ett heightfield är en 2D-volym, primärt bestånde av fältet "height" som beskriver voxlarnas höjd i 3D-space.

## Varför använda heightfields?

Kraftfullt workflow för att generera terränger. I och med att ytan består av en volym så slipper man stretchingen som man ofta får om man har för kraftig displacement på polygoner (Notera att stretching fortfarande kan ske om sluttningen är för brant). Voxlarna justeras alltså dynamiskt efter topologin.

Heighfields är prestandamässigt lättare än motsvarande högupplös polygonal geometri.

Houdini har en hel drös med noder som opererar över heightfields som är specifikt konfigurerade för att emulera verklighetstrogna terränger.

Unreal Engine kan läsa in heighfields och använda dess lager till smart materials.

## Begränsningar

Terrängen kan enbart deformeras upp och ner, och inga voxlar kan befinna sig rakt ovanför andra voxlar. Du kan alltså t.ex. inte göra en tunnel med heightfields, och inga överhängande klippor heller.

## Layers

Lager är extra fält du kan lägga till och är heightfields motsvarighet till [[attribut]]. Dessa lager kan användas för att ge olika delar av terrängen olika material. Noden "HeighField Erode" genererar lager automatisk för att urskilja vad den tror är vatten, jord, berggrund.

### Mask

Mask är ett lager som existerar sedan start och kan användas för att styra styrkan på en nod som opererar över heightfieldet.

## Heightfield noder

* **HeightField**

   * Startpunkten. Här genererar du ditt heightfield och bestämmer skala och upplösning.

### Följande noder har prefixet HeighField

* **Noise**

   * Lik Mountain SOP och används för att generera bergsstrukturer.

* **Paint**

   * Måla antingen över height eller mask. Lik Attribute Paint SOP.

* **Distort**

   * Förvränger valfritt fält.

* **Pattern**

   * Genererar mönster. T.ex. vågor eller celler.

* **Blur**

   * Du kan blurra valfritt lager men finns även möjlighet att shrinka eller expandera lagret.

* **Remap**

   * Som attribute remap.

* **Mask by Feature**

   * Genererar mask från att analysera terrängegenskaper. Exempelvis mask från specifik höjd-omfång, lutning, rikting, kurvatur.

* **Flatten**

   * Plattar till terrängen till en specifik höjd eller till den genomsnittliga höjden.

* **Project**

   * Projicerar höjden från polygonal geometri.

* **Terrace**

   * Ger sluttningar trapp-liknade struktur.

* **Mask Clear**

   * Raderar masken

* **Erode**

   * Simulerar erosion från regn och temperatur över tid. Väldigt användbar för att ge din terräng mer detalj och mer organisk look. Genererar även lager för vatten, jord och berggrund.

* **Slump**

   * Simulerar hur jord förflyttar sig neråt över tid pga sluttning och gravitation och ackumulerar på botten.

* **Mask by Geometry**

   * Genererar en mask från polygonal geometri. Användbar om du ex. har ett hus och vill använda HeightField Flatten där huset står.

* **Scatter**

   * Scattrar ut punkter på terrängen baserat på mask.
   * Innehåller inställningar för instansiering som ex. pscale, rotation.
   * Ger dig möjlighet att  lägga till instans-geometri
   * Obs. by default så behåller den både terrängen och instanserna efter operationen. Om du vill enbart behålla instanserna så måste du klicka av "Keep Incoming Terrain"

* **Convert**

   * Konverterar HeighFieldet från 2D volym till polygonal geometri. UV genereras automatisk och alla lager skrivs ut som punkt-attribut.

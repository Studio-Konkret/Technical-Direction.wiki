* **Point** - Grundläggande byggsten för att bygga geometri, har en vektor position.
* **Vertex** - Liknande en punkt men har ingen egen position utan referar bara till en given punkt.
Flera vertesies kan referara till samma punkt men en vertex kan aldrig referera till mer
än en punkt.
* **Primitive** - En grundläggande form, kan vara en polygon, en volym etc. men också en form av fördefinierat objekt t.ex en sfär eller packad geometri.


<img src="https://github.com/user-attachments/assets/71b805d0-912d-4e80-a135-a840971bea22" align="right" width="500">


Bilderna till höger visar de element som bygger upp en polygonal geometri. En viktig distinktion för Blender användare är att vertex är i Houdini en punkt, medan vertex är ett element som beskriver kopplingen mellan en punkt och polygon.

<img src="https://github.com/user-attachments/assets/f664bd8f-108e-4c8e-a7cf-30efdb14c9dd" align="right" width="300">

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

## Primitive Types
* **Polygon** - Ett plan i 3d-space, bestående av referenser till flera vertecies, minst två.
* **Polyline** - En Polygon med bara två vertecies. Ett streck/kurva.
* **Packed Prims** - En geometri som fördefinierats och sparats och används som [instans](https://www.sidefx.com/docs/houdini/model/packed.html).
* [**Volume**](https://github.com/Studio-Konkret/Technical-Direction/wiki/Volymer)
   * **Fog** - Ett rasteriserat fält som beskriver en densitet (t.ex. ett moln)
   * **SDF** - Ett rasteriserat fält som beskriver en yta där 0 är ytan, negativt är utsidan och positivt är insidan.

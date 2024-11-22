Grupper är en samling av punkter, primitiver, vertecies eller edges (se [[elementtyper eller klasser]]). Grupper används i de flesta SOP noder för att kunna bestämma vilka delar av geometrin som ska påverkas av en given operation, till exempel vilka edges som ska bevlas eller vilka primitiver som ska extrudas. Väldigt användbart för att proceduralisera en operation.

Det finns flera noder som etablerar grupper, men den vanligaste är Group SOP. 

## SOP noder som opererar över grupper

* **[Group](https://www.sidefx.com/docs/houdini/nodes/sop/groupcreate.html)** - Skapa en grupp från selection, normaler, bounding box, edge angles eller slumpvis. 

* **[Group by Range](https://www.sidefx.com/docs/houdini/nodes/sop/grouprange.html)** - Grupperar element baserat på omfång. Användbart om du vill gruppera punkt 0 till punkt 9 eller varannan punkt.

* **[Group Transfer](https://www.sidefx.com/docs/houdini/nodes/sop/grouptransfer.html)** - Överför gruppen från de närmaste punkterna i input 2 till punkterna i input 1.

* **[Group Promote](https://www.sidefx.com/docs/houdini/nodes/sop/grouppromote.html)** - Konverterar en typ av grupp till en annan. T.ex. Point Group till Primitive Group.

* **[Group Expand](https://www.sidefx.com/docs/houdini/nodes/sop/groupexpand.html)** - Expanderar gruppen till närliggande element.
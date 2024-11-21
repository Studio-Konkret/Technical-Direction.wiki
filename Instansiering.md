# Instansiering

<img src="https://github.com/user-attachments/assets/beab66ce-e332-4633-911b-d8804969d7ec">

Instansiering är när du har en given geometri som kopieras ut över punkter. Den vanligaste typen av instansiering i Houdini är när du använder [Copy To Points](https://www.sidefx.com/docs/houdini/nodes/sop/copytopoints.html). Instansiering ger dig möjlighet att ge variera resultatet vid varje kopia genom att applicera instansattribut på varje punkt som beskiver kopians storlek, orientation samt vilken geometri som hamnar på en given punkt. 

## Instansattribut
* `f@pscale` - Uniform skala
* `v@scale` - Skala per axel
* `v@N` - Aim
   * Orienterar instansgeon
   * Originalgeons Z riktning alignas mot instanspunkternas N rikting.
     > _Om du t.ex instansar ut ett PigHead kommer du att se att grisens tryne riktas mot instanspunkternas `v@N`._
* `v@v` - Aim
   * Om `v@N` redan existerar kommer `v@v` adderas över den för att orientera geon mot instanspunktens färdriktning.
* `v@up` - Sekundär orientationsvektor
   * Används i kombination med `v@N` och/eller `v@v` för att etablera vilket håll instansgeons y-axel ska försöka riktas mot.
   * Rekommenderas att använda för att undvika att instansgeon flippar.
* `s@name` - Instansvariant
   * Om du vill kopiera ut flera varianter av objekt (t.ex. träd, stenar och buskar) kan du ge dessa geometrier unika namnattribut. Instanspunkterna med matchande namnattribut kommer ta korresponderande objekt och kopiera den till punkten om du aktiverar "Piece Attribute" inställningen i Copy To Points.
     > Tips: Du kan randomisera namnattributet med en Attribute from Pieces (Första inputen är instanspunkterna och andra inputen är biblioteket med alla instansgeometrier).

## Packade Instanser
Om du har hundratusentals instanser och du känner att det börjar bli tungt kan det vara värt att aktivera "Pack and Instance". Detta gör att varje instans består av en referens till originalet, istället för att instanserna är självständiga geometrier.

<img src="https://github.com/user-attachments/assets/b513e708-3616-4012-af58-2b9ea439260b" align="center" width="500">

Packade primitiver har fördelen att de tar upp mycket mindre minne, men med begränsningen att du inte kan göra individuella edits på instansernas geometri efter copy to points.

## Resources:

[SideFX - Copying geometry to points](https://www.sidefx.com/docs/houdini/copy/copytopoints.html)

[SideFX - Instancing Attributes](https://www.sidefx.com/docs/houdini/copy/instanceattrs.html)

[Wiki - Attribut](https://github.com/Studio-Konkret/Technical-Direction/wiki/Attribut)

[SideFX - Packed Primitives](https://www.sidefx.com/docs/houdini/model/packed.html)
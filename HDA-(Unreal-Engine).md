Houdini och Unreal har samarbetat fram ett workflow för att du ska kunna utnyttja styrkorna hos bägge programmen.

Säg att din kollega är en layout artist och ska populera en Unreal miljö med byggnader. Hen kan säkert hitta flera plugins på Unreal Marketplace som gör just detta, men kanske ingen matchar er stil och era behov helt och hållet. Du som Technical Artist kan då bygga en procedurell HDA som uppnår det resultat som önskas, med lättanvända parametrar som layout artisten kan installera som ett verktyg i Unreal. 

## Installation

### Houdini Engine
Artisten som ska använda HDAn i Unreal måste ha Houdini Engine installerat.

1. Installera Houdini Launcher (om du inte redan gjort det)
2. Se till att du är inloggad på ett konto med Houdini Licens
3. Gå till Engine Plug-Ins och klicka på Install
4. Du kommer få en pop-up där du kan klicka i Unreal Engine (säkerställ att Unreal Engine pluginet matchar ditt Houdini versionsnummer)
5. Leta fram din Houdini Engine directory. Den brukar du kunna hitta under:
   - `Program Files\Side Effects Software\Houdini Engine\Unreal\{din houdini version}\5.x` 
6. Kopiera mappen "HoudiniEngine" och lägg den antingen under Unreal Engine programmets Plug-in folder, eller under ett specifikt projekt.
   - **(Rekommenderas)** Unreal:s directory ligger: `Program Files\Epic Games\UE5.X\Engine\Plugins\Runtime` och i mappen "Runtime" lägger du Houdini Engine
   - Unreal projektets directory är: `\Unreal Project\Plugins\Runtime` och i mappen "Runtime" lägger du Houdini Engine
7. Öppna Unreal Engine och gå till Plugins och säkerställ att Houdini Engine är aktiverad.

Viktigt att nämna gällande licens så tillåter SideFX enbart 1-2 Houdini FX/Indie installationer per licens. Men Houdini Engine har ingen sådan gräns, så länge den är kopplad till en licens.

## Importera HDA:n

I Unreal kan du öppna Content Drawern, högerklicka och längst upp ska du trycka i Import, och välj din hda. Du ska nu kunna drag-and-droppa din Houdini Asset in i viewporten.

> Vanligtvis sparas de HDA:s du skapar i mappen Dokument/houdini{din houdini-version}/otls

I Outlinern kan du hitta din asset och selecta den för att få upp alla inställningar.

Om du ser en grön text som säger "Houdini Engine Session READY" har du lyckats. Om den säger något annat kan det bero på något fel med licensen eller själva installationen.

## Använda HDA:n

### Parameters
I Detail-panelen kan du scrolla new till Houdini Parameters. Här ligger alla parametrar du har promotat. Du kan justera parametrarnas värde och se att din HDA cookas enligt dina inställningar.

### Custom Inputs
Om du har en HDA som förväntar sig en kurva eller annan geometri måste du tilldela din HDA detta.

#### Geometry Input
Tar in en geometri från Content Drawern

#### World Input
Tar in geometri från din scen. För att selecta klickar du på Start Selection, sen selectar du geometri/-erna (enklast från Outlinern) och sen klickar du på Use Current.

#### Curve Input
Genererar en kurva som används som input. För att flytta kurvans punkter behöver du fört ha din HDA selectad, sen kan du se små gråa rutor som du dubbelklickar på så för du upp en transform handle, och nu kan du flytta kurvans punkter. Om du vill lägga till fler punkter så kan du dubbelklicka på en punkt, högerklicka och clicka Add Control Point. By default så är kurvan du ritar ut en polygon-kurva, om du vill använda bezier-kurva till exempel kan du klicka i Curve Type och välja Bezier.
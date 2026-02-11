## 1. Node Info
Om du får en varning från en nod så brukar du alltid kunna ta upp Node Info rutan får att få en ledtråd till orsaken till problemet och hur du ska lösa det. 
<img width="960" alt="image" src="https://github.com/user-attachments/assets/c5aeaae2-bb46-4ffc-94a4-0ffec55eb990" />

I detta exempel så funkar inte vår Group SOP. Error-texten lyder "Selected bounding option only works with <ins>point groups</ins>", så det betyder alltså att vi har valt fel Group Type och måste ändra den till points/vertecies.

Felsökning i wrangles kan vara lite knepigare. De vanligaste problemen härstammar från felaktig syntax. 
<img width="960" alt="image" src="https://github.com/user-attachments/assets/ef8a0352-355f-4ff1-b702-831e3d86e4c6" />
Här kan vi se att wranglen känner av att det saknas en parentes. 

## 2. Viewport
Houdini:s viewport kan bugga ibland. Då kan du se objekt du egenetligen inte borde se, eller rent utav fel resultat. Då behöver du resetta viewporten, vilket du kan göra genom att klicka på "Labs" tabben längst upp och klicka i "Reset viewport", om du har Labs. Om du inte har labs så kan du gå till Scene-view, stänga ner den, och sen klicka på + och lägg till en ny Scene viewer. 

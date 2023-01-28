# Testen

Ik heb mijn website op verschillende momenten getest en ik heb mijn bevindingen hier gedocumenteerd

## Images

Ik zag dat mijn afbeeldingen heel erg langzaam laadde op de pagina. Dit kwam omdat de bestanden van de plaatjes heel groot waren. Dus heb ik gebruik gemaakt van mijn voorkennis, en heb ik de afbeelding grootte aangepast met [Photoshop](https://www.adobe.com/nl/products/photoshop/landpb.html?gclid=Cj0KCQiAlKmeBhCkARIsAHy7WVvi0RpQcnczDy5dAvN0ckLW5V7-vXCLAvHuj_3B0fS2EryuIi8nYQYaAuOwEALw_wcB&mv=search&mv=search&sdid=LZ32SYVR&ef_id=Cj0KCQiAlKmeBhCkARIsAHy7WVvi0RpQcnczDy5dAvN0ckLW5V7-vXCLAvHuj_3B0fS2EryuIi8nYQYaAuOwEALw_wcB:G:s&s_kwcid=AL!3085!3!341238469646!e!!g!!photoshop!1441876981!53805773982).

![wiki copy](https://user-images.githubusercontent.com/106411511/213674418-44a5183c-9fca-4677-945d-10a0deae1663.jpg)

De afbeeldingen hadden een hele hoge resolutie van 240 ppi, maar op beeldschermen heb je eigenlijk al genoeg aan een resolutie van 72 ppi. Ik had het veranderd en toen laadde de foto's wel heel snel.

## Polypane

Na de We ♥ Web met Kilian Valkhof over Responsive Design Ground Rules heb ik kennis gemaakt met [Polypane](https://polypane.app/). Ik vond het heel handig om te gebruiken en gebruik het nu om mijn website te testen. 

Polypane maakt het heel makkelijk om je website op meerdere schermen te bekijken. Ik heb dit eigenlijk ook gebruikt tijdens het schrijven van mijn code, in plaats van Google Chrome steeds kleiner en groter maken. 

<img width="1791" alt="Screenshot 2023-01-27 at 11 10 21 AM" src="https://user-images.githubusercontent.com/106411511/215061077-f4471048-da9b-432c-9642-8d7670e407c6.png">


## Toegankelijkheid Testen

### Lighthouse

Ik had mijn website ook getest op toegankelijkheid. Ik ben erachter gekomen dat ik was vergeten om mijn image ALT terug te zetten na het fixen van een issue die ik had met het laden van mijn afbeeldingen. Mijn afbeeldingen waren eerst namelijk wel te zien via de locale versie van de webpagina, maar toen ik het op GitHub had geplaatst, waren de afbeeldingen niet zichtbaar. 

Ook waren er contrast problemen. Deze had ik ook al gezien toen ik de website van de opdrachtgever had getest. Ik heb tijdens de presentatie met de opdrachtgever wel aangegeven dat er een contrast probleem was met de roze buttons en de witte tekst. Maar ook de lichtgrijze tekst op de witte achtergrond. Zelf heb ik er op dit moment niets aan gedaan om het te veranderen, want de kleuren stonden vast in de huisstijl en ik wilde er niet van afwijken, omdat ze dat liever niet hadden. 

<img width="510" alt="Screenshot 2023-01-27 at 11 12 21 AM" src="https://user-images.githubusercontent.com/106411511/215061482-bc629f1f-fa07-480e-8ad5-5437b1ee2322.png">


***


Ik heb uiteindelijk mijn image ALT terug gezet en de test opnieuw gedaan.

<img width="510" alt="Screenshot 2023-01-28 at 1 01 17 PM" src="https://user-images.githubusercontent.com/106411511/215265379-687f9b4b-d14a-46ae-84ff-ee1c1ea6cafa.png">


### Keyboard test

Ik kan niet alles selecteren met mijn keyboard dus daar moet ik nog aan gaan werken. Je kan wel door het menu heen maar daarna springt het alleen naar mijn link.

### Screenreader 

De screenreader leest op dit moment wel voor als je echt de tekst selecteert, maar als je helemaal niets kan zien, of moeite hebt met zien is dit eigenlijk al vervelend. Dus ik moet hiervoor ook een oplossing vinden.

## Media Queries testen 

De eerste keer dat ik mijn media queries had toegevoegd in mijn CSS file heb ik eerst even gekeken of het wel goed werkt, voordat ik verder ging. Ik heb de web page live gezet en vervolgens geopend op mijn telefoon (iPhone 14 Pro Max), macbook (16-inch) en mijn iPad pro (11-inch).
In mijn CSS heb ik voor mobile een rode achtergrond, tablet een groene achtergrond, kleine laptop schermen een donkerrode achtergrond en voor grote schermen zoals desktops een paarse achtergrond. 

Hier zijn screenshots van mijn resultaten:

### Telefoon

![IMG_0337](https://user-images.githubusercontent.com/106411511/212127412-4df171f3-9600-4733-ab55-317480ed94af.PNG)

### iPad (verticaal)
![IMG_0149](https://user-images.githubusercontent.com/106411511/212128797-6247c233-e9d5-4e98-9d92-a7d7b929075e.PNG)

### iPad (horizontaal)
![IMG_0150](https://user-images.githubusercontent.com/106411511/212128903-60b52ac8-46a8-453d-bb39-96efc8ed0ee8.PNG)

### Macbook (16-inch)
<img width="1792" alt="Screenshot 2023-01-12 at 5 44 14 PM" src="https://user-images.githubusercontent.com/106411511/212128037-17a6a831-deaa-4fe2-94f2-ba014a876e97.png">



## De opbouw

Voor het maken van deze widget ben ik eerst begonnen met 2 aparte bestanden. Een html en een css bestand. Hier heb ik alles in gemaakt. De styling en de code van de html.

Daarna heb ik deze bestanden samengevoegd in 1 javascript document. (dit is zo omdat dit makkelijker was voor het eindresultaat en de andere gebruiker als iemand anders ooit nog hieraan wilt werken)

Dit is hoe ik de bestanden heb samengevoegd.:

De css heb ik toegevoegd aan de hand van deze code.

```js
// Function to add CSS styles
const addCSS = () => {
  const styleElement = document.createElement("style");
  styleElement.textContent =

```

Deze code geeft aan dat de code die er daarna in komt te staan gaat om css code. 

Dus heb ik mijn css code hierin geplakt.

```js
document.head.appendChild(styleElement);
};

```
Daarmee is de css toegevoegd.


Daarna heb ik ook mijn html in dit bestand geplakt, nadat ik deze code had ingevoerd.

```js

// Function to create and append the widget to the body
const createWidget = () => {
  const section = document.createElement("section");
  section.className = "campspace_widget";
  // I want to load an image from the json file
  const widgetContent =

```
Dit geeft aan dat het hier gaat om de code van een section. 

Hier heb ik mijn html van deze section ingeplakt. 

```js 

section.innerHTML = widgetContent;
  document.body.appendChild(section);

  addCSS();
};

createWidget();

```

En zo is alles toegevoegd in 1 bestand. Bij de server.js 


***

## Eindresultaat

De opdrachtgever wilde dit bestand in 4 zinnen script code hebben, zodat andere klanten van hun de widget makkelijk kunnen toevoegen. Ze had ons een voorbeeld gestuurd, deze is hieronder te zien.

<img width="753" alt="Scherm­afbeelding 2023-06-23 om 11 20 56" src="https://github.com/anoukbruinn/proof-of-concept-campspace/assets/112856687/74e90f5d-7eea-44b4-841e-a3331e20ad81">

Dit is de uiteindelijke code geworden.

```html
    <script src="https://cdn.rawgit.com/anoukbruinn/campspace-widget/main/widget.js"></script>
    <script>
      createWidget();
    </script>
```

```html

<script src="https://cdn.rawgit.com/anoukbruinn/campspace-widget/main/widget.js"></script>
    <script>
```

Deze script code zorgt ervoor dat alle code dat in het widget.js bestand in 1 zin code wordt toegevoegd. 
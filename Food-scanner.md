Aan het begin van deze dag kregen wij de opdracht om een user story te kiezen om een app te maken die gebruik maakt van ee API.

### User Story

Als foodie, wil ik tijdens het boodschappen doen een product kunnen scannen, zodat ik meer informatie over het product kan lezen en een goede keuze kan maken of het bij mijn dieet past.

### Open Food Facts

Voor dit prototype wil ik een app maken waar je makkelijk producten kan scannen en bepaalde voedingswaarden kunt zien van producten. 

Voor deze User Story maak ik gebruik van de toegewezen API van [Open Food Facts](https://nl.openfoodfacts.org/data). Deze API heeft veel data over producten en de voedingswaarden die er bij horen.

### Barcode scanner

Naast de Open Food Facts API moest je ook barcodes kunnen scannen om zo een product te vinden. Om dit voor elkaar te krijgen moest ik ook gebruik maken van een [barcode API](https://developer.mozilla.org/en-US/docs/Web/API/Barcode_Detection_API). Over het gebruik van deze API's leg ik later in dit document uit.

## Het process

### Schetsen

Om te beginnen met een app was het belangrijk om schetsen te maken om duidelijk te krijgen hoe ik mijn app wil indelen. Deze schermen zie je hier beneden.

<img src="https://github.com/MartijnvdLans/food-scanner/blob/main/Docs-Wiki/Screen%20-%20page%201.png?raw=true" WIDTH="300px">
<img src="https://github.com/MartijnvdLans/food-scanner/blob/main/Docs-Wiki/Screen%20-%20page%202.png?raw=true" WIDTH="300px">
<img src="https://github.com/MartijnvdLans/food-scanner/blob/main/Docs-Wiki/Screen%20-%20page%203.png?raw=true" WIDTH="300px">

In het derde scherm is te zien dat het originele idee een gepersonaliseerd 'programma' bevatte. Helaas is dit in de app uiteindelijk niet gelukt.

### API en Barcode toevoegen

Het lukte eigenlijk al redelijk snel om de API van Open Food Facts te fetchen en zo lukte het ook meteen om producten uit de json data te halen.

<img src="https://github.com/MartijnvdLans/food-scanner/blob/main/Docs-Wiki/api-succes.png?raw=true" WIDTH="300px">

Mooi, het makkelijke was nu uit de weg! Nu de barcode scanner ... 

Dit was helaas niet zo makkelijk. Het lukte me redelijk snel een camera te verbinden en deze te laten werken op mijn samsung. Een barcode detecteren ging echter niet zo makkelijk. Na de hele middag in onze haren te zitten was het met behulp van Bas, Joeri en Kiara gelukt om de barcode scanner aan het werk te krijgen. De code die ik had was wel nog enorm rommelig.

```js
window.onload = () => {
  detect();
};


async function detect() {
  const barcodeDetector = new BarcodeDetector();
  const list = document.getElementById("barcodes");
  let itemsFound = [];
  const mediaStream = await navigator.mediaDevices.getUserMedia({
    video: { facingMode: "environment" }
  });

  const video = document.createElement("video");
  video.srcObject = mediaStream;
  video.autoplay = true;
  video.videoWidth = "300px";
  video.videoHeight = "300px"

  list.before(video);


  function render() {
    barcodeDetector
      .detect(video)
      .then((barcodes) => {
        barcodes.forEach((barcode) => {
          if (!itemsFound.includes(barcode.rawValue)) {
            itemsFound.push(barcode.rawValue);
            const li = document.createElement("li");
            li.innerHTML = barcode.rawValue;
            const newBarcode = barcode.rawValue; 
            list.appendChild(li);
            const getURL = 'https://world.openfoodfacts.org/api/v0/product/' + newBarcode+ '.json'
            fetch(getURL).then(response => response.json())
            .then(response => {
                console.log(response.product)
        
                const product = {
                    name: response.product.product_name,
                    brand: response.product.brand_owner,
                    nutriscore: response.product.nutrient_levels.fat,
                    img: response.product.image_front_url
                }
        
                const markup = `
         <div class="person">
                <img src=${product.img}>
                <h2>${product.name} </h2>
            <h3>
                ${product.brand}
            </h3>
            <p class="location">${product.nutriscore}</p>
         </div>
        `;
        
        document.querySelector("main section:first-of-type").innerHTML = markup;    
            })
            .catch(error => document.body.insertAdjacentHTML('beforebegin', error))
          }
        });
      })
      .catch(console.error);
  }

// barcode getter

// const barcode = "li.innerHTML";

  (function renderLoop() {
    requestAnimationFrame(renderLoop);
    render();
  })();
}
```

### Camera

De rest van de tweede dag heb ik geprobeerd om een oplossing te zoeken om een specifieke camera te selecteren op je telefoon. Omdat mijn camera meerdere lezen heeft selecteerde de live video automatisch mijn visooglens, wat heel naar was. Het lukte niet om deze te veranderen, helaas. 

Door dit probleem had ik me helaas nog niet op styling gefocust.
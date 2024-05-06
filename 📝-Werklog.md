# 📅 15-04-2024 | Sprintplanning

## 1️⃣ Week 1

### Taken
1. Leertaak User Experience Enhanced Website
2. Deeltaak Break the Web
3. Deeltaak JavaScript Fundamentals

### Checkpoints
* 15/04 2.5.3 Reflectie Midterm
* 19/04 2.1.2 Code & Design Review EJS Partials + UI States
* 19/04 2.1.3 Break the Web

### Bewijslast verzamelen
* 19/04 2.4.2 Schetsen

## 2️⃣ Week 2

1. Leertaak User Experience Enhanced Website
2. Deeltaak JavaScript Fundamentals

### Checkpoints
* 26/04 Code & Design Review

### Bewijslast verzamelen
* 26/04 2.5.1 We <3 Web


## 3️⃣ Week 3

1. Leertaak User Experience Enhanced Website
2. Deeltaak JavaScript Fundamentals

### Checkpoints
* 08/05 2.3.2 Retrospect

### Bewijslast verzamelen
* 08/05 2.1.3 Sprint Review
* 08/05 2.5.2 Retrospect

# 📅 15-04-2024 | Gezamenlijke bespreking en schets

Vandaag zijn we samen begonnen om de instructies van deze leertaak door te lezen, de sprintplanning te bekijken en een User Story uit te kiezen. Wij hebben gekozen voor de volgende user story:

```
Als stichting of bewoner van Amsterdam West wil ik een initiatief kunnen liken.
```

Ook hebben we gezamenlijk een schets gemaakt hoe we data kunnen posten en welke data we nodig hebben in de form. Dit ziet er zo uit:

![IMG_5053](https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/assets/76444716/c9e2af7b-28de-4f74-93e5-49c9a2d45576)

De bedoeling is dat je een like kan geven, en op die manier een initiatief kan upvoten. Justus gaat regelen dat wij een ''likes'' sring krijgen en de endpoint voor de API.

# 📅 15-04-2024 | Toevoegen mogelijkheid tot likes in Directus API

Justus heeft voor ons het field ```likes``` toegevoegd in de API, deze staat bij default op 0 en kunnen wij dus laten veranderen.

![image](https://github.com/itsValyria/user-experience-enhanced-website/assets/76444716/6d1ffb1f-b343-4cb2-9c5d-3239319c37af)

# 📅 15-04-2024 | UML Diagram

Ik heb vandaag het UML diagram gemaakt voor deze opdracht, deze lijkt heel erg op die van de vorige opdracht maar het enige verschil is in dit geval de post route voor de likes, ook wil ik proberen deze sprint de FAQ pagina en wellicht de Contact pagina te maken.

![image](https://github.com/itsValyria/user-experience-enhanced-website/assets/76444716/46a1d8a6-55d9-406b-ab26-24a24951fc20)

# 📅 15-04-2024 | Wireflow

Ik heb vandaag een wireflow gemaakt voor de like interactie die je hebt bij de overzicht pagina met alle initiatieven! ....

![image](https://github.com/itsValyria/user-experience-enhanced-website/assets/76444716/d4d05bf4-d37d-4acc-895f-b1e9abc4b344)

# 📅 16-04-2024 | RTFM by Justus

Ik ben door Justus gewezen op het feit dat ik eigenlijk niet op de meest optimale manier de data fetch uit de API. Hij verwees mij naar de [documentatie](https://docs.directus.io/reference/items.html). Ik heb het nu zo gemaakt dat ik een ```const``` gebruik om een variabele aan te maken voor de ```baseUrl``` zodat mocht de link ooit veranderen, je niet de hele code aan hoeft te passen. Dit ziet er zo uit:

```js
// Definieer de basis-URL voor API-verzoeken
const baseUrl = "https://fdnd-agency.directus.app";

// Haal de gegevens van de FDND Agency API op
const fetchData = async () => {
  const allDataAdvertisements = await fetchFromApi("/items/dh_services");
  return allDataAdvertisements;
};
``` 

# 📅 16-04-2024 | POST methode naar de endpoint

Voorheen hebben we tot nu toe alleen lokaal gepost, maar nu heeft Justus voor ons posten naar de API aan gezet.. zei hij... In ieder geval, dit is mijn code! Ik maak hier een POST die de baseUrl gebruikt en daar het benodigde endpoint achter plakt. 

```js
// Post data naar de API endpoint
      const responseFromAPI = await fetchJson(baseUrl + "/items/dh_services", {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
        },
        body: JSON.stringify(newAdvertisement),
      });

      // Feedback van de API
      console.log("Response from API:", responseFromAPI);

      // Fetch updated data from the API
      allAdvertisementsData = await fetchData();
```

Helaas werkt het nog niet, ik ga morgen met Justus kijken waarom! Het lijkt te gaan om permission issues.

![MicrosoftTeams-image](https://github.com/itsValyria/user-experience-enhanced-website/assets/76444716/202066e6-a24c-4280-ba1e-5fe86bc873f9)

# 📅 16-04-2024 | Like button voor initiatieven

Vandaag heb ik een like button gecode voor elk initiatief op het overzicht, dit is een checkbox met de input op display none. Ik zal dus moeten testen of dit goed genoeg is voor progressive enhancement, maar voor nu werkt het--!

![image](https://github.com/itsValyria/user-experience-enhanced-website/assets/76444716/7ee16d6c-912c-4dce-b647-aac24e7dffa7)

# 📅 17-04-2024 | POST methode naar de endpoint

Jeej! Ik heb vandaag met Justus gezeten en het posten naar de API werkt nu wel. Het lag inderdaad aan rechten, en niet aan de code.

![image](https://github.com/itsValyria/user-experience-enhanced-website/assets/76444716/e9d7abfb-730d-4d09-84d3-987345f1e46b)

![image](https://github.com/itsValyria/user-experience-enhanced-website/assets/76444716/f937e589-11f1-4c33-8971-1b96d24f30b8)

# 📅 17-04-2024 | Posten likes naar Directus

Na veel gezwoeg en gezweet is het me gelukt, je kunt op de pagina liken en ook in directus wordt dit meteen opgeslagen. Ook heb ik het voor elkaar gekregen dat je zonder refresh de like update ziet! Dit heb ik bereikt met client-side javascript:

### Client-side scripting
Deze code voegt een eventlistener toe aan alle like checkboxes van de services. Wanneer de user een checkbox aanvinkt of uitvinkt, wordt de eventlistener geactiveerd. Bij een 'change' dus!

De code haalt het ID van de service op uit de waarde van de checkbox met ```this``` en vindt vervolgens het element dat het aantal likes weergeeft. Als de checkbox is aangevinkt, wordt het aantal likes met ééntje verhoogd, anders wordt het met ééntje verlaagd.

Dan wordt er een POST request naar de server gestuurd om de like bij te werken in de Directus API. Als succesvol is, wordt er niets gedaan. Als het om wat voor reden fout gaat, word er een foutmelding in de console weergegeven. Lekker handig voor het troubleshooten.

```js
// Voor elke checkbox, add eventListener change, en als hij gechanged is...
  likeCheckboxes.forEach(function(checkbox) {
    checkbox.addEventListener('change', async function() {
      const serviceId = this.value;
      const likeCount = this.parentElement.querySelector('span');

      // Als de checkbox checked is, up de like count, anders eentje eraf halen!
      if (this.checked) {
        likeCount.textContent = parseInt(likeCount.textContent) + 1;
      } else {
        likeCount.textContent = parseInt(likeCount.textContent) - 1;
      }

      // Update de Like count in de Directus API
      try {
        const response = await fetch('/like', {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json'
          },
          body: JSON.stringify({ like_id: serviceId })
        });
        if (!response.ok) {
          throw new Error('Failed to update likes count in Directus API');
        }
      } catch (error) {
        console.error('Error updating likes count:', error);
        // Hier kun je de user een error message geven.
      }
```

### Server-side scripting
Deze code verwerkt de POST request als een gebruiker een service liked. Het verhoogt het aantal likes voor de specifieke service, werkt dit bij in de Directus API via een PATCH request en geeft eventuele fouten terug. Als de service niet wordt gevonden, wordt er ook een fout teruggestuurd in de console!! :D

```js
// POST-route voor het liken van een service
  app.post("/like", async function (request, response) {
    const { like_id } = request.body;
    console.log("Like verzoek voor service met ID:", like_id);
    const service = allAdvertisementsData.find(
      (service) => service.id === parseInt(like_id)
    );
    if (service) {
      // Up het aantal likes voor de service
      service.likes = (service.likes || 0) + 1;
      // Update het aantal likes in de Directus API
      try {
        await fetchJson(baseUrl + `/items/dh_services/${like_id}`, {
          method: "PATCH",
          headers: {
            "Content-Type": "application/json",
          },
          body: JSON.stringify({ likes: service.likes }),
        });
      } catch (error) {
        console.error(
          "Fout bij het patchen van het aantal likes in de Directus API:",
          error
        );
        // Hier kun je een fout behandelen voor de user.
      }
      //Laat het weten als het liken succesvol is.
      console.log("Aantal likes bijgewerkt voor service:", service); // Log het bijgewerkte service object
    } else {
      // Laat het weten als de service niet gevonden is.
      console.log("Service niet gevonden voor ID:", like_id);
      response.status(404).send("Service niet gevonden");
    }
  });
```

# 📅 17-04-2024 | Testen Cumulative Layout Shift

Vandaag hadden wij een talk over cumulative lay-out shifting en hoe je dit kunt voorkomen, toevallig had ik hier zelf al over geleerd in de deeltaak [Break the Web](https://github.com/itsValyria/break-the-web). 

Nou geef ik eigenlijk altijd al een height en meestal ook een width mee aan mijn images, dus ik hoefde niet veel aan te passen om een perfecte CLS score te krijgen. Winnen! Echter kwam ik er wel achter dat mijn website heel slecht scored op Largest Contentful Paint, en dit komt voornamelijk door de hero op de landing page. Gelukkig krijgen we later deze sprint uitleg over LCP van Krijn, zodat ik dit ook op kan lossen.

![image](https://github.com/itsValyria/user-experience-enhanced-website/assets/76444716/10ab90a4-fcce-4bb9-8453-6cbc209dfceb)

# 📅 19-04-2024 | Schetsen FAQ Page

Ik heb vandaag de FAQ page geschetst, deze is eigenlijk super simpel maar vond het toch fijn om hem even te schetsen. In mijn hoofd heb ik de breakdown ook al helemaal, het worden ```detail``` elements, met daarin dus de info die je uit kan klappen. Ook stuur ik voor overige vragen door naar de contact pagina.

![Untitled_Artwork](https://github.com/itsValyria/user-experience-enhanced-website/assets/76444716/135c7ef6-d738-4b1a-9d03-e2ddb882b0bb)

# 📅 19-04-2024 | Schetsen Contact Page

Ook heb ik de contact pagina geschetst, die is ook heel simpel. Een image met een stukje text en een mini form ernaast met naam, e-mail en bericht. Dit is niet bedoeld on initiatieven aan te melden maar om overige vragen te stellen.
De locatie en contant pin onder, worden 't zelfde principe als de blokjes die ik heb op de initiatief detail page, dus die ken ik al. 

![Untitled_Artwork 2](https://github.com/itsValyria/user-experience-enhanced-website/assets/76444716/6d640306-e1bd-4c66-b232-81dea0e8a6ee)

# 📅 19-04-2024 | Refactor server.js

Vandaag heb ik naar aanleiding van Koop mijn server.js nog maar eens gerefactored. De belangrijkste feedback die ik kreeg was dat de ```async``` niet echt nodig was, dus deze heb ik eruit gehaald. Ook zei koop dat ik best veel aan de boilerplate heb veranderd, dat viel eigenlijk reuze mee, ik heb alleen flink wat comments weggehaald in de tussentijd.

### Refactor

* Weer elke line/stuk code uitgelegd met comments
* De async weggehaald
* De volgorde van de code een beetje aangepast.

### Klein voorbeeld:

```js
// Importeer het npm pakket express uit de node_modules map
import express from 'express'

// Importeer de zelfgemaakte functie fetchJson uit de ./helpers map
import fetchJson from './helpers/fetch-json.js'

// Importeer slugify voor leesbare URLs met slug
import slugify from "slugify";

// Declare de base URL van de directus API
const baseUrl = "https://fdnd-agency.directus.app";

// Maak een nieuwe express app aan
const app = express()
app.use(express.json());
app.use(express.urlencoded({ extended: true }));

// Stel ejs in als template engine
app.set('view engine', 'ejs')

// Stel de map met ejs templates in
app.set('views', './views')

// Gebruik de map 'public' voor statische resources, zoals stylesheets, afbeeldingen en client-side JavaScript
app.use(express.static('public'))
........
```

# 📅 22-04-2024 | Bouwen FAQ Page

Vandaag heb ik de FAQ pagina gebouwd. Ik heb voor het bouwen gebruik gemaakt van de ```<details>``` tag. 

### Voorbeeldcode

```html
    <details>
        <summary class="faq__question">Wat is WestConnect?</summary>
        <p class="faq__answer">WestConnect is een initiatief om mensen in de buurt met elkaar te verbinden. Het stelt gebruikers in staat om initiatieven te delen en elkaar te helpen.</p>
    </details>
```

### Eindresultaat
<img width="1400" alt="image" src="https://github.com/itsValyria/user-experience-enhanced-website/assets/76444716/f8e3f339-06e3-4db0-8439-c0998c29f076">

# 📅 22-04-2024 | Preceived Performance

Vandaag hadden wij een talk van Koop over preceived performance. Wij hebben hier een link naar een [checklist](https://www.smashingmagazine.com/2021/01/front-end-performance-2021-free-pdf-checklist/) gekregen waar wij een paar items van kunnen toepassen in onze leertaak. Ik heb hier een paar van uitgekozen.

### 22. Do we use responsive images for background images?

JAAZEKURR! De foto op mijn landing page is namelijk een background-image. 

```
  background-image: url("/assets/background.webp");
  background-image: image-set(
    url("/assets/background.webp") format("webp"),
    url("/assets/background.jpg") format("jpeg")
  );
```

Dit stukje code vertelt de browser dat de achtergrondafbeelding zowel in WebP als in JPEG-formaat beschikbaar is. Zo kan de browser het juiste formaat kiezen afhankelijk van wat het ondersteunt :P Dus, als de browser WebP ondersteunt, gebruikt hij dat, anders valt hij terug op het goede oude JPEG.

### 23. Do We Use WebP/AVIF?

De foto op de landing pace is een probleem voor mijn LCP score, daarom moet ik gaan kijken om deze te compressen. Ik heb hem omgezet naar webp en gecompressed.

**Before:** <br>
<img width="1822" alt="Screenshot 2024-04-22 at 11 27 48" src="https://github.com/itsValyria/user-experience-enhanced-website/assets/76444716/e9b2e679-d2eb-4642-b012-b575bda067a5">

**After:** <br>
<img width="1822" alt="Screenshot 2024-04-22 at 11 23 13" src="https://github.com/itsValyria/user-experience-enhanced-website/assets/76444716/31abde39-c99a-403f-8cca-d6de99e1f128">

### 46. Lazy load expensive components with IntersectionObserver and priority hints

Ik heb op de foto's/iframes die buiten beeld staan lazy loading toegepast!

```html
<img loading="lazy" src="/assets/neighbourhood.svg" alt="Illustration of 3 houses next to each other">
```

### 60. Do you prevent layout shifts and repaints?

Door width's en heights mee te geven aan mijn images/video's/svg's is er op mijn website niet tot weinig sprake van Layout Shifts, yay!

<img width="560" alt="Screenshot 2024-04-22 at 11 03 19" src="https://github.com/itsValyria/user-experience-enhanced-website/assets/76444716/7f758f88-ee6f-4522-a031-d560e82a11b9">

### 76. Have you tested the impact on accessibility?

De impact op toegankelijkheid heb ik nóg niet getest, maar dit staat wel op de planning. Nu wachten op Eef uit de toekomst!

[ EEF UIT DE TOEKOMST PLAKT HIER EEN LINK ]

# 📅 25-04-2024 | Partials + Content Landing Page

Ik heb vandaag meer content toegevoegd aan de landing page, namelijk de 3 meest gelikede initiatieven (populairst) en de 3 nieuwste initiatieven. Deze stukjes hebben elk een eigen partial gekregen. Zo blijft de index pagina overzichtelijk.

### Nieuwste initiatieven
```ejs
<% 
      // Sorter services op ID van hoog naar laag, en pak alleen de eerste 3
      services.sort((a, b) => b.id - a.id).slice(0, 3).forEach((service) => { 
%>
```

### Populairste initiatieven
```ejs
<% 
      // Sort services based op likes, aflopend, en pak alleen de eerste 3
      services.sort((a, b) => b.likes - a.likes).slice(0, 3).forEach((service) => 
%>
```

### Imoporteren partials

```html
    <!-- Hier worden de 3 handpicked initiatieven geinclude -->
    <%- include('./partials/handpicked-services') %>

    <!-- Hier worden de 3 populairste initiatieven geinclude -->
    <%- include('./partials/popular-services') %>

    <!-- Hier worden de 3 nieuwste initiatieven geinclude -->
    <%- include('./partials/newest-services') %>
```

# 📅 25-04-2024 | Error State

Als er nu iets fout gaat bij het liken van een initiatief, krijg je een foutmelding! Jeej!

Eerst krijg je een pop-up: <br>
![image](https://github.com/itsValyria/user-experience-enhanced-website/assets/76444716/fa7710b2-5989-4a06-a0ef-1f95ff38b764)

En daarna krijg je duidelijk te zien dat het niet gelukt is, door het gebroken hartje. <br>
![image](https://github.com/itsValyria/user-experience-enhanced-website/assets/76444716/7d196ea3-20b2-4285-8e02-38c97d7ebade)

# 📅 XX-04-2024 | Loading State

Ik heb een loading state toegevoegd, dit kan je goed zien bij de initiatieven overzicht pagina. Het is gewoon een div die inlaadt, en weggehaald wordt als het ingeladen is met een beetje javascript magie. Als JS is uitgeschakelt, zal de spinner ook niet ingeladen worden. Anders zou hij voor altijd blijven spinnen... word 'ie duizelig van.

![image](https://github.com/itsValyria/user-experience-enhanced-website/assets/76444716/5bda7788-f968-4cd5-b2ed-ab8ee9aa6bf3)

```html
<div class="loading"></div>
```

```js
  // Laat het laad element zien als JavaScript het doet
  loadingElements.forEach(function (loadingElement) {
    loadingElement.style.display = "block";
  });

  // Haal het laad element weg wanneer de DOM content geladen is
  loadingElements.forEach(function (loadingElement) {
    loadingElement.style.display = "none";
  });
```

# 📅 25-04-2024 | Progressive Enhancement

Ik heb naar een aantal dingen gekeken om te kijken of mijn site voldoet aan progressive enhancement.

### Een website met lagen
Ik heb mijn website kort getest, een uitgebreide test volgt later. Dit zijn in ieder geval al punten die ik heb gevonden:

* De navigatie werkt zonder Javascript. (Puur CSS!)
* Het formulier van het POSTen van een initiatief werkt zonder JavaScript. (Server-side JS)
* Het liken van een service werkt NIET met JavaScript, maar deze knoppen worden weggehaald als JavaScript niet werkt. (```addEventListener 'DOMContentLoaded'```)
* Zonder CSS word de navigatie in een lijstje onder elkaar gezet op mobiel. (Geen display nones op de navigatie)
* Zonder CSS werkt de like button nog, MAAR dan moet JavaScript wel werken. (Geen display nones op de checkbox)

### Progressive Image Loading
Tja, ik wilde gebruik maken van progressive loading op de images op mijn site, maar ik ben er toch achter gekomen dat ik eigenlijk voornamelijk SVG's gebruik, en die zijn al heel klein. Ik heb mijn background image op de landing page al gecompressed, dit heeft de score van de site al flink omhoog gehaald.

### Lazy Loading
Ik heb lazy loading toegepast op een paar images, echter zijn dit SVG's dus vraag ik mij af of dit een groot verschil maakt. De SVG's zijn namelijk heel klein van formaat in vergelijking met echte foto's.

### UI States
Voor de UI states in mijn form gebruik ik enkel CSS voor de feedback, zo ben je niet afhankelijk van client-side JavaScript. Mocht je JavaScript dus uit staan, dan krijg je alsnog feedback.

# 📅 06-05-2024 | Integreren

Ik heb vandaag door middel van render.com mijn website live gezet. Jeej! Bekijk de site [hier](https://user-experience-enhanced-website-iwna.onrender.com)!

![image](https://github.com/itsValyria/user-experience-enhanced-website/assets/76444716/6d41ba74-71ce-4891-8887-d3b2b49f47ac)

# 📅 XX-05-2024 | Testen Performance

Ik heb vandaaag de performance van mijn website getest, dit heb ik gedaan met de Lighthouse Performance audit.

# 📅 XX-05-2024 | Testen Browsers

Ik heb vandaag mijn website met verschillende browsers getest, namelijk:
* Chrome
* Firefox
* Safari
* Edge

### Chrome

### Firefox

### Safari

### Edge

# 📅 XX-05-2024 | Testen Devices

Vandaag heb ik mijn website ook op verschillende devices getest, namelijk:

* PC (Windows)
* Laptop (Mac)
* iPad (iOS)
* iPhone (iOS)
* Google Pixel (Android)

### PC (Windows)

### Laptop (Mac)

### iPad (iOS)

### iPhone (iOS)

### Google Pixel (Android)

# 📅 XX-05-2024 | Testen Toegankelijkheid

Ik heb vandaag een toegankelijkheiddstest gedaan op mijn website, namelijk door een Lighthouse Accessibility audit maar ook een tab test.

### Lighthouse

### Tab Test

# 📅 XX-05-2024 | Testen Usability

Tot slot heb ik de usability van mijn website getest, dit houdt in hoe gebruikersvriendelijk de website is.

# 📅 08-05-2024 | Sprint Review
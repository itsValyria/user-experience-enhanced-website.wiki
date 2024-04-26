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

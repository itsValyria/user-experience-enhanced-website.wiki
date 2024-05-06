# 📅 17-04-2024 | Testen Cumulative Layout Shift

Vandaag hadden wij een talk over cumulative lay-out shifting en hoe je dit kunt voorkomen, toevallig had ik hier zelf al over geleerd in de deeltaak [Break the Web](https://github.com/itsValyria/break-the-web). 

Nou geef ik eigenlijk altijd al een height en meestal ook een width mee aan mijn images, dus ik hoefde niet veel aan te passen om een perfecte CLS score te krijgen. Winnen! Echter kwam ik er wel achter dat mijn website heel slecht scored op Largest Contentful Paint, en dit komt voornamelijk door de hero op de landing page. Gelukkig krijgen we later deze sprint uitleg over LCP van Krijn, zodat ik dit ook op kan lossen.

![image](https://github.com/itsValyria/user-experience-enhanced-website/assets/76444716/10ab90a4-fcce-4bb9-8453-6cbc209dfceb)

# 📅 06-05-2024 | Testen Performance

Ik heb vandaaag de performance van mijn website getest, dit heb ik gedaan met de Lighthouse Performance audit.

### Lighthouse Audit
Uit de Lighthouse performance test kwam wat ik eigenlijk al van te voren had voorzien, LCP is nog steeds een probleem maar niet meer zo veel als voorheen. Ik ben namelijk toch van een score in de 70 naar een 95 gekomen! 

### Wat kan ik nog verbeteren?
Ik heb eigenlijk twee opties om de LCP score nog meer te verbeteren, en dat is om de css background image nog beter te compressen, of deze code op een andere manier op te zetten. Ik kan nu namelijk geen gebruik maken van progressive image loading d.m.v. het ```<picture>``` element, omdat dit een CSS background is. Wellicht is dit interessant voor de volgende sprint.

![image](https://github.com/itsValyria/user-experience-enhanced-website/assets/76444716/0e28fae3-d92f-44fe-9e42-2b9a85080227)


# 📅 06-05-2024 | Testen Browsers

Ik heb vandaag mijn website met verschillende browsers getest, namelijk:
* Chrome
* Firefox
* Safari
* Edge

### Chrome
Chrome is de browser die ik zelf ook altijd gebruik. Dat betekent dat eigenlijk op dit moment alles werkt zoals het zou moeten horen bij het gebruik van Chrome, omdat ik dit zelf altijd gebruik om te testen.

### Firefox
Op Firefox heb ik wel een paar dingen gevonden, links zie je Chrome en rechts Firefox.

Het lijkt erop alsof het font zich net iets anders gedraagt, het ziet er iets scherper uit of zo? Ik heb getest door kleuren aan en uit te zetten in de inspector maar ben nog niet er uit wat het is. <br>
![image](https://github.com/itsValyria/user-experience-enhanced-website/assets/76444716/5702e020-8fd7-4d43-8418-62c5a8ce24b6)

Ook gebeurt er in de aanmeld form in de submit knop wat raars. Er komt namelijk nog een woordje achter te staan. 'Submit' veranderde ineens naar 'Submit Query' en dat is het default gedrag van Firefox. Ik heb dit op kunnen lossen door iets heel simpels in mijn code aan te passen, namelijk een value toevoegen aan mijn input.

```html
<!-- Before -->
<input type="submit" value="Aanmelden">

<!-- After-->
<input type="submit">
```

![image](https://github.com/itsValyria/user-experience-enhanced-website/assets/76444716/02de2b7f-56ea-444e-b983-60a7c534dccb)

### Safari

Safari, tja... Daar gaat iets helemaal niet goed in het formulier. Dit wist ik al van de vorige sprint, maar om eerlijk te zijn heb ik na een paar keer tevergeefs proberen dit op te lossen mijn focus gelegd op de like interactie. Ik heb namelijk al geprobeerd een ```appearance: none``` en ```-webkit-appearance: none``` maar dit veranderde niet veel. Enkel een paar icoontjes die verplaatsten bij de ```<select>``` en de ```<input type="date"```

![image](https://github.com/itsValyria/user-experience-enhanced-website/assets/76444716/4a5328c1-e546-46d4-adcd-68c808962523)

### Edge

Na honderd pop-ups weg te klikken bij het openen van Edge (sorry even shade gooien, #WeHateEdge) kon ik eindelijk testen, en wat bleek? Het enige wat ik kon vinden was hetzelfde als Firefox, de input met type submit. Dit probleem heb ik inmiddels al verholpen, alleen nog niet gepushed dus! ;) Verder deed Edge het prachtig, enkel staat de taal op Nederlands in Edge en op Engels in Chrome, hierdoor stond de datum formatting anders.

![image](https://github.com/itsValyria/user-experience-enhanced-website/assets/76444716/33579e6b-a538-4eb5-a9e6-f98456a7535f)


# 📅 06-05-2024 | Testen Devices

Vandaag heb ik mijn website ook op verschillende devices getest, namelijk:

* PC (Windows)
* Laptop (Mac)
* iPad (iOS)
* iPhone (iOS)
* Google Pixel (Android)

### PC (Windows)

Yeppers, ik heb mijn website getest op mijn PC, daar werk ik natuurlijk het meeste op. Alles werkt hier dan ook naar behoren, geen bijzonderheden.

### Laptop (Mac)

Op school werk ik het meest op mijn laptop, dat is een MacBook. Daarom werkt alles op deze mac ook naar behoren. Saai hé?

### iPad (iOS)

Hahah ja, hier word het interessant! Op mijn iPhone is al bekend dat de formulier styling niet goed werkt, maar óók niet de form placement. Wat interessant is op mijn iPad, is dat de form styling voor ```type="date"```, ```type="time"``` en ```<select>``` inderdaad niet goed pakt, maar de placement WEL! Alles is netjes aligned.

![image](https://github.com/itsValyria/user-experience-enhanced-website/assets/76444716/3e9b9fdc-2964-40d2-add3-515c461c34f6)

Echter is er wel nog een ander ding, dikgedrukte tekst vertoont zich compleet anders dan zou moeten. Té dik. Ik weet nog niet precies hoe dit komt, ik denk dat het te maken heeft met iets van de rendering engine van Safari. Even met de docenten overleggen! 

![image](https://github.com/itsValyria/user-experience-enhanced-website/assets/76444716/fd7f0cf8-dc7d-47df-b8cc-0c2e819531ec)

### iPhone (iOS)

Op mijn iPhone waren er al een aantal bekende problemen die we eerder al tegen zijn gekomen, namelijk de dikke tekst, de form placement en de form styling. Dit ziet er zo uit:

![image](https://github.com/itsValyria/user-experience-enhanced-website/assets/76444716/7d0ceb08-2b86-43b7-a5bc-6fca06323198 | width=400)

Verder werkt alles op mijn iPhone na behoren, ik blijf alleen maar stoeien met dit formulier op iOS/Safari, en het is me nog niet gelukt het op te lossen.

### Google Pixel (Android)

Ik heb even de telefoon van mijn vriend gestolen zodat ik ook met een Android telefoon kon testen, want ik ben een Apple girly since all time baby! Oke, ook op zijn telefoon werkt de site naar behoren, behalve de form. De positioning is goed, maar de kleuren net niet helemaal. Ook lijkt de ```<select>``` net een andere breedte/hoogte te hebben, of verbeeld ik me dit? Anyhow: bekend probleem dus.

![image](https://github.com/itsValyria/user-experience-enhanced-website/assets/76444716/3489a52e-2b75-4ba5-8bb0-a5617d99145f)

# 📅 XX-05-2024 | Testen Toegankelijkheid

Ik heb vandaag een toegankelijkheiddstest gedaan op mijn website, namelijk door een Lighthouse Accessibility audit maar ook een tab test.

### Lighthouse

Voordat ik begin, weet ik al dat mijn groene kleur in de huisstijl net niet AA goedgekeurd is. Hiervoor maak ik al sinds sprint 4(?) gebruik van een ```prefers-contrast``` media query. 

**Home page:** <br>
![image](https://github.com/itsValyria/user-experience-enhanced-website/assets/76444716/ef3c9c9c-fd6c-4322-a874-26393ccdbf83)

**Home page:** <br>
![image](https://github.com/itsValyria/user-experience-enhanced-website/assets/76444716/97f6b6bc-b51a-40a9-a1ea-af257d7fd260)

**Formulier:** <br>
![image](https://github.com/itsValyria/user-experience-enhanced-website/assets/76444716/e90b1823-2f00-45b4-a824-5eb88777e405)

### Hoe verbeter ik dit?
* De groene kleur word veranderd naar een AA-kleur met de ```prefers-contrast: more``` media query.
* Ik moet een alt toevoegen voor alle images uit de API: wat is hier een goeie manier voor? Of toch aria-hidden?
* Het formulier mist nog wat labels, ik moet deze HTML verbeteren.

### Tab Test

Met de tab test glide je mooi over de hele pagina, alle links kom je langs, en ook scrollt de pagina smooth mee naar beneden. Prachtig! 

# 📅 06-05-2024 | Testen Usability

Tot slot heb ik de usability van mijn website getest, dit houdt in hoe gebruikersvriendelijk de website is. Ik heb dit gedaan door mijn vriend te vragen de website te gebruiken.

Er was eigenlijk maar één groot punt, wat ik nog niet eerder had gezien, en dat was dat het kruisje van de mobiele navigation verdwijnt als je scrollt, oeps! Het hele uitgeklapte menu blijft dus staan, behalve het kruisje. Ik heb dit op kunnen lossen door een simpele property aan te passen, namelijk position ```fixed``` i.p.v. ```absolute```

```css
.menu__btn {
  display: flex;
  position: fixed; /* was absolute before */
  align-items: center;
  top: 20px;
  left: 20px;
  /* ..... */
}
```
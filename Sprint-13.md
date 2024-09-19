## Repositories
* https://github.com/Remy2072/your-tribe-for-life-profile-card
* https://github.com/DamianR2004/your-tribe-for-life-squad-page

## Week 1

### Leervragen
1. Hoe combineer ik gegevens uit een CMS met een framework?
2. Hoe richt je een project in met een framework?
3. Hoe bepaal je welke frameworks en tools het beste zijn voor elk project?
4. Wat is de beste manier om mijn learning journal bij te houden en in te richten?

### Hoe werkt de basis installatie van een svelte kit
Stappen plan
1. Installeer node
1. Creëer een node projet ‘npm create svelte@latest my-svelte-app'
1. Kies een project template
1. Type npm install 
1. Run je programma met 'npm run dev -- --open'


### Wat is svelte en wat is svelte kit
Svelte is een JavaScript-framework dat je helpt om websites te bouwen, maar dan zonder gedoe. In plaats van een zware bibliotheek die alles tijdens runtime doet, zet Svelte je code om naar supersnelle, compacte JavaScript die direct draait in de browser. Het is dus sneller en lichter.

SvelteKit is de toolkit die je nodig hebt om volledige apps te bouwen met Svelte. Het regelt dingen zoals routing, server-side rendering (SSR), API's en meer, zodat je snel en makkelijk een complete app in elkaar kunt zetten.


### Wat zijn de voordelen aan svelte over react
1. Geen runtime overhead: Svelte compileert je code naar pure JavaScript, waardoor je geen extra runtime nodig hebt.
1. Snellere prestaties: Doordat er minder runtime-code is, draaien Svelte-apps vaak sneller en zijn ze kleiner in bestandsgrootte.
1. Minder boilerplate: Svelte’s syntax is eenvoudiger en vereist minder code om dezelfde dingen te doen als in React.
1. Eenvoudigere reactiviteit: Reactieve updates zijn ingebouwd zonder complexe state management-systemen.

### Svelte project opzetten voor de squadpage
Met behulp van de bovenstaande instructiegids heb ik een Svelte-project voor het team opgezet. Daarnaast heb ik ervoor gezorgd dat de database van Directus is gekoppeld aan ons Svelte-project. Dit heb ik gerealiseerd door een fetch-json.js bestand in de lib-map te plaatsen, waarin ik ervoor zorg dat de gegevens correct worden ingeladen. Verder heb ik een +page.server.js bestand gemaakt waarin de API-link is opgenomen en waarin de personen worden gerenderd.

## Week 2

## week 3

### Hoe lever je een project op?
Refactored Code: gestructureerde code (conventies), semantiek, geen commented code, geen console.log(), goede tabs.
 
Readme.md: Kenmerken, live link, screenshot(s?), Instructies (uitleg over het gebruik), Installatiehandleiding, CMS Uitleg, Huisstijl (of waar die te vinden is), bijdragen? (hints voor volgene dev-teams), gebruikte bronnen, badges met gebruikte technologie,
 
Live zetten: Github pages, Vercel, Netlify, on render
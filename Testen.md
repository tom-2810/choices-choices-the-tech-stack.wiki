# User eXperience (UX)

⭐⭐⭐⭐

Gebruikerservaring (UX) in tech stacks en websites is essentieel, omdat het bepaalt hoe gebruikers ermee omgaan en hoe tevreden ze zijn met de ervaring. Een goede UX is gebruiksvriendelijk, efficiënt en visueel aantrekkelijk. Daarnaast hangt de User Experience erg af van de performance van de website en toegankelijkheid, wat vaak neerkomt op semantic.

De users zullen interne gebruikers van Vervoerregio Amsterdam zijn, wat de omstandigheden enigszins voorspelbaar maakt. Namelijk relatief snelle apparaten (Surface Studio laptops) en aangezien deze gebruikers hun Toolgankelijk tool kennen, weten ze wat ze qua UI kunnen verwachten.

## Audit

![image](https://github.com/tom-2810/choices-choices-the-tech-stack/assets/112861614/ec1ccbb3-d38f-4a38-888d-e2680f9f3687)

En ook zonder JavaScript krijg ik alle partners te zien. Ik had alleen wel problemen met het navigeren. Wanneer ik op de error pagina terecht kwam, kon ik niet meer terug navigeren naar de root. De url veranderde wel, maar de content `{children}` niet. Dit heb ik proberen op te lossen door bij de error pagina een `<button>` te gebruiken i.p.v. een `<Link>`. Maar dit zorgt er dan weer voor dat deze niet te gebruiken is wanneer JavaScript uitstaat, omdat dit client-side alleen werkt. Zie `'use client'`

```js
'use client'

import { useRouter } from 'next/navigation'

const router = useRouter()
  function refresh() {
    router.push('/')
    router.refresh()
}

<button onClick={refresh}>Terug naar home</button>
```

Voor de rest kan ik gewoon door de interactieve elementen tabben met mijn keyboard, dankzij `<Link>` -> `<a>`.

![image](https://github.com/tom-2810/choices-choices-the-tech-stack/assets/112861614/7b56251e-8b85-43c2-9c11-c1522668d1d6)


# Developer eXperience (DX)

Developer experience (DX) in tech stacks en websites verwijst naar de manier waarop ontwikkelaars werken met de tools en technologieën (tech-stack) die ze gebruiken om software te ontwikkelen. Een goede DX is essentieel voor het creëren van hoogwaardige software en het verbeteren van de productiviteit van ontwikkelaars.

## Next.js

⭐⭐

Next.js verkondigt zichzelf als "The React Framework for the Web". React is nog altijd het meest gebruikte Framework ter wereld en met een grote library is het erg aantrekkelijk om deze tool in te zetten als site-generator. Verder heeft zowel Next.js als React een enorme community en uitgebreide documentatie. Maar nu ik heb kunnen proeven van SvelteKit en Next.js vindt ik Next.js totaal niet fijn werken. Om dit toe te lichten wil ik graag vertellen wat ik wél fijn vind aan SvelteKit:
* Scoped styling
* Compiler
* Standaard HTML
* JavaScript tussen de HTML

Next.js heeft net zoals SvelteKit ook file-system based routing, wat ik erg fijn vind werken. Het maakt de router visueel en met dynamische oplossingen kan je eenvoudig een overzicht met detail pagina's maken.

Een nadeel aan een grote community rondom Next.js en daarmee React is dat je vaak onhandige oplossingen tegen kan komen. Daardoor vond ik het lastig om telkens de bronnen te filteren, welke wél of niet betrouwbaar zijn. Daarnaast brengt Next.js regelmatig nieuwe versies uit, wat op zichzelf goed is, maar daardoor worden veel bronnen ineens "deprecated"... Ook de manier waarop ik styling aanbreng spreekt mij nou niet bepaalt aan:

```js
import styles from "./partners.module.css"

<li className={styles.website}>
```
En al zit het in een apart module bestandje, moet je toch de scope meegeven `.partners`.
```css
.partners li {
    display: flex;
}
```
Je kan ook alles in een global gooien, maar dat vind ik erg onoverzichtelijk.
Hieraan kan ik merken dat Next.js erg draait om componenten en dus ook UI componenten. Onderdelen die je telkens hergebruikt en eigenlijk amper specifieke styling aanbrengt. Vandaar dat ze Tailwind meeleveren, maar ook dat maakt de code niet aantrekkelijker (misschien wel leesbaarder):

```js
export default function Page() {
  return <h1 className="text-3xl font-bold underline">Hello, Next.js!</h1>
}
```

## Prepr

⭐⭐⭐⭐⭐

Het aanmaken van entities gaat erg makkelijk en Prepr heeft overal wel een soort AI docent die alles aan de hand van een voorbeeld je iets uitlegt.

![image](https://github.com/tom-2810/choices-choices-the-tech-stack/assets/112861614/8be7a3ce-0c61-450f-99f2-45f3568db481)

Bekijk deze uitleg maar eens: [How to create a content item in Prepr](https://www.youtube.com/watch?v=tu8s_vS_aXI)

# Content management eXperience (CX)

⭐⭐⭐⭐

Contentmanagementervaring (CMX) is essentieel voor de productiviteit en kwaliteit van contentbeheerders. Een goede CMX maakt het eenvoudig voor contentbeheerders om de tools en technologieën die ze gebruiken te leren, gebruiken en onderhouden. Voor zowel de developer als de content beheerders moet het CMS handig in gebruik zijn en dus eigenlijk twee kanten hebben. Namelijk veel mogelijkheden om data in te delen én een duidelijke UI waarmee content beheerders hun content kunnen opstellen.

Zoals ik hierboven al aangaf heeft Prepr veel tutorials en deze zijn te vinden op hun YouTube kanaal https://www.youtube.com/@preprcms . Voor de content beheerders is zoals de naam al doet vermoeden het beheren van de content hun grootste zorg. Daar hoort geen code bij. Prepr maakt de CX eenvoudig en biedt meerdere talen aan, waaronder Nederlands! 🎊🧀 Voor mijn opdrachtgevers is het al voldoende om een nieuwe partner toe te kunnen voegen wat erg eenvoudig is:

1. Rechtboven "item toevoegen"

![image](https://github.com/tom-2810/choices-choices-the-tech-stack/assets/112861614/45dfc41d-d99e-46e7-bea3-1018748a8379)

2. Selecteer "Partner"

![image](https://github.com/tom-2810/choices-choices-the-tech-stack/assets/112861614/3195624c-c3e9-4055-b1b8-9b227360b0fd)

3. Vul alle velden in (ik kan als developer ook nog beschrijvingen per field meegeven)

![image](https://github.com/tom-2810/choices-choices-the-tech-stack/assets/112861614/924337d6-4fae-4580-9f3e-c52849ea4b5e)

4. Verander de stage naar Done als je deze meteen wilt publishen en klik op "Opslaan en sluiten"

![image](https://github.com/tom-2810/choices-choices-the-tech-stack/assets/112861614/e34bead6-d38b-4e63-9b55-bb6857d44c1b)


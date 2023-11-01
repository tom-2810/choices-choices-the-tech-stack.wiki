# User eXperience (UX)

Gebruikerservaring (UX) in tech stacks en websites is essentieel, omdat het bepaalt hoe gebruikers ermee omgaan en hoe tevreden ze zijn met de ervaring. Een goede UX is gebruiksvriendelijk, efficiënt en visueel aantrekkelijk. Daarnaast hangt de User Experience erg af van de performance van de website en toegankelijkheid, wat vaak neerkomt op semantic.

De users zullen interne gebruikers van Vervoerregio Amsterdam zijn, wat de omstandigheden enigszins voorspelbaar maakt. Namelijk relatief snelle apparaten (Surface Studio laptops) en aangezien deze gebruikers hun Toolgankelijk tool kennen, weten ze wat ze qua UI kunnen verwachten.

## Lighthouse audit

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

# Content management eXperience (CX)

Contentmanagementervaring (CMX) is essentieel voor de productiviteit en kwaliteit van contentbeheerders. Een goede CMX maakt het eenvoudig voor contentbeheerders om de tools en technologieën die ze gebruiken te leren, gebruiken en onderhouden. Voor zowel de developer als de content beheerders moet het CMS handig in gebruik zijn en dus eigenlijk twee kanten hebben. Namelijk veel mogelijkheden om data in te delen én een duidelijke UI waarmee content beheerders hun content kunnen opstellen.
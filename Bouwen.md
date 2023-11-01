# Next.js

## Routing

De routing is een file-system based router, wat betekent dat de indeling van je mappen en bestanden ook meteen de routing vertegenwoordigd. Zo heb ik een root-route aangemaakt in de `app` directory en een `layout.tsx`. Deze worden standaard geladen en de layout vangt alle children routes af. Ook kan ik deze layouts nesten, maar normaal gesproken heb je één layout waarin je de `<nav>` en `{children}` (content) hebt.

De html en functionaliteit van ieder onderdeel maak ik in een React component. Dat betekent dat eigenlijk alles in een JavaScript function staat. Zoals de navbar in mijn project:

```js
import Link from "next/link";

export function Navigation() {
    return (
        <nav>
            <Link href="/"><img src="../vervoerregio_amsterdam_logo.svg" alt="" /></Link>
        </nav>
    )
}
```

Misschien zie je ook al meteen dat Next een alternatief heeft op `<a>`-elementen, namelijk een `<Link>`-element. Dit element maakt prefetching mogelijk, waardoor deze links achter `<Link href="">` direct laden. Tijdens het builden verandert Next deze gewoon naar een regulier `<a>`-element. 

## Fetching

Om de partners op te halen gebruik ik Prepr CMS, daar straks meer over. Om de data op te halen gebruik ik de Apollo Client, deze vereenvoudigd de API call en houdt de code netjes. Aan de hand van een Prepr x Next.js tutorial gemaakt door Prepr heb ik een service `apollo-client.js` en een `get-partners.js` query aangemaakt. Aangezien ik op de overzichtspagina alle partners wil tonen, roep ik deze apollo client daarop aan:

```js
import client from "./services/apollo-client";
import { GetPartners } from "./queries/get-partners";

const { data } = await client.query({
  query: GetPartners,
  fetchPolicy: "no-cache",
});

const partners = data.Partners.items;
```

En ik gebruik mijn `<PartnerCard>` component om de code netjes te houden.

```js
<ul>
  {partners.map((partner: any) => (
    <PartnerCard key={partner._slug} partner={partner} />
  ))}
</ul>
```

# Prepr

Hierboven had ik het al even over Prepr. Na een aantal CMSen uitgeprobeerd te hebben en telkens tegen een self-hosting of paywall te stuiten kwam ik Prepr tegen. Het is een Nederlands bedrijf. 
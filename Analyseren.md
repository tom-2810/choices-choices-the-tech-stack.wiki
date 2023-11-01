# Choices

Voor deze leertaak kies ik een andere tech-stack voor het ontwerpen en bouwen van een (deel van de) website voor een opdrachtgever. Ik zie deze opdracht als een kans om tools te ontdekken die ik vaak om me heen hoor, maar zelf nog nooit naar heb gekeken. Hierdoor hoop ik beter te begrijpen waarom deze tools binnen onze opleiding over het algemeen als negatief worden gezien.
Epic: 
https://github.com/users/WesleySchorel/projects/8?pane=issue&itemId=39953859

## Framework

Als framework heb ik het dan natuurlijk over _tromgeroffel..._ **REACT**. Ik ga hier gebruik van maken met Next.js. Dit is het meest gebruikte javascript framework en geeft daarmee ook veel baankans, maar word het veel ingezet omdat het zo goed is? Of misschien simpelweg omdat: veel gebruikt dus veel gebruikt.

Net zoals SvelteKit kan ik met Next.js 13 door middel van file-based-routing de routing van mijn website maken. En de componenten worden server-side gerenderd, wat goed is voor de performance op het apparaat van de client.

## CMS

Ook heb ik voor een veelgebruikt CMS gekozen die al jaren meegaat. Veel (niet-)developers hebben er weleens mee gewerkt, dus ben ik benieuwd. Het door mij gekozen CMS is: Wordpress.

WordPress maakt zo'n 40% van het populaire web mogelijk en is één van de beste keuzes om websites als een blog, portfolio en forums te maken. Daarnaast is het vaak al bekent bij content beheerders, dan wel eenvoudig te leren, wat een groot voordeel is tegenover bijvoorbeeld Hygraph of Prismic. Verder is WordPress open-source waardoor je het zou kunnen aanpassen om aan specifieke wensen te voldoen. Ik wil daarentegen het standaard WordPress gebruiken, zodat ik WordPress als headless CMS kan toepassen.

Om WordPress te gebruiken als headless CMS, kan ik Local gebruiken. Waarmee ik, zoals de naam al suggereerd, lokaal een WordPress project kan maken. Maar ik wil mijn Next project ook online beschikbaar stellen. Na wat onderzoek te doen heb ik hier een domein naam voor nodig en dan de REST API van WordPress te hosten op een subdomein. Door dan gebruik te maken van de WPGraphQL plugin kan ik een GraphQL query sturen naar mijn API vanuit de front-end (Next.js).

Na veel bronnen te benaderen en te overwegen omtrent WordPress en Next.js heb ik besloten dat WordPress voor mij en deze opdrachtgever voor nu niet de juiste tool is. Zoals ik hierboven al zei, is een lokale versie een manier, maar ik wil dit project online zetten. Daarom moet ik de WordPress site óf maandelijks betalen óf een domein hosten. Dit wilde ik bij Vercel doen, maar daarvoor zijn credit card gegevens benodigd... 

Ik heb mijn aandacht verlegd naar Dato CMS. 
Dato is niet self-hosted, waardoor ik er "gewoon" gebruik van maken tijdens het ontwikkelen en hetzelfde geldt voor de content beheerders. win-win-win. Oftewel goed voor de DX en CM.

Ineens kwam ik bij het opzoeken van Dato CMS een ander CMS tegen. [prepr](https://prepr.io/). Dit blijkt een Nederlands bedrijf te zijn gevestigd in Utrecht en op het eerste gezicht zag deze tool er goed uit. Daarnaast hoef ik deze niet zelf te hosten op een server en hebben ze dus een gratis Community plan. Dit is eigenlijk het complete pakket met REST API en GraphQL. Alleen kan je geen video's uploaden, maar deze gebruikte we toch niet voor de vorige versie van Toolgankelijk. Prepr leidt je in met tutorials en stapjes waarmee je wegwijs word met de UI. Het werkt erg prettig en kennis die ik op heb gedaan met Prismic en Hygraph komen goed van pas, mede dankzij de GraphQL ondersteuning. Eerst kreeg ik het niet voor mekaar om onderliggende partners via een overzicht module/pagina op te halen, maar gelukkig hebben ze templates. Door deze te gebruiken en aan te passen begreep ik al snel beter hoe het koppelen van modules werkt. Namelijk met een Content Reference. Waarschijnlijk is het al duidelijk dat ik tot nu toe erg positief ben over Prepr en verwacht dat de klant (Vervoerregio) dit ook zo zal ervaren (hypothetisch natuurlijk).

## Deployment

Om de mijn project online beschikbaar te stellen voor anderen wil ik Vercel gaan gebruiken. Voorheen heb ik Github pages, Adaptable en Netlify gebruikt, dus Vercel zou weer een nieuwe tool zijn. Aangezien Next.js door het team van Vercel wordt onderhouden, verwacht ik een goede integratie.

## Bronnen en tutorials

De volgende belangrijke bronnen heb ik tot nu toe bekeken.

* https://nextjs.org/
* https://wordpress.com/nl/
* https://docs.prepr.io/connecting-front-end-apps/next-quick-start-guide
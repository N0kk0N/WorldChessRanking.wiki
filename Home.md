## Proces
Het proces begon bij het zoeken van een geschikte API die mij genoeg aansprak om mee aan de slag te gaan. Al snel kwam ik uit bij de officiële API van Chess.com. Het aan de praat krijgen van de API was vrij eenvoudig, het zijn namelijk open endpoints dus ik had geen api key nodig om er mee te werken. Het proces zal ik nu beschrijven aan de hand van verschillende stappen.

### Stap 1
De eerste stap was het ophalen van het "daily" leaderboard, dit zorgde er voor dat ik een lijstje kreeg van de 50 beste spelers op dat moment. Mijn eerste idee was om hier een visualisatie van te maken, echter vond ik dit te simpel aangezien je de ranking al kon zien wanneer je naar de data keek.

### Stap 2
De volgende stap was om te kijken naar welke landen er allemaal voor komen in de top 50. Dit was iets meer verborgen in de data en dus vond ik dit interessanter om mee aan de slag te gaan. Ik kwam toen op het idee om de scores van elke speler te bekijken, en die scores bij elkaar op te tellen om zo de totale score van een bepaald land te vormen.

### Stap 3
Nadat ik het voor elkaar had gekregen om een totale score te krijgen op basis van de individuele scores kwam ik tot de conclusie dat die een oneerlijke ranking was, aangezien grotere landen uiteraard meer spelers hebben en dus altijd bovenaan de ranking komen. De volgende stap was om een api te zoeken waaruit ik de populatie van een bepaald land kon halen.

### Stap 4
De World Bank Databank had precies wat ik nodig had. Met deze API kon ik de populatie van elk land ophalen aan de hand van een landscode. Gelukkig zat er in de Chess.com API ook de landscodes van de spelers, echter liep ik hier wel tegen 2 problemen aan:<br>
1. Sommige spelers hadden hun locatie op een volledig continent gezet, deze heb ik uiteindelijk weg gefilterd.
2. Wanneer je de totale score deelt door het aantal inwoners krijg je een enorm klein getal, dit heb ik opgelost door het getal x1000 te doen.

### Stap 5
De volgende stap was om dit alles te visualiseren op de wereldkaart en ook met de juiste kleuren zodat het voor de gebruiker duidelijk is. Nadat ik de wereldkaart had ingekleurd en alles werkend had gekregen, besloot ik om ook de andere leaderboards op te halen naast de "daily". Dit zorgde er voor dat ik een uitgebreidere visualisatie had met meer opties voor de gebruiker.

### Stap 6
De laatste stap was het finetunen van de code en het toevoegen van de laatste kleine dingetjes zoals het toevoegen van een overlay met uitleg die ook opnieuw te openen is na het sluiten. Daarnaast heb ik mijn project live gezet met behulp van Vercel. Dit ging niet gemakkelijk maar met behulp van Ali is het toch gelukt. Link naar live versie:<br>
https://world-chess-ranking.vercel.app/

### Toekomst
Als ik meer tijd had gehad dan zou ik graag nog mijn code willen optimaliseren. Ik ben me er van bewust dat in mijn map.svelte verschillende elementen staan die ik beter had kunnen onderverdelen in verschillende losse componenten om mijn code nog netter en korter te houden. Echter heb ik daar helaas geen tijd meer voor. Daarnaast zijn er ook nog kleine features die ik graag zou willen toevoegen als ik nog een week extra had:<br>
- Het toevoegen van een leaderboard.
- Het weg kunnen filteren van landen die niet voorkomen in de database.
- Meer details over een land wanneer je er op klikt.

## Opdrachten

### Wat is een SVG?
Een SVG bestaat uit vectoren in plaats van pixels. Hierdoor kun je hem zo groot maken als je zelf wilt zonder dat hij kwaliteit verliest.<br><br>
Bron: https://www.siteground.com/kb/what-is-an-svg-file/

## Researchbronnen
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax#try_it<br>
https://www.d3indepth.com/scales/<br>
https://svelte.dev/docs/svelte/bind

## Gebruikte API('s)
1. https://www.chess.com/news/view/published-data-api
2. https://documents.worldbank.org/en/publication/documents-reports/api

## Overige documentatie

- Ik haal een top 50 leaderboard op van de Chess API. Vervolgens bepaal ik uit welk land een speler komt en tel ik hoevaak een land voor komt in die top 50. Het land wat het vaakst voorkomt probeerde ik te versturen naar de wereldkaart in mijn map.svelte. Ik heb dit op verschillende manieren geprobeerd, maar vaak lukte het niet omdat hij steeds een error gaf. Ik kreeg zo bijvoorbeeld de error toen ik een "bind:" probeerde de error "can only bind to states or props". Na wat onderzoek kwam ik erachter dat je een bind alleen kan toepassen bij een let of een prop. Niet bij niet reactive states.

- De Chess API noteert "United States", maar de wereldkaart van D3 begrijpt alleen "USA". Ik ben hier lang mee bezig geweest om uit te zoeken hoe ik het kan laten werken. Uiteindelijk heb ik in de JavaScript bestanden er voor gezorgd dat hij het omschrijft naar USA.

- Ik heb er voor gezorgd dat de totale score van een land wordt gedeeld door het aantal inwoners van het land. Want als ik dat niet doe dan staat Amerika vrijwel altijd bovenaan. Op deze manier heb ik een eerlijkere ranking gemaakt van de landen. Daarnaast heb ik ook een aantal landen weg gefilterd waarvan geen data beschikbaar was over de populatie.

- "Avoid calling fetch eagerly during server side rendering — put your fetch calls inside onMount or a load function instead"<br>
Tijdens het laden van de pagina kreeg ik steeds deze error, na wat doorzoeken van mijn code heb ik dit kunnen oplossen. Het probleem was dat ik in mijn +page.svelte de fetch niet in een onMount of een load function had gezet, hierdoor werd de data niet op de juiste manier ingeladen. Dit zorgde er ook voor dat de laadtijden erg lang waren. Ik heb dit opgelost door de volgende functie te schrijven:<br><br>
async function fetchGeoData() {
  try {
    const response = await fetch("https://raw.githubusercontent.com/holtzy/D3-graph-gallery/master/DATA/world.geojson");
    const data = await response.json();
    dataset = data.features;
  } catch (error) {
    console.error("Error loading data:", error);
  }
}
<br><br>
Deze functie wordt verderop aangeroepen op de volgende manier:<br>
import { onMount } from 'svelte';

onMount(() => {
  fetchGeoData();
});
<br><br>
Nu wordt tijdens het bouwen van de kaart de data op de juiste manier ingeladen en is de laadtijd enorm verbeterd.




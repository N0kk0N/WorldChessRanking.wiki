# World Chess Ranking - Jesse Kaptein<br>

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




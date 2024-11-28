## Inleiding
Voor mijn korte tech onderzoek ben ik op zoek gegaan naar verschillende manieren waarop je een kleuren gradient kan maken. In mijn kaart was eerst geen gradient aanwezig. Ik had enkel de top 3 landen aangegeven door middel van goud, zilver en brons. Tijdens de peerfeedback kreeg ik de tip om duidelijker te maken wat de ranking is van de overige landen buiten de top 3.
<br><br>
De beste manier om dit aan te geven was uiteindelijk door middel van een gradient. Het land wat dan bijvoorbeeld op plek 4 staat heeft de felste kleur, en het land wat onderstaan staat, de minst felle kleur. Hieronder zal ik documenteren welk onderzoek ik gedaan heb en naar welke manieren ik heb gekeken om een gradient te maken voor mijn kaart. Daarnaast zal ik ook mijn keuzes beargumenteren.

## CSS Gradient
De eerste manier die ik gevonden had om een gradient te maken was simpelweg met CSS. Met CSS kun je de beginkleur instellen en vervolgens een eindkleur van de gradient. Dit ziet er als volgt uit:<br>
background: linear-gradient(#e66465, #9198e5);<br>
Verder is het ook mogelijk om nog wat elementen aan te passen uit de gradient. Zo kun je hem bijvoorbeeld draaien, vergroten of verkleinen en zelfs meerdere gradients samenvoegen.
<br><br>
Echter leek dit niet helemaal de oplossing te zijn voor het toepassen van een gradient op mijn kaart. Ik vond het namelijk lastig om dit toe te passen en dat is ook de reden dat ik nog verder ben gaan kijken naar alternatieven.
<br><br>
Bron: https://developer.mozilla.org/en-US/docs/Web/CSS/gradient/linear-gradient

## JavaScript Gradient
De tweede manier die ik had onderzocht was het maken van een gradient met behulp van een library genaamd "javascript-color-gradient". Deze moet je installeren via NPM en geeft je vervolgens de mogelijkheid om een array van kleuren gradients te genereren. Verder is het ook mogelijk om een begin- en eindwaarde in te stellen en de hoeveelheid midpoints aan te passen.
<br><br>
Op het eerste gezicht leek mij dit een uitstekende oplossing voor mijn probleem. Het was namelijk eenvoudig te installeren via NPM en het maakte gebruik van JavaScript, dus leek mij dit makkelijk toe te passen op mijn kaart. Toch was ik nog niet helemaal overtuigd van deze library en wilde ik nog even verder kijken voor een alternatief voordat ik hier mee aan de slag ging. 
<br><br>
Bron: https://www.npmjs.com/package/javascript-color-gradient

## Svelte Gradient
De derde manier die ik tegen ben gekomen is het maken van een gradient met Svelte zelf. Dit ben ik zelf namelijk tegengekomen toen ik de tutorial volgde van Svelte. Het mooie aan deze manier was dat je enorm veel aanpassingsmogelijkheden kreeg en dat je de gradient helemaal kon aanpassen naar jouw wensen. Daarnaast leek het me ook een goede manier omdat we ten slotte met Svelte werken dit project.
<br><br>
Toen ik deze manier had gevonden wilde ik eigenlijk deze meteen toepassen, maar toen bedacht ik me dat ik al die aanpassingsmogelijkheden helemaal niet nodig heb. Ik had eigenlijk gewoon een simpele gradient nodig die van een bepaalde kleur, van fel naar minder fel gaat. Daarom besloot ik om nog even te wachten.
<br><br>
Bron: https://svelte.dev/playground/f33d549bad26444a860befe5cd9bddb7?version=3.48.0

## D3 Gradient
Tijdens het peerfeedbackmoment kreeg ik de tip van Laura dat D3 zelf ook een mogelijkheid heeft om een gradient te maken. Na wat onderzoek online bleek dit de perfecte oplossing te zijn voor mijn probleem. D3 heeft namelijk kant en klaren gradients die je kunt importeren in jouw project en meteen kunt gebruiken. Wanneer je zou willen, is er ook de optie om de gradient helemaal zelf aan te passen. De documentatie van D3 vind ik zelf ook heel prettig, deze is uitgebreid genoeg maar alsnog prettig en overzichtelijk ingedeeld.
<br><br>
Op de website van D3 kwam ik verschillende soorten scales tegen. Zo heb je bijvoorbeeld lineaire scales, scales op basis van grootte, exponentiële scales en nog veel meer opties. De scale waar ik voor ben gegaan heet een sequential scale. Deze importeer je op de volgende manier:<br>
import { scaleSequential, interpolatePurples } from "d3";
<br><br>
Als eerste importeer je dus de scale zelf en vervolgens importeer je de juiste kleur. In mijn geval ben ik voor paars gegaan. Na het importeren kun je de scale en de kleur eenvoudig toepassen op de SVG. In mijn code ziet dat er als volgt uit:<br>
topCountries = sortedCountries.slice(0, 3); // Extract top 3 countries
    colorScale = scaleSequential(interpolatePurples)
      .domain([sortedCountries.length, 4]); // Create color scale based on ranking
  }
<br><br>
Dit is het laatste stuk van de functie die het leaderboard fetched en update. Allereerst wordt bepaald wat de top 3 landen zijn, vervolgens wordt de gradient aangeroepen en toegepast op de landen die buiten de top 3 vallen. Zo worden de landen op de juiste manier ingekleurd.
<br><br>
Bron: https://www.d3indepth.com/scales/

## Resultaat
<img width="1449" alt="Scherm­afbeelding 2024-11-28 om 15 31 01" src="https://github.com/user-attachments/assets/9ffd198c-6892-4fa0-84b7-a299a335843b">

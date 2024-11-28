# Tech Research - Het maken van een gradient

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

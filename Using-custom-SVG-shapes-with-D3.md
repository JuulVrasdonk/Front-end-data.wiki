## Woensdag 17 November 

### 30 euro betalen
Ik kreeg gister avond een mail dat ik maximaal aantal requests van de free tier van de Geocoding API heb overschreden
en dat ik 30 euro moet betalen. Dit wil ik natuurlijk niet. Ik heb Mapbox een mailtje gestuurd en gevraagd of ze met 
studentenkorting willen geven.

### Data van vandaag in json zetten. 
Ik heb met Vincent afgesproken dat ik de data van vandaag in een mag json mag zetten 
zodat ik niet meer 1200 requests aanvraag per keer dat ik iets refresh. Ook heb ik de coordinaten van 
Schiphol toegevoegd aan mijn ```coordinatesArray```. 

Ik haal nu de data zo uit de json: 
```jsx 
d3.json("./data.json").then((data) => {
     update(data)
   })
```

Ik heb roep hier de update(data) functie aan. In deze functie staan de functies om de dots in mijn map te
renderen. Ik geef data mee, zodat de data aan te roepen is deze functie. 

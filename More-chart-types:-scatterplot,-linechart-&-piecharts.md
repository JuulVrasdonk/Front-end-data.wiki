## Vrijdag 12 November
Vandaag ga ik de data uit de Schiphol API omzetten in Coördinaten. 
Dit doe ik door de Mapbox Geocoding API te gebruiken.

In de Geocoding API kan je een coordinaten opvragen door de naam van locatie in API URL
te zetten. 
Aangezien ik de coordinaten van alle locaties wil hebben moet ik de URL dynamisch maken. 
Ik moet iedere naam door de URL heen loopen. 

Ik dacht eerst dat ik een loop in een loop moest gebruiken. 
Ongeveer op deze manier:
```jsx
for(iedere pagina) {
  forEach(stad => {})
}
```
Dit werkte niet omdat ik de steden al uit de pagina's heb gehaald en in een array heb gezet. Ik kwam erachter
dat ik te ingewikkeld dacht. 
Uiteindelijk kwam ik met deze oplossing: 
```jsx
export async function getCoordinate() { 

     let cities = await getPages();
     let coordinateArray = [];
     console.log(typeof cities);

         for(const city of cities) {
             let cityLocation
             const baseUrl = `https://api.mapbox.com/geocoding/v5/mapbox.places/`;
             const accessToken = `.json?limit=1&types=place%2Ccountry&access_token=pk.eyJ1IjoianV1bHZyYXNkb25rIiwiYSI6ImNrdnRnbW8ydjByZGgyb205ZmZvZWJjYW4ifQ.1kI6XuFZQ1JkxTAjgzjcrA`;
             cityLocation = `${baseUrl}${city}${accessToken}`
             const resp = await fetch(`${cityLocation}`, {
                 method: "GET",
                 headers: {
                     Accept: "application/json"
                 }
                 });

             const data = await resp.json();
             try {
                 const coordinate = data.features[0].geometry.coordinates
                 coordinateArray.push(coordinate)
             } catch(err) {

             }


         }
 }
```

Ik hoefde alleen maar te loopen over city uit de cities array. En deze city vervolgens door de 
URL te halen om de data per stad op te vragen. In deze data moest ik de coordinaten selecteren en pushen naar
```coordinateArray```. Nu heb ik alle coordinaten per stad in een array. 

Kortom het is dus gelukt. 

Nu weekend. 

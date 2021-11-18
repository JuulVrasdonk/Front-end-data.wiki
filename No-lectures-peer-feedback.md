## Dinsdag 16

### OMFG HET WERKT 

Vanochtend besloot ik de coordinatesArray te returnen in geocoding.js. 
Ik heb coordinatesArray opgehaald in render-to-map.js en gelinkt.
```jsx
let data = coordinatesArray; 
```
Tegen al mijn verwachtingen in werkte het gewoon. 

In de middag ben ik bezig geweest met het stijlen van mijn map en dots. 
Het stijlen van de map kan ik doen door [Mapbox studio](https://docs.mapbox.com/studio-manual/guides/) te gebruiken.
Als je klaar bent met stijlen kan je in deze studio een style URL aanvragen die ik mijn map object kan plaatsen. 
```jsx
const map = new mapboxgl.Map({
   container: 'map',
   style: 'mapbox://styles/juulvrasdonk/ckw1xzwxt4kum14mprcvnfxq8', 
   center: [4.8780881169916785, 52.37720940712757],  
   zoom: 1,
   minZoom: .8
 });
```
Hier kan ook vertellen waar de kaart na het laden (als default) op moet staan. En hoever de kaart ingezoomd moet zijn. 

Na de frustratie van gister was het succes van vandaag erg welkom. Ik heb nu wel geleerd dat ik soms moet doorwerken. 
Gister heb ik niet verder gewerkt om te kijken of het niet gewoon werkte. In plaats hiervan bleef ik hangen in iets
dat uiteindelijk helemaal geen probleem bleek te zijn. 
Morgen ga ik werken animaties. 

## Woensdag 10 November

### Afmaken van mijn bar chart
In de ochtend ben ik aan de slag gegaan met het afmaken van de bar chart tutorial. 
Maar aangezien ik al wist dat ik een Spatial visualisatie wilde maken heb ik de tutorial
redelijk snel afgemaakt. 

### D3 + Mapbox
Daarna ben ik onderzoek gaan doen naar hoe ik het beste mijn data in kaart kon brengen. 
Ik zocht daarom op een tutorial die mij kon uitleggen hoe je Mapbox en D3 samen kon gebruiken.
Ik vond [deze tutorial](https://franksh.com/posts/d3-mapboxgl/). Deze tutorial legde heel duidelijk 
uit hoe ik SVG's met D3 kon renderen en deze vervolgens op de juiste plek in de kaart kon plaatsen. 

In de tutorial werden een aantal interessante technieken gebruikt, ik ligt er een paar toe. 
_Bekijk [hier](https://github.com/JuulVrasdonk/Front-end-data/commit/020041ce13b78b5f82e9e7b5433cf9cff0492188) alle code._


In deze function projecteer ik de data als het ware op de kaart. 
Ik geef Mapbox coordinaten en met .project vertaald Mapbox de coordinaten naar pixels die zich relatief verhouden aan de
container waar de kaart zich in bevindt. _Zie voor meer info, [de Mapbox documentatie](https://docs.mapbox.com/mapbox-gl-js/api/map/#map#project)_

```jsx
function project(d) {
     return map.project(new mapboxgl.LngLat(d[0], d[1]));
 }
```


In de ```render()``` functie render ik de positie van de D3 elementen, 'dots', die mijn locatie's 
vertegenwoordigen. Ik heb eerder al gezegd dat: ```const container = map.getCanvasContainer();``` is. 
Deze container gebruik ik om de grootte van mijn SVG aan te geven. Op deze manier blijft het SVG canvas
altijd even groot als mijn Mapbox canvas. 
Ik geef de dots hier de uitkomst van ```jsx project()``` in hun cx of cy mee. 
_'''render()``` wordt hier alleen nog niet aangeroepen..._ 
```jsx
function render() {
     dots
       .attr("cx", d => {
         return project(d).x;
       })
       .attr("cy", d => {
         return project(d).y;
       });
}
```

Hier roepen we ```render()``` aan. 
Dit doe ik normaal, om de dots na een pageload te renderen.
Dit doe ik on viewreset, hier kijk ik of de view van de kaart veranderd en render opnieuw de dots.
Dit doe ik on move, hier kijk ik of de gebruiker is bewogen op de kaart. 
Dit doe ik on moveend, hier kijk ik na het bewegen van de gebruiker op de kaart of de punten nog goed staan.
_Als ik ik ```render()``` niet op deze manier aanroep zullen de punten niet altijd op de juiste plaats staan. _
``` jsx
render();
       map.on("viewreset", render);
       map.on("move", render);
       map.on("moveend", render);
```


Vandaag heb ik flinke stappen gezet. Ik weet precies hoe ik de code uit de tutorial om kan schrijven naar iets dat voor mij werkt. 
Nu aan het bier, dat heb ik wel verdiend.

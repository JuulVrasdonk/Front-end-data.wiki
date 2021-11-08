## Maandag 8 November ⛅️🌫

De start van Front end data. Ik heb veel zin in dit vak, omdat ik meer kan werken met visuals. Ik weet niet nog niet zo goed wat ik deze week wil maken. Ik denk dat ik eerst probeer een bar chart te maken, om vervolgens lastigere visualisaties te doen. 
Mijn uiteindelijke uitgangspunt is om een kaart te visualiseren om de Schiphol data uit [Functional Programming](https://github.com/JuulVrasdonk/functional-programming) te laten zien. 

### Zelf SVG bouwen

Het was voor vandaag de taak om zelf een SVG op te zetten. Ik heb al best veel ervaring met SVG's maar ik had er nog nooit een zelf in elkaar gezet.
Ik wilde een animatie maken die aan kon geven dat de gebruiker kan scrollen, dit had ik nodig voor mijn portfolio. 
Dit was het ontwerp dat ik wilde maken: 


![](https://github.com/JuulVrasdonk/Front-end-data/blob/master/assets/Wiki/ezgif.com-gif-maker.gif)


Eerst probeerde ik dit effect met een circle voor elkaar te krijgen, 
```jsx
<svg width="200" height="200" viewBox="0 0 200 200">
     <ellipse class="background" ry="100" rx="100" cx="100" cy="100"/>
</svg>
```
Maar als ik dan de height van de ellipse aanpas wordt het een ovaal. 
In illustrator werkt precies hetzelfde. Als je in illustrator het effect als in de GIF hierboven wilt krijgen moet je dit doen door bij een vierkant de hoeken volledig af te ronden. Deze techniek werkte ook in mijn code. Die er uiteindelijk zo uit kwam te zien: 
```jsx
<svg width="10" height="80" viewBox="0 0 20 80">
      <rect class="background" width="10" height="80" rx="5"/>
      <rect class="animated" width="10" height="10" rx="5" fill="white"/>
</svg>
```

En zo kan ik de SVG een hoogte meegeven terwijl de hoeken afgerond blijven. 
Nu nog wat CSS magic: 
```CSS
body
    background-color: #181818

.animated
    animation: rec-circle 3s infinite cubic-bezier(0.075, 0.820, 0.165, 1.000)

.background
    fill: white
    opacity: .3

@keyframes rec-circle
    0% 
        height: 33%
        opacity: 1

    50%
        height: 100%
        transform: translateY(0px)
        

    100%
        height: 10px
        transform: translateY(70px)
        opacity: 1
```

Ik heb niet heel veel geleerd over SVG. Maar ik voel me er wel weer iet comfortabeler mee.
Morgen D3.
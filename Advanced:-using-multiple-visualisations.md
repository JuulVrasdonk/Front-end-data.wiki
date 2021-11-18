### Donderdag 18 November

## GSAP animatie. 
Ik heb vandaag nog een kleine stagger animatie meegegeven aan mijn code.
Dit heb ik gedaan met GSAP. Het lukte mij namelijk niet om ```.transitions()```
te gebruiken voor mijn dots. Omdat ik bekend ben met GSAP besloot ik dit te gebruiken.
Ik wilde de punten vanaf hun locatie zichtbaar maken. De dots worden alleen eerst aangemaakt 
op ```cx: 0``` en ```cy: 0```. En vervolgens naar hun juiste plaats geprojecteerd met de ```project()```
functie. _Zie [Build-tools-101](https://github.com/JuulVrasdonk/Front-end-data/wiki/Build-tools-101) voor meer info._
Deze verandering van positie kan je zien als je dit met GSAP animeert. 

Om dit op te lossen maakte ik een timeline en maakte ik de dots eerst onzichtbaar.
```jsx
dotTl.from(".dot", {
    duration: 1,
    opacity: 0
  })
```

Daarna moest ik nog een keer zeggen dat dots onzichtbaar moesten zijn nadat deze tween was afgelopen.
```jsx
.from(".dot", {
    opacity: 0,
    scale: 0
  })
```

Nu kon ik de animatie afmaken door scale: 1 en opacity: 1 te geven. Dan zet ik er nog wat easing op. 
En natuurlijk de stagger om niet te vergeten. 
```jsx
 .to(".dot", {
    scale: 1, 
    opacity: .7,
    stagger: .007, 
    ease: Elastic.easeOut.config(1, 0.3)
  })
```
En dit is hem dan. Mijn visualisatie voor front-end data is af. 
Bekijk hem hier: [https://juulvrasdonk.github.io/Front-end-data/](https://juulvrasdonk.github.io/Front-end-data/).
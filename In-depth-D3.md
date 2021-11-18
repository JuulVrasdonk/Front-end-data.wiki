## Donderdag 11 November

### MEEEEEEEEEER PAGINAS!!!
Vandaag ga ik probeer te loopen over de pagina's die ik van Schiphol API krijg. 
Dit wil ik doen omdat ik meer data op wil kunnen halen. Eerst maar eens zoeken. 

Ik heb deze tutorial gevonden: [How to use a 'do... while' loop for API pagination](https://dev.to/andre347/how-to-use-a-do-while-loop-for-api-pagination-375b).

Ik moet een do... while loop gebruiken omdat je in een foreach geen await kan gebruiken. 

Ik vertel met ```do {```...``` } while (page < 50);``` dat de loop 50 keer moet loopen. 

In de api URL geef ik ```${page}``` aan. En in eerste instantie is ```let page = 1```. 
Maar aan het einde van mijn ```do``` loop staat ```page++;``` dit betekent dat hij steeds een optelt 
bij ```let page```. Tot ```let page = 50```. 

Zie alle code ### [hier](https://github.com/JuulVrasdonk/Front-end-data/commit/ddb9b50cdad5bb1352cdeed05902a440504893b4)


Vandaag ging het redelijk goed. Ik kon in de ochtend geen goede oplossing voor mijn probleem vinden. 
Maar uiteindelijk heb ik toch een goed artikel kunnen vinden. Ik ben blij dat ik het zelf heb kunnen oplossen. 
Morgen ga ik de data van de Schiphol API geocoden naar coordinaten die ik kan gebruiken in de code die ik gister heb
geschreven. 
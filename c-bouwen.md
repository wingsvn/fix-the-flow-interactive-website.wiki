Na het ontwerpen ben ik gaan bouwen. Ik ben begonnen met de header in html opzetten en deze vervolgens stylen. Hier in heb ik de OBA logo, een zoekfunctie en een foto van de user er in gezet. De zoekfunctie is op de mobiele versie ingeklapt tot alleen een icon. Door er op te hoveren, klapt deze open. 
Hierna ben ik door gegaan met de navigatie bar. Hiervoor heb ik de aangeboden materie over Javascript gelezen.
* QuerySelector: refereert naar een selector (naar het 1e gevonden element in html).
* AddEventListener: zorgt voor actie na een event.
* Element=QuerySelector + Element.ClassList: de verandering die moet gebeuren.  

In eerste instantie wist ik met mijn html en css breakdown nog niet 100% hoe ik dit het best kon aanpakken qua coderen. Ik heb toen nog een javascript breakdown gemaakt van mijn schets. En kon hiermee beter inzien, hoe ik deze interactie kan toepassen in javascript. 

Ik heb een navigatie bar gecodeerd, zoals ik in gedachte had. Deze heb ik een width van 14.5rem gegeven en een margin-left van -14.5rem om hem uitbeeld te laten vallen. In css maak ik een nieuw class aan met margin-left: 0rem. met javascript selecteer ik de toggle en de navigatiebar. Met addEventlistener voeg ik een click event toe, deze koppel ik aan de nieuwe class in css.

``` javascript
const toggle = document.querySelector('.toggle');
const nav = document.querySelector('.side-menu');
const div = document.querySelector('.menu-toggle');

toggle.addEventListener('click', function(){

 nav.classList.toggle('active'),      //hiermee klapt de navigatiebar open
    div.classList.toggle('active')    //hiermee verschuift de toggle ook mee naar rechts
    toggle.classList.toggle('active') //hiermee roteert de toggle 180deg, zodat het ook duidelijk is dat het weer inklapbaar is
    
```


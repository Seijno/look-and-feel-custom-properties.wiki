# CSS Properties
voor deze deeltaak moesten we leren werken met css properties, ik heb met de style van de styleguide van de hallen geoefend met stylen op deze manier.
Hier ga ik uitleggn wat ik gedaan heb en hoe.

## properties
in de root definieer ik alle properties met voorbeeld:
``` css
:root{
    --maincolor: #000;
    --secondarycolor: #c2edce;
    --btnhover: underline;
    --cartwidth: 20vw;
    --cartheight: 20vh;
    --cartborder: solid 1px #f6f6f2;
    --cartmargin: 1em 0 0 0;
    --secondary-border: 50%;
    --centering: 0 auto;
    --text-center: center
    
}
```
Hierdoor kan ik stylen door enkel de "--" namen te gebruiken, voorbeeld:
```css
.kaart{
    width: var(--cartwidth);
    height: var(--cartheight);
    border: var(--cartborder);
    margin: var(--cartmargin);
    background: var(--secondarycolor);
    color: var(--maincolor);
    text-align: var(--text-center);
}
```
var zorgt ervoor dat het gaat kijken in de root voor de naam die erin wordt gegeven.

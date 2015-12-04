### Préparatifs
La préparation de certains composants est essentielle afin que la FabLamp puisse fonctionner correctement...

Le premier concerné est certainement l'[ATtiny85](http://www.atmel.com/devices/ATTINY85.aspx) !    
Il s'agit d'un microcontrôleur, un élément électronique programmable. Comme le microcontrôleur de la platine Arduino donc, à la différence qu'il est moins puissant (largement assez cependant pour le simple fonctionnement de notre lampe ;-) ) et très peu coûteux.    
Servant à embarquer les instructions de contrôle de la lampe, c'est lui qui va effectuer la passerelle entre les différents autres composants et régir leurs interactions (changer les couleurs de la LED à la variation du potentiomètre dans ce cas).

Pour effectuer sa configuration et lui envoyer le [programme de la lampe](https://github.com/FabLabChene20/FabLamp/blob/master/%C3%89lectronique/FabLamp.ino), dirigez-vous vers [notre petit guide](https://github.com/FabLabChene20/Arduino-ATtiny/wiki) concernant ce sujet.

### Composition du circuit
Le système électronique de la lampe est composé sur la base d'une mini-breadboard (170 trous) afin de permettre un assemblage aisé du circuit et de l'intégrer ensuite dans la molette de la lampe.

_TODO photo breadboard vide_


![Circuit](https://github.com/FabLabChene20/fablabchene20.github.io/blob/master/images/FabLamp/circuit.png "Circuit")
![Potentiometre](https://github.com/FabLabChene20/fablabchene20.github.io/blob/master/images/FabLamp/zoom_potentiometre.png "Zoom Potentiomètre Interrupteur")
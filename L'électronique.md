### Préparatifs
La préparation de certains composants est essentielle afin que la FabLamp puisse fonctionner correctement...

Le premier concerné est certainement l'[ATtiny85](http://www.atmel.com/devices/ATTINY85.aspx) !    
Il s'agit d'un microcontrôleur, un élément électronique programmable. Comme le microcontrôleur de la platine Arduino donc, à la différence qu'il est moins puissant (largement assez cependant pour le simple fonctionnement de notre lampe ;-) ) et très peu coûteux.    
Servant à embarquer les instructions de contrôle de la lampe, c'est lui qui va effectuer la passerelle entre les différents autres composants et régir leurs interactions (changer les couleurs de la LED à la variation du potentiomètre dans ce cas).

Pour effectuer sa configuration et lui envoyer le [programme de la lampe](https://github.com/FabLabChene20/FabLamp/blob/master/%C3%89lectronique/FabLamp.ino), dirigez-vous vers [notre petit guide](https://github.com/FabLabChene20/Arduino-ATtiny/wiki) concernant ce sujet.

### Composition du circuit
Le système électronique de la lampe est composé sur la base d'une mini-breadboard (170 trous) afin de permettre un assemblage aisé du circuit et de l'intégrer ensuite dans la molette de la lampe.

<img src="https://github.com/FabLabChene20/fablabchene20.github.io/blob/master/images/FabLamp/electro_01.png" width="600">  

Il suffit ensuite de suivre ce schéma de composition du circuit:

![Circuit](https://github.com/FabLabChene20/fablabchene20.github.io/blob/master/images/FabLamp/circuit.png "Circuit")  

Positionnez d'abord l'ATtiny85 préprogrammé.  
Attention au sens du microcontrôlleur ! Il est indiqué par un petit repaire rond dans un coin du composant.  

<img src="https://github.com/FabLabChene20/fablabchene20.github.io/blob/master/images/FabLamp/electro_02.png" width="600"> 
   
Installez ensuite les neufs fils de couleur et la résistance sur la platine d'essais.  

<img src="https://github.com/FabLabChene20/fablabchene20.github.io/blob/master/images/FabLamp/electro_03.png" width="600"> 

Comme indiqué, le potentiomètre/interrupteur se place au centre:  

![Potentiometre](https://github.com/FabLabChene20/fablabchene20.github.io/blob/master/images/FabLamp/zoom_potentiometre.png "Zoom Potentiomètre Interrupteur")

Si, comme nous, vous utilisez [cette référence](http://www.distrelec.ch/fr/potentiometre-carbone-lineaire-10-kohm-20-piher-pc16sh10ip06-103a2020-ita/p/16427488) de potentiomètre Piher, l'écartement entre les pattes avant (potentiomètre x3) et arrière (interrupteur x2) peut être un peu juste pour faire le pont sur la breadboard.  
Écartez alors légèrement les deux pattes arrières avant de l'insérer.  
L'axe du potentiomètre doit finalement se retrouver le plus parallèle possible vis-à-vis de la surface du circuit. 

<img src="https://github.com/FabLabChene20/fablabchene20.github.io/blob/master/images/FabLamp/electro_04.png" width="600"> 

Placez ensuite la LED.  
Attenttion là encore à bien observer le sens des pattes pour le Rouge/Vert/Bleu.  
Dans cette première version de la lampe, nous avons utilisé une LED SMD sur laquelle nous avons soudé les 4 pattes.  

<img src="https://github.com/FabLabChene20/fablabchene20.github.io/blob/master/images/FabLamp/electro_05.png" width="600"> 

Le circuit est alimenté en 3V (2x AAA - 1.5V).  
Ne reste donc qu'à positionner les deux fils, positif et négatif, du porte-pile.  

<img src="https://github.com/FabLabChene20/fablabchene20.github.io/blob/master/images/FabLamp/electro_06.png" width="600"> 

Vous pouvez tourner le potentiomètre pour être certain que tout fonctionne correctement...
  
<img src="https://github.com/FabLabChene20/fablabchene20.github.io/blob/master/images/FabLamp/electro_07.png" width="600"> 

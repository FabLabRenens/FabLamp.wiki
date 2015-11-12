### Préparatifs
La préparation de certains composants est essentiel afin que la FabLamp puisse fonctionner correctement...

Le premier concerné est certainement l'ATtiny85 !
Il s'agit d'un microcontrôleur, un élément électronique programmable. Comme une platine Arduino donc, à la différence qu'il est moins puissant (largement assez cependant pour le simple fonctionnement de notre lampe ;-) ) et très peu coûteux.
Servant à embarquer les instructions de contrôle de la lampe, c'est lui qui va effectuer la passerelle entre les différents autres composants et régir leurs interactions (changer les couleurs de la LED à la variation du potentiomètre dans ce cas).

La démarche de programmation de l'ATtiny85 est donc la suivante : 
- En amont, à partir d'un Arduino (Uno, Yún... ou autres dérivés ferons l'affaire), prototyper le circuit en suivant ce modèle et coder le programme convenable.
_TODO photo breadboard vide_


### Composition du circuit
Le système électronique de la lampe est composé sur la base d'une mini-breadboard (170 trous) afin de permettre un assemblage aisé du circuit et de l'intégrer ensuite dans la base de la lampe.

_TODO photo breadboard vide_
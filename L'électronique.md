### Préparatifs
La préparation de certains composants est essentiel afin que la FabLamp puisse fonctionner correctement...

Le premier concerné est certainement l'ATtiny85 !    
Il s'agit d'un microcontrôleur, un élément électronique programmable. Comme le microcontrôleur de la platine Arduino donc, à la différence qu'il est moins puissant (largement assez cependant pour le simple fonctionnement de notre lampe ;-) ) et très peu coûteux.    
Servant à embarquer les instructions de contrôle de la lampe, c'est lui qui va effectuer la passerelle entre les différents autres composants et régir leurs interactions (changer les couleurs de la LED à la variation du potentiomètre dans ce cas).

La démarche pour programmer l'ATtiny85 est la suivante : 
- En amont, à partir d'un Arduino (Uno, Yún... ou autres modèles ferons parfaitement l'affaire), prototyper le circuit en suivant ce modèle et changer le programme à sa convenance.    
_TODO schéma + lien ino_ 
- Une fois que votre circuit est opérationnel, il va falloir télécharger un core pour que les ATtinys puissent être pris en charge dans l'IDE Arduino.    
_TODO lien + phase installation + path_   
On obtient ainsi au côté des dossiers ```arduino``` et ```tools``` déjà existants : ```Arduino/hardware/attiny```    
Exemple sous **Windows** : ```C:\Program Files (x86)\Arduino\hardware\attiny```          
Exemple sous **Linux** : ```/opt/arduino-1.0.5/Arduino/hardware/attiny```            
_**Note:**_ Vous pouvez aussi installer le core de manière plus 'temporaire' en créant un dossier ```hardware``` dans votre dossier de croquis Arduino (son chemin est indiqué dans ```Fichier > Préférences > Emplacement du carnet de croquis```). Il suffit ensuite, de la même manière que précédemment, de déziper le contenu dans le dossier fraîchement créé.    
On obtient : ```Documents/Arduino/hardware/attiny```
- Relancer votre IDE. Si l'étape précédente s'est bien déroulée, dans le menu ```Outils > Type de carte```, vous devriez désormais pouvoir choisir les ATtinys.    
_TODO screen_
- Il faut ensuite procéder au branchement des pins de l'ATtiny avec l'interface ICSP de l'Arduino.    
_TODO schéma montage_     
- L'étape suivante va consister à utiliser l'Arduino comme programmateur

### Composition du circuit
Le système électronique de la lampe est composé sur la base d'une mini-breadboard (170 trous) afin de permettre un assemblage aisé du circuit et de l'intégrer ensuite dans la molette de la lampe.

_TODO photo breadboard vide_
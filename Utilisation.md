## Utilisation

Le projet utilise le système de build _Ant_. Les commandes disponibles sont donc affichées dans le fichier **build.xml**.

### Input

Le programme possède deux inputs, le fichier **input.points** qui contient les coordonnées de tous les points présents dans le graphe. Il est de la forme :   
```
xA yA  
xB yB  
xC yC  
... ...  
```

De plus, il est possible de spécifier la relation de voisinage entre les points. Celle-ci est définie dans la méthode `neighbor(Point, ArrayList<Point>)` de la classe **Evaluation**. Elle renvoie pour le point donné en paramètre ses voisins dans le nuage correspondant au deuxième paramètre. Par défaut, un point est voisin avec tous les points situés à une distance inférieure à 100.

### GUI 

Pour lancer l'interface graphique mise à disposition par la librairie _supportGUI.jar_, utilisez la commande  
```
ant run
```    

La fenêtre s'affiche ensuite avec le graphe, et il vous suffit de suivre les indications à l'écran : taper **c** pour lancer l'algorithme, **r** pour rafraîchir le nuage de points. On peut également se déplacer dans le plan grâce aux touches de déplacements à la Vim.  

### Utilisation de l'algorithme dans votre code

Il est également possible d'appeler directement l'algorithme depuis votre code Java. Pour cela, il suffit d'importer le projet comme bibliothèque externe. Ensuite, il suffit de l'appeler ainsi : 
```
FVS.compute(points);
```
Cet appel prend en entrée et renvoie une `ArrayList` de `Point` (de la bibliothèque java `awt`). On notera la présence d'effets de bord, la liste originelle devient vide à la suite de l'application, il faut donc à la sauvegarder si besoin est avant l'appel.

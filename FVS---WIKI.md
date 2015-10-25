Bienvenue dans le wiki du projet **Feedback Vertex Set** !  
***  
Cette page contient les informations nécessaires pour vous permettre d'utiliser l'algorithme implémenté. Elle fournit également des informations supplémentaires sur les performances de l'implémentation (test, _benchmarks_, historique de développement ...).

## Introduction : Détails sur l'implémentation

Le but premier de ce projet est d'implémenter un algorithme de recherche du [**Feedback Vertex Set**](https://en.wikipedia.org/wiki/Feedback_vertex_set) de taille minimum d'un graphe donné. Sachant que ce problème est NP-complet, on cherche ici une approximation de la solution optimale. Pour cela, on se base sur [l'article de Bafna, Berman et Fujito](https://www-apr.lip6.fr/~buixuan/files/aaga2015/FVS/vfs_bafna.pdf). Dans celui-ci, les auteurs proposent un algorithme _2-approximation_, c'est-à-dire que dans le pire des cas, la solution renvoyée est deux fois plus grande que la solution optimale. Ils assurent que cet algorithme est le premier pouvant assurer une telle performance.

## Exemples

Cet exemple utilise la bibliothèque __supportGUI.jar__ de B-M. Bui Xuan pour afficher les graphes obtenus.  
**Graphe initial** :  
![_imageAvant_](http://imgur.com/SHwXpJH.png)  

**Après application de l'algorithme** :  
![_imageApres_](http://imgur.com/DtRfEv7.png)  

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

## Benchmarks et Tests

## Historique de développement


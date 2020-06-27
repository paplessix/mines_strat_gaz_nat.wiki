# Présentation de la classe de modélisation de notre stockage

On va modéliser un Stockage souterrain de Gaz cela correspond à la Classe `Stockage` définie dans `storage_optimisation/stockage.py`.
- Le stockage possède des contraintes intrinsèques que sont essentiellement sont volume et son remplissage au début de la période.
- Le Stockage possède des débits d'injection et de soutirage qui varient en fonction du remplissage. 
- Dans une optique d'assurer des stocks stratégiques, le stockage doit être quasimment plein au début de l'hiver. Et dans une volonté d'assurer la pérennité du stockage, celui-ci doit être quasi-vide au début de l'été. Cela se représente par des fonctions portes que doit éviter le volume de remplissage du stockage

- Les règles dépendent des caractéristiques des  différents stockages, c'est pourquoi l'on travaillera avec des  sous-classes, correspondant avec des stockages, ayant des valeurs nominales différentes. Certains sont des stockages à la grande capacité mais très peu flexible sur l'achat-revente, quand d'autres sont beaucoup plus flexibles. Ces sous-classes héritent tous de la classe `Stockage`

<p align = center>
<img src = https://github.com/paplessix/mines_strat_gaz_nat/blob/master/img/opti_year.png?raw=true>
<br/>Optimisation sur une année (violet), avec représentation des contraintes
</p>
Le stockage est donc définit par la classe `Stockage`, qui se construit à partir d'un volume maximal `Vmax`, un volume initial `Vinit`, les prix sur une période `data : DataFrame` (`DataFrame.columns = ['Day,'Price']`), mais aussi la vente algébrique / la stratégie  pour chacun de ces jours `evolution :np.array` ( valeurs uniquement entre -1 et 1). 


**Méthodes pour l'affichage des caractéristiques**, à tout instant il peut être intéressant d'afficher les données qui nous intéressent. Pour cela on a accès à plusieurs fonctions qui fonctionnent sur la base de `matplolib.pyplot`.
- `plot_threshold`
- `plot_tunnel`
- `plot_injection`

Après les avoir appelées, faire `plt.show()` pour afficher le plot ainsi formé

On définit à partir de cette classe `Stockage` toute une variété de sous classe qui héritent de cette classe `Stockage`, mais qui correspondent à des paramètres différent en capacité de soutirage et d'injection. Ces classes prennent en entrée les mêmes arguments que la classe `Stockage` initiale. La classe `Stockage` porte en elle de façon générique les paramètres de la classe `Sediane_Nord_20`.

Ces classes sont : 

- `Sediane_Nord_20`
- `Saline_20`
- `Serene_Atlantique_20`
- `Serene_Nord_20`

Ces différents stockages ont les propriétés des stockages français, que ce soit en taille, ou en propriété d'injection/soutirage. 

### Aspects techniques

> Pour pouvoir réaliser ces calculs on se base la plupart du temps sur une classe `Matrice`, disponible dans `storage_optimisation/matrice/py`. Cette classe permet de construire des matrices aux formes spéciales permettant de profiter de la performance de `numpy` pour le calcul matriciel de grandeurs. 

- `Stockage.threshold()` : Méthode qui prend en entrée les paramètres de remplissage imposées par GRT gaz ( opérateur du stockage), et qui renvoi les index correspondant aux jours où il y'a une contrainte. Le tout est alors processé dans `stockage.min_v et stockage.max_v` qui transforment le le tout en vecteurs de la taille des données qui correspondent aux limites théoriques, avec les intervalles dans lesquels le volume de gaz stocké a l'obligation de se trouver chaque jour. 
-`Stockage.sout_corrige()`et `Stockage.inj_corrige()`: Méthodes qui permettent de dire en fonction de l'évolution considérée et donc du volume à tout instant quelles sont les stratégies autorisées par les limites en soutirage et en injection ( 💡  Il est impossible de de vider/remplir le stockage en un jour !)
- A partir de ces données, on peu encore affiner l'espace des stratégies dans lequel rechercher la solution optimale. C'est ce que font les méthodes `Stockage.tunnel_max et Stockage.tunnel_min`. Celles ci construisent ce que nous avons appelé le tunnel c'est à dire l'ensemble des stratégies vraiment atteignables dans le respect des contraintes. Ce tunnel est construit de manière dynamique à la construction. _On part de chaque points de contraintes imposé par GRT gaz, et on avance dans le futur ou dans le passé en injectant et soutirant le maximum possible cela nous donne donc accès aux comportements limites.

> L'étude montrera que cela n'influe pas la vitesse d'optimisation. 

### Utilisation

L'éxécution de la commande suivante, permet de construire un stockage et d'en afficher les composantes les plus caractéristiques. 

```
python strat_gaz/storage_optimisation/stockage.py
```

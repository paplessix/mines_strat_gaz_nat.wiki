# Pour aller plus loin 

Nous avons ici réalisé des optimisations déterministes, c'est à dire que nous avons déterminé quel était la meilleure stratégie à avoir dans ce cas unique de ce scénario. Hors dans la réalité on ne connait pas à l'avance ce qui peut arriver, il faut arriver à faire le meilleur choix en tenant compte de l'ensemble des possibles. La méthode que nous avons employé jusqu'ici a tendance à surévaluer la valeur de notre stockage, car nous nous plaçons dans un cadre idéal.

Une idée peut-être un peu plus adaptée serait de créer des arbres de décisions probabilistes et ainsi faire que l'optimisation prenne en compte au temps T que  le prix du lendemain prend ses valeurs avec une certaines probabilités. On optimiserait alors sur tous les coefficients à la fois de manière à maximiser l'espérance globale de notre profit.

Nous avons pu nous intéresser à la création de ces arbres probabilistes, mais malheureusement pas à leur optimisation. Pour ce qui est de ces arbres il existe deux techniques principales : 

- La génération d'arbre de probabilité : 
  - Cet algorithme utilise la densité de probabilité définie par le module `Diffusion_prix`, et à chaque noeud de l'arbre découpe les possibles en 3 clusters qui correspondent aux 3 valeurs majoritaires.  L'algorithme 'fit' ensuite ces 3 valeurs pour qu'elles couvrent le mieux possible l'espace de probabilité au sens d'une métrique spéciale. Ces 3 valeurs formeront les 3 nœuds fils, et pour chacun de ces nœuds on réitère le processus jusqu'à atteindre le nombre d'étages désirés.
  - L'algorithme a été implémenté mais n'est maintenant plus fonctionnel vu que des changements on été fait sur l'algorithme de diffusion, cette piste ayant été abandonnée au vue des croissances exponentielles de l'arbre de probabilité qui demandait des temps de calcul important dés quelques niveaux de génération de l'arbre.


- La réduction de diffusion de prix : 
  - Le second algorithme, bien plus efficace consiste à l'inverse de partir d'un ensemble de diffusions de prix réalisés avec notre modèle probabiliste, et ensuite de réduire la dimension de cet ensemble de données en créant des embranchements pour les scénarios proche au sens d'une certaine métrique, on construit ainsi un arbre de probabilité. L'algorithme fait toujours attention à ce que la diffusion de prix initiale et l'arbre réduit ait la même distribution de probabilité afin de ne pas perdre d'information. 
  - Cet algorithme est implémenté dans le fichier `tree_reducer.py`, et est lancé par le script `launch_red.py`
  - L'algorithme suit une méthode dite de _Backward reduction_, qui rapproche les scénarios les plus proches de façon itérative en ce se rapprochant de plus en plus de la racine.

<p align = center>
<img src =https://github.com/paplessix/mines_strat_gaz_nat/blob/master/img/tree_red_th.PNG?raw=true>
</p>
  - Cela permet d'obtenir une réduction significative du nombre de variable et rend l'optimisation stochastique envisageable :
<p align = center>
<img src =https://github.com/paplessix/mines_strat_gaz_nat/blob/master/img/scen_tree.png?raw=true width = 400><img src = https://github.com/paplessix/mines_strat_gaz_nat/blob/master/img/scen_tree_red.png?raw=true width = 400>
</p>

Nous ne sommes pas allé plus loin, mais cela serait la perspective suivant de notre travail, comment mettre en place même sur ces arbres de scénarios, des algorithmes d'optimisation stochastiques. L'étape suivante est de formaliser la structure de cet arbre, de construire une fonction de coût égale à l'espérance de cet arbre et enfin de proposer une algorithme d'optimisation. 
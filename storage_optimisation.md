# Présentation du module d'optimisation du stockage

_La présente étape consiste à optimiser la gestion d'un stockage de Gaz naturel en supposant que l'on connait parfaitement le prix du Gaz Naturel sur toute une période donnée._
<p align = center>
<img src = https://lh3.googleusercontent.com/proxy/EAl7MyPGy7JZYz_6pmB5Z0T9dtDTi-uzACBbpUUY3co-oXg7iaaqVmeTtTpQcMjLUI18bCDrqhdUPafxY53J0gIBVfa9QcWkx6CPNwnnfjc4WQqyulWa_C-iYMipE4gAeaVLqWYlLS9dvg>
</p>

###

Un stockage de Gaz, est en réalité une cavité saline, qui sert de réservoir tampon pour la consommation de gaz de ville en France. Elles sont une dizaine ayant des volumes et des caractéristiques différentes. Pour un trader, il est possible d'acheter un espace dans cette sorte d'entrepôt, qui lui donne accès à un volume de stockage, de soutirage et d'injection par jour. 

Ces stockage obéissent à un grand nombre de contraintes : 

- Obligation de remplissage : il est nécessaire que les stockages soient quasi-vides en été et quasi plein au début de l'hiver, d'une part pour assurer la maintien de l'intégrité de la structure géologique, mais d'autre part pour assurer la présence de stocks stratégiques au moment de périodes critiques comme l'hiver.

- Contrainte de débit : il est plus simple d'extraire du gaz quand le stockage est plein que quand il est presque vide ( pensez à votre paille dans votre limonade  🍋 ) , et inversement il es plus difficile de remplir le stockage quand il est presque plein.( pensez à votre pompe à vélo et votre pneu 🚲 ) ( contrainte non-linéaire)

- Contraintes de stockage, le volume stocké doit être compris entre le max et le min.  


Une fois le modèle probabilité de diffusion des prix déployé, il est donc possible d'attribuer une valeur potentielle de bénéfice à retirer du stockage. Pour cela on va approximer la valeur de ce stockage en considérant que la stratégie d'injection et soutirage de gaz au jour le jour est parfaite. On va ainsi pouvoir déterminer combien il est possible de récupérer dans le meilleur des cas.

Une diffusion de prix n'étant que la réalisation d'un processus stochastique, il est nécessaire de réaliser l'optimisation sur plusieurs scénarios  pour déterminer la densité de probabilité du profit en sortie, et ainsi déterminer l'espérance du profit atteignable. 

L'esprit général de notre Modélisation - Optimisation sera de considérer que le paramètre à optimiser est la _stratégie du gestionnaire de stockage_, c'est à dire une suite d'ordre d'achat vente pour toute la durée considérée. Ces achats ventes sont représentés par un `np.array` de valeurs entre -1 et 1 qui correspondent au pourcentage de gaz injecté ou soutiré. A partir de ce paramètre on peut calculer le volume à chaque instant par calcul matriciel `numpy`. La fonction à optimiser et elle aussi calculée par calcul `numpy` et correspond au profit sur la période considérée

L'idée suivante est d’implémenter toutes les contraintes sur ces deux paramètres. 

> En France la situation est telle qu'il n'y a pas de coût à l'injection ou au soutirage, il n'y a pas de surcout.

### Plan d'attaque
 
Nous avons décomposé notre en approche en deux étapes majeures : 
1. **[[Modélisation| modèle]] d'un stockage de gaz** : Création d'une classe permettant de représenter le comportement réel d'un stockage de Gaz
2. **[[Optimisation| optimisation]] de ce stockage** : Création d'une classe implémentant l'initialisation des contraintes, ainsi que l'optimisation du stockage

A coté de cela nous avons développé divers scripts qui permettent la simple exécution d'une optimisation `exec.py`, la [[Distribution des calculs| distribution ]] entre des machines `bundle.py`, mais aussi la réduction/création d'arbres  évoquée dans une partie [[Pour aller plus loin| further ]]
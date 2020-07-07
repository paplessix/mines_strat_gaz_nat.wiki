# Présentation du problème

L’approvisionnement en gaz naturel n'est pas assez constant et important pour permettre d'affronter l'hiver uniquement en flux tendu, il est donc nécessaire de faire des réserves avant le début de l'hiver pour permettre l'approvisionnement des foyers français. Pour cela le gaz est stocké dans des stockages souterrains, souvent d'anciennes cavités salines, où il est remisé en attendant sa vente sur le marché de gros ou détail. 

L'état n'est pas le seul intermédiaire pouvant intervenir sur ce marché, et les cavités salines sont mises aux enchères par l'exploitant national qui est Grt gaz et sa filiale  [MyStorEngy](https://www.mystorengy.fr/s/?language=fr). Ainsi un acteur privé que l'on nommera trader a le possibilité d'acheter stocker et revendre du gaz naturel sur le marché de gros et de détails.

Cependant pour répondre à des contraintes géologiques et politiques ce trader est soumis à des contraintes qui l'obligent à vider son stockage presque totalement dans l'été et à le remplir totalement au début de l'hiver, il est donc obligé d'acheter quand les prix sont haut  et de revendre au moment où les prix sont bas. 
 
<p align= center>
<img src = https://github.com/paplessix/mines_strat_gaz_nat/blob/master/img/circuit_gaz.PNG?raw=true>
</p>

Il est donc intéressant pour un trader d'évaluer la plus value possible qu'il peut faire en investissant dans un stockage pour connaitre le montant maximal investissable lors d'une vente aux enchères. Et donc pouvoir espérer faire à terme une plus-value.

#### Solution
Pour cela on s'attachera à proposer à ce trader une solution de bout en bout qui permet d'évaluer la valeur de son stockage. On essaiera de déterminer la valeur d'un stockage à partir de la stratégie optimale à adopter sur une possible évolution des prix. L'espérance d'une telle méthode permettra de déterminer le profit que l'on peut espérer faire. 

<p align= center>
<img src = https://github.com/paplessix/mines_strat_gaz_nat/blob/master/img/plan.png?raw=true>
</p>

Ce travail se répartira en 3 parties : 

1. Création d'un module qui récupère les données de stockage de gaz sur le site de Powernext ( Opérateur de marché ). Cf. [Module 1](https://github.com/paplessix/mines_strat_gaz_nat/wiki/WebScraper)
2. Création d'un module qui crée une diffusion de prix ensemble de réalisations d'un processus stochastique de l'évolution des prix Cf. [Module 2](https://github.com/paplessix/mines_strat_gaz_nat/wiki/Diffusion_prix)
3. Création d'un module d'optimisation qui optimise la stratégie de gestion du stockage étant donnée une évolution de prix. Cf. [Module 3](https://github.com/paplessix/mines_strat_gaz_nat/wiki/storage_optimisation)
4. En parallèle de ça on comptera une web app qui permettra de synthétiser et de visualiser tous les résultats intermédiaires et finaux. 
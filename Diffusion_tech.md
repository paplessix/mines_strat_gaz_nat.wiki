<p align =center>
<img src = https://eqrc.co.uk/wp-content/uploads/2015/10/stochastic-calculus.jpg width = 100%>
</p>

# Aspects techniques du module de diffusion de prix

Détail de la section:
- Définition propre du cadre mathématique dans lequel on travaille, le prix spot, le forward
- Introduction rapide aux processus stochastiques : quels modèles pour l'évolution du prix du gaz naturel? 
- Une discussion autour de l'implémentation algorithmique et les difficultées rencontrées
- Un retour sur l'utilisation de méthodes de machine learning pour la prédiction, ce qu'il aurait fallu construire pour avoir des algorithmes prédictifs à la hauteur

## Définition du cadre mathématique
On note $S(t)$ le prix spot du gaz naturel à l'instant t. $S : \Re^{+} \longrightarrow \Re^{+}$. On note $F(t, T)$ le prix forward, c'est à dire la valeur d'un contrat à l'instant $t$ pour une maturation (date de livraison pour les commodités) $T$. $F: \Re^{+}x\Re^{+} \longrightarrow \Re^{+}. On trouve alors pleins de relations possibles entre $S(t)$ et $F(t, T)$ dans les articles publiés autour de cette problématique. Celles-ci dépendent d'hypothèses ou de choix de modélisations. Par exemple, une première relation envisageable est $\lim_{t \rightarrow T} F(t, T) = S(T)$. C'est à dire que la valeur d'un contrat forward tend vers le prix spot au tend de maturation du contrat. On pourra utiliser cette hypothèse pour régir des dynamiques d'évolution de prix spot en utilisant la connaissance du prix forward proche du temps de maturation. En effet, le prix forward établi pour un contrat maturant sous peu apporte de l'information vis à vis de l'évolution possible du prix spot dans les quelques jours à venir. 
Il y a aussi d'autres modèles qui formalise ce concept d'une façon différente mais qui utilisent un cadre mathématique et des outils sophistiqués qu'il ne serait pas intéressant d'aborder ici.

On mentionnera juste l'existence du modèle de Gibson-Schwartz qui est très proche de celui mis en oeuvre finalement, à ceci près que le modèle GS utilise des facteurs légèrement différents pour le processus stochastique

## Un modèle simple pour l'évolution du prix spot
$$  \boxed{dS(t)^{s/w} = \alpha^{s/w}(Y_{S}(t) - S(t)^{s/w})dt + \sigma_{S}^{s/w}dW(t)^{s/w}}$$

Paramètres : $\alpha^{s/w}$ - retour à la moyenne ou retour au forward 

$Y_{S}(t)$ - Moyenne long terme ou $F(t, t+\tau)$ avec $\tau = 1 \text{ mois}$

$\sigma_{S}^{s/w}dW(t)^{s/w}$ - volatilité et mouvement brownien 

Il s'agit ici d'utiliser des caractéristiques du marché de gaz naturel obtenu à partir des données du WebScraping [[Module de WebScraping|WebScraper]] pour pouvoir ensuite utiliser l'équation ci-dessus. On voit la combinaison de deux termes principaux, une terme de retour à la moyenne ou retour ou au forward qui permet d'orienter l'évolution du prix spot vers une certaine valeur. La vitesse de ce retour à la moyenne ou au forward se régule par le paramètre de retour à la moyenne ou au forward qui se calcule aussi sur les données historiques.

## Implémentation algorithmique


## Utilisation du machine learning

Nous avons essayé de mettre en oeuvre une régression à l'aide d'un algorithme de machine learning supervisé (Random Forest). Cette régression utilise des features créés à patir des données historiques, avec les moyennes sur les précédents mois, les volatilités, les retours à la moyenne. Seulement, notre implémentation ne permettait pas d'incorporer des variables exogènes au système ce qui diminue grandement l'utilité du machine learning pour effectuer une prédiction de prix. Notons aussi la différence de lexique importante, les algorithmes de machine learning permettraient (avec les bonnes données) d'effectuer des prédictions plus ou moins précises du prix spot sur les jours à venir. Cependant, de par la nature aléatoire des processus stochastiques étudiés il est plus intéressant de générer un ensemble de diffusion de prix avec des scénarios respectant une même évolution 'macro' mais qui empruntent des chemins parfois très différent grâce à l'introduction d'un mouvement brownien dans la dynamique d'évolution du prix spot.
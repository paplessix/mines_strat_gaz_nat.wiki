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
On note $S(t)$ le prix spot du gaz naturel à l'instant t. $$S : \Re^{+} \longrightarrow \Re^{+}$$. On note $F(t, T)$ le prix forward, c'est à dire la valeur d'un contrat à l'instant $t$ pour une maturation (date de livraison pour les commodités) $T$. $F: \Re^{+}x\Re^{+} \longrightarrow \Re^{+}. On trouve alors pleins de relations possibles entre $S(t)$ et $F(t, T)$ dans les articles publiés autour de cette problématique. Celles-ci dépendent d'hypothèses ou de choix de modélisations. Par exemple, une première relation envisageable est $\lim_{t \rightarrow T} F(t, T) = S(T)$
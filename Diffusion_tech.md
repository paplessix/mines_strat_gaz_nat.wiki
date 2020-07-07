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

L'utilisation se fait au travers de la classe `DiffusionSpot` définie dans le script `NewDiffusion.py`. 
Cette classe est dotée de nombreuses fonctions facilitant l'utilisation des données, l'utilisation des dates et les fonctions permettant la diffusion de prix spot. Le détail de chaque fonction se trouve dans la documentation de la classe, accessible via l'attribut `__doc__` pour chacune de ces fonctions. On détaillera brièvement certaines d'entre elles lors de l'explication des scripts d'exécution.

Il y a aussi quatres scripts `exec.py`, `exec2.py`, `exec3.py` et `execRF.py` qui illustrent la bonne utilisation de la classe DiffusionSpot dans quatres scénarios différents et avec un prétraitement lorsque nécessaire.

- `exec.py`: path 1 et path 2 correspondent aux paths locaux des fichiers spots et forward récupérés avec le module 1. Ce script implémente une diffusion autour d'une courbe de forward issue à la date de début de la simulation. Ainsi, au premier jour de la simulation on prend les forwards donnés pour les quatres mois à venir et on effectue une diffusion du prix spot autour de ces forwards fixes. 
  - Le script nécessite de définir 5 dates. start_date_long et end_date_long définissent la période sur laquelle on estime les paramètres à long terme. Ici ils ne sont pas définis car pas nécessaires, on estime seulement la volatilité été/hiver (le marché du gaz naturel exhibant de fortes caractéristiques saisonnières) sur une période courte, définie par start_date et end_date. 
  - La diffusion est effectuée entre end_date et end_date_sim. **En sortie** : Deux graphiques, un avec les diffusions spot l'autre avec la moyenne de ces diffusions comparée avec les forwards pour vérifier que la diffusion se fait bien autour de ces derniers. Un csv avec les 100 diffusions spots et la moyenne des scénarios. On utilise les fonctions `multiple_price_scenarios` et `show_multiple`.

- `exec2.py`: On utilise ici uniquement un historique de prix spot et pas de forward (avec un peu de formattage préalable). L'historique utilisé est Power_next_spot, placé dans le répertoire Diffusion_prix également. L'idée est de faire une diffusion de prix autour d'une moyenne à long terme qui elle même change à chaque pas en fonction de la volatilité long terme observée sur les données historiques. 
  - On défini 5 dates, les dates pour les paramètres à estimer sur le long terme, le court terme et puis la date de la fin de simulation (le début étant pris comme la dernière date utilisée pour l'estimation des paramètres court terme).
  - en créant notre objet diff on fait bien attention à préciser forward_diffusion=False pour spécifier notre intention de faire une diffusion autour d'une moyenne long terme et non pas d'un forward diffusant ou pas.
  - number_of_diffusion correspond au nombre de scénarios voulus
  - On affiche trois graphiques. Le premier est celui des diffusions. Le deuxième illustre la moyenne long terme qui varie à cause de la volatilité long terme. On y affiche aussi la moyenne des scenarios de diffusion pour vérifier que ceux-ci se rapprochent bien de cette moyenne long terme. Le troisième compare l'évolution réellement observée du prix spot avec un des scénari.
  - On écrit aussi un csv contenant toutes ces diffusions `Diffusion_model_fixed_forward` qui ont été effectuées à l'aide de `multiple_price_scenarios`

- `exec3.py`: On revient vers les données obtenues grâce au module 1. Au lieu de faire une diffusion autour d'un forward fixe pris sur le premier jour de la simulation on va faire une diffusion de prix forwards. La courbe des forwards considérés est systématiquement sur les quatres mois à venir. En reprennant les notations précédentes, on considère $F(t, t + \tau) = F(t, T)$ qu'on renote $F(t, \tau)$. Ainsi la deuxième variable n'est plus le temps de maturation du contrat forward en absolu mais un *temps à maturation* qui est *Mois+1, Mois+2, Mois+2, Mois+4* pour notre base de données. Nous avons maintenant quatre fonctions à une variable $F(t, \tau_{1})$, $F(t, \tau_{2})$, $F(t, \tau_{3})$ et $F(t, \tau_{4})$.  On effectue une diffusion de prix sur chacune de ces fonctions. 
    - Les dates comme précedemment
    - Création de l'objet diff
    - Génération d'une diffusion de prix forward avec un prix spot généré à chaque étape autour du forward. La fonction `pilipovic_dynamic_forward_simple` s'en charge. On ne fait dans cette fonction la diffusion que de $F(t, \tau_{1})$ car le prix spot qui nous intéresse généré à chaque étape est calculé autour de ce prix au mois+1. 
    - Itère cette fonction 1000 fois et en rangeant le résultat dans un fichier csv `Diffusion_model_dynamic_forward`
    - Génération d'une diffusion de prix forward avec de multiples scénarios spot sur les quatre mois suivants calculés à chaque étape. C'est à dire qu'au jour t, ayant diffusé nos quatres fonctions forward on a accès à une estimation des forwards pour les quatres mois à venir. De multiples scénarios de prix spot sont ensuite générés à partir de ces forwards estimés au jour t. Le lendemain au jour t+1 la diffusion de forward a donnée de nouvelles estimations pour les forwards sur les quatres mois à venir. Ainsi, on génère de nouveaux scénarios spots.
    - Le résultat de `pilipovic_dynamic_forward_multiple` est donc quatre diffusion des forwards entre end_date et end_date_sim et un dictionnaire. Les clés de ce dictionnaire étant chaque jour de la simulation et les valeurs associées des tableaux contenant les **m** scénarios de spot sur les quatres mois suivants chaque date.
    - On affiche deux graphiques par souci de clarté, le deuxième est un exemple de diffusion des quatres forwards avec temps à maturation fixé. Le premier est un exemple d'une des 1000 itérations de pilipovic_dynamic_forward_simple.

- `execRF.py`: Changement d'approche. Au lieu de considérer l'évolution du prix spot avec des formules stochastiques il s'agit d'implémenter des algorithmes de machine learning de prédiction. On en discute ci-dessous.


## Utilisation du machine learning

Nous avons essayé de mettre en oeuvre une régression à l'aide d'un algorithme de machine learning supervisé (Random Forest). Cette régression utilise des features créés à patir des données historiques, avec les moyennes sur les précédents mois, les volatilités, les retours à la moyenne. Seulement, notre implémentation ne permettait pas d'incorporer des variables exogènes au système ce qui diminue grandement l'utilité du machine learning pour effectuer une prédiction de prix. Notons aussi la différence de lexique importante, les algorithmes de machine learning permettraient (avec les bonnes données) d'effectuer des prédictions plus ou moins précises du prix spot sur les jours à venir. Cependant, de par la nature aléatoire des processus stochastiques étudiés il est plus intéressant de générer un ensemble de diffusion de prix avec des scénarios respectant une même évolution 'macro' mais qui empruntent des chemins parfois très différent grâce à l'introduction d'un mouvement brownien dans la dynamique d'évolution du prix spot.
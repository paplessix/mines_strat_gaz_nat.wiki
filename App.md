# Présentation de la WebApp


Pour héberger localement la WebApp, il suffit d'entrer dans un terminal la commande:
```
python app.py
```
La WebApp est alors accessible à l'adresse localhost:8050 .

Elle est subdivisée en composants présentant les résultats des différents modules.

## Composant 1: Données historiques

Ce composant présente les données obtenues grâce au module de WebScraping et se décompose en deux onglets: un premier pour les prix spots historiques, un  second pour les prix forward historiques.

## Composant 2: Scénario de diffusion de prix et stratégie d'optimisation associée

Ce composant présente au hasard un scénario de diffusion de prix généré par le module 2. Il présente aussi la stratégie d'injection/soutirage qui optimise le profit d'un acteur possédant un stockage correspondant à ce scénario de diffusion de prix.
On peut vérifier que cette stratégie est conforme à la législation en vigueur et aux capacités journalières d'injection/soutirage du stockage considéré en faisant apparaître le tunnel des stratégies admissibles (cliquer sur tunnel min / tunnel max dans la légende).

## Composant 3: Profits générés

Ce composant présente une boite à moustache des profits générés lors des différents scénarii envisagés. Le profit correspondant à la stratégie actuellement présentée par le composant 2 est mis en valeur dans le composant 3.
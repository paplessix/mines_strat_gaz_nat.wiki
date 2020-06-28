<p align =center>
<img src = https://www.theindianwire.com/wp-content/uploads/2018/10/Stock-Market.jpg width = 100%>
</p>

# Présentation du module de Diffusion de Prix

Le module `Diffusion_prix` a pour objectif de génerer des diffusions de prix spot à partir des données récupérées dans le module scrap_saver. En utilisant les historiques de prix spot et forwards sur différents marchés de gaz naturel (PEG en France) pour estimer certaines caractéristiques du marché en question, le module permet de faire tourner plusieurs modèles de diffusion de prix. On entend par diffusion de prix un ensemble de scénarios décrivant l'évolution du prix spot pour une durée déterminée. L'utilisation du mot de diffusion fait référence à la modélisation mathématique de l'évolution du prix qui inclue un mouvement brownien pour prendre en compte le caractère aléatoire du marché. Cette 'marche aléatoire' du prix ressemble à celle rencontrée dans le phénomène physique de diffusion de particules...

Il y a essentiellement trois méthodes (une quatrième qui n'a pas aboutit par manque de temps) qui ont été mises en place pour effectuer ces diffusion de prix, elles reposent toutes sur la même théorie mathématique et utilisent différentes caractéristiques du marché: 
- Une diffusion autour de foward fixe
- Une diffusion autour d'une moyenne long terme
- Une diffusion de forward à laquelle on associe chaque jour de multiples scénarios
- Une implémentation de régression Random Forest qui peut être utilisée pour générer des scénarios d'évolution de prix (pas aboutit)

**Utilisation**

Chaque méthode de diffusion de prix est accompagnée d'un scipt d'exécution (`exec.py`, `exec2.py`, `exec3.py`, `execRF.py`). Un simple appel dans le terminal de ces scripts permet de génerer des courbes associées à la diffusion de prix et de créer un fichier .csv avec les simulations. 
> ⚠️ Le path défini par défaut est relatif et écrit les fichiers dans un répertoire `Data/diffusion`. Le script utiliser aussi des fichiers d'historique de prix accessibles dans /Data. Il en suit qu'une bonne utilisation de ces scripts nécessite d'avoir bien cloné l'intégralité du repo.

> ⚠️ Les dates de début et de fin de simulation ainsi que les dates d'estimation des carctéristiques du marché sont définies dans les scripts exec, il faut donc modifier directement les scripts si  l'on souhaite effectuer la diffusion de prix sur une autre plage de temps. 



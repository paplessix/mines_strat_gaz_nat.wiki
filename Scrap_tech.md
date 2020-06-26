# Présentation des aspects Techniques du module de WebScraping

### Plan d'attaque
Lorsque l'on s'intéresse à la structure générale du site, on comprend comment l'on va s'attaquer à l'extraction des données : Le contenu est divisé en quatre ou cinq blocs, contenant chacun un graphique et une barre d'onglet permettant d'afficher les données du marché intéressant. 

Cependant le principal problème est que les données ne sont pas stockées en propre dans le code du site, mais sont acquises par une requête d'un script `JavaScript` à une base de donnée extérieure au site.Cela a plusieurs effets : 
- Il est  nécessaire de se rapprocher le plus possible du comportement utilisateur, car il faut pouvoir naviguer entre les onglets internes et faire bouger la souris pour charger les données intéressantes. On utilise ensuite un Parser pour extraire les données nous intéressant. 
- Le chargement d'une page est unique (au début), une nouvelle requête n'entraine pas de changements dans la structure interne, il est donc impossible d'implémenter des EventListeners. Le processus a donc été délibérément ralenti pour pouvoir s'adapter à toutes les connexions internets pas trop lentes. On privilégiera aussi un système d'écriture non destructif.   

### Difficulté

Dans le cadre de la lecture d'un Graphe, il est nécessaire de pouvoir passer la souris au dessus de la courbe pour avoir accès aux valeurs de prix à cet instant. Cependant les positions des points d'intérêt est exprimé dans un repère dont on ne connait pas exactement l'origine. Un parcours des positions de ses points ne permettait pas d'accéder à toutes les données, vu que la précision trop peu importante faisait que souvent le curseur visait deux fois de suite un même point.

Pour pallier à ce problème nous avons accepté de sacrifier un peu de l'efficacité de l'algorithme en faisant se déplacer le curseur depuis la limite gauche du graphe, jusque la limite droite avec un pas inférieur à la distance entre deux points. Ainsi nous sommes certains d'accéder à tous les points. 

####
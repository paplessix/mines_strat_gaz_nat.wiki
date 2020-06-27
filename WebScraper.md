<p align =center>
<img src = https://www.agefi.fr/sites/agefi.fr/files/styles/w_1900/public/styles/panoramique/public/images/2019/01/gai1903_visuel.jpg?itok=Z7Y2gqcO width = 100%>
</p>

# Présentation du module de Web Scraping 

Le module `scrap_saver` a deux fonctions : initialiser la Base de données et updater la Base de données à partir des données issue du site Powernext.

- `https://www.powernext.com/fr/donnees-de-marche-sur-les-produits-spot` pour les prix Spots
- `https://www.powernext.com/fr/donnees-de-marche-sur-les-produits-futures` pour les prix Forwards

> Mais que sont les prix **Spots** et **Forward** ? Les prix spots, sont les prix pour un contrat de vente qui a effet le jour le lendemain même, quand les prix forward sont les prix pour des contrats longues durées, des contrats qui peuvent avoir échéance au mois +1, mois +2, mois +4 ... 

Pour l'étude des marchés du Gaz Naturel, il est nécessaire de se procurer des données historiques sur l'évolution des prix au fil des ans. Quand aux US les prix spots sont facilement trouvable sur internet, et sont rendus publiques par les différentes agences gouvernementales, avoir accès à un historique complet européen demande de souscrire à un abonnement coûteux.

Nous avons donc mis en place un module qui enrichit de façon itérative, une base de donnée de prix Spots et Forwards, en automatisant la collecte de données sur le site Powernext, site des bourses aux GNL en Europe. Ce site affiche à un jour J les données pour le mois précédent. Ce module construit la base de données et la complète, à chaque lancement de l'algorithme, avec les données qu'il n'a pas encore enregistrées.



### Utilisation
Le Module est lancé par appel dans le terminal de la commande :
```
python strat_gaz/scrap/scrap_saver.py -d data_directory -p Product_type -s Specific_Market
```
- Où `-d/--directory` correspond à la position relative du fichier d'enregistrement des données
- Où `-p/--product` correspond au type de produit dont on désire la mise à jour, rentrer  `spot` ou `forward`, sinon les deux par défaut
- Où `-s/--specific` correspond au marché désiré. On peut utiliser un des acronymes disponibles sur **[[Powernext|https://www.powernext.com/fr/donnees-de-marche-sur-les-produits-spot`]]**. 
  - Exemple `PEG` correspond au marché français. 
- L'appel avec `-h / --help` permet d'afficher l'aide.

> ⚠️ Attention il est nécessaire de posséder une version de chrome compatible avec le driver utilisé. Cf le site adhoc de [[Google|https://chromedriver.chromium.org/]]

> ⚠️ Attention le site de Powernext est souvent Down autour de 19h30, ce qui correspond à l'heure où ils mettent à jour leurs données.

**L'intégralité des prix spots et forwards extraits de Powernext depuis sur le projet sont disponibles à la visualisation dans la Web_App**

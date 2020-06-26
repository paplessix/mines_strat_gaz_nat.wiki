# Présentation du module de Web Scraping 

Le module `scrap_saver` a deux fonctions : initialiser la Base de données et updater la Base de données à partir des données issue du site Powernext.

- `https://www.powernext.com/fr/donnees-de-marche-sur-les-produits-spot` pour les prix Spots
- `https://www.powernext.com/fr/donnees-de-marche-sur-les-produits-futures` pour les prix Forwards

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

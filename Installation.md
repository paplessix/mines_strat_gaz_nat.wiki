# Installation

_Guide pour expliquer comment se faire une install du repository_

1. Installer le repository en tapant en invite de commande :
```
git clone https://github.com/paplessix/mines_strat_gaz_nat.git
```
2. Créer un environnement virtuel python, `Python = 3.7`
```
conda create env -m strat_gaz
```
3. Installer les packages utiles aux modules. 
```
pip install -r requirements.py
```
4. Configurer l'environnement développeur en lançant la commande suivante à la racine du repository
```
pip install -e .
```
# Présentation du module d'optimisation. 

L'optimisation est assurée par le module `Optimizer` de `storage_optimisation/Optimizer.py`.

Celui-ci est en charge de calculer la fonction de coût associé au stockage. Celle-ci est définie comme le produit scalaire entre le vecteur des opérations au jour le jour, et le vecteur des prix spots. Nous sommes donc dans un problème d'optimisation de programmation linéaire.
où le vecteur des opérations est le vecteur correspondant à l'attribut `evolution` de notre stockage, c'est à dire le pourcentage du volume max échangé chaque jour (algébriquement), et le vecteur des prix est le vecteur de tous les prix sur la période de temps considérée. 

Un Benchmark montre que le coût de calcul augmente fortement plus les périodes considérées sont longues. Ainsi compter 100s pour une optimisation sur une année :
<p align = center>
<img src =https://github.com/paplessix/mines_strat_gaz_nat/blob/master/img/benchmark.png?raw=true>
</p>

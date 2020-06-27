# Présentation du module d'optimisation. 

L'optimisation est assurée par le module `Optimizer` de `storage_optimisation/Optimizer.py`.

Celui-ci est en charge de calculer la fonction de cout associé au stockage. Celle-ci est définie par
$$
f(x) = V_{max}.<x|p>
$$
où $x$ est le vecteur correspondant à l'attribut `evolution` de notre stockage, c'est à dire le pourcentage du volume max échangé chaque jour (algébriquement), et $p$ est le vecteur de tous les prix sur la période de temps considérée. 

Un Benchmark montre que le cout de calcul augmente fortement plus les périodes considérées sont longues. Ainsi compter 100s pour une optimisation sur une année. 

![alt text](img/benchmark.png)

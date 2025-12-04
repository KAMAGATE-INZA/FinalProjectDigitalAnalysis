# Comparaison des Méthodes Numériques pour la résolution d'EDO (Equation différentielle Ordinaire)

**Auteur :** Kamagaté Inza

**Date :** 4 Décembre 2025

---

## 1. Introduction et Problème Type

Ce rapport analyse la stabilité et la précision de trois méthodes numériques pour résoudre le problème de Cauchy suivant, illustré dans les exemples fournis :

$$
\begin{cases}
    y'(t) = \pi \cos(\pi t) \cdot y(t) \\
    y(0) = 1
\end{cases}
$$

La solution exacte, représentée en **bleu** sur les graphiques, est la fonction périodique :

$$
y(t) = e^{\sin(\pi t)}
$$

Cette fonction oscille entre $e^{-1} \approx 0.36$ et $e^{1} \approx 2.71$. C'est un excellent test car la dérivée change de signe et de grandeur rapidement.

## 2. La Méthode d'Euler (Ordre 1)

### 2.1 Principe
La méthode d'Euler est l'approche la plus basique : $y_{n+1} = y_n + h f(t_n, y_n)$. Elle approxime la courbe par sa tangente.

### 2.2 Analyse Graphique

![Euler avec un pas h=0.15](ode_euler_015.png)

**Observation :** Même avec un pas relativement petit ($h=0.15$), la méthode d'Euler (en rouge) "décroche" rapidement.

* On observe un **retard de phase** systématique : les pics rouges arrivent après les pics bleus.
* L'erreur s'amplifie avec le temps : la méthode a du mal à suivre les virages serrés de la sinusoïde. C'est caractéristique d'une convergence lente en $O(h)$.

## 3. La Méthode de Heun (Ordre 2)

### 3.1 Principe
Heun améliore Euler en moyennant la pente au début et une pente estimée à la fin de l'intervalle (schéma prédicteur-correcteur).

### 3.2 Analyse de la stabilité selon le pas

![Heun avec un pas grossier h=0.5](ode_heun_050.png)

Avec $h=0.5$, la méthode est **instable**. Le pas est si grand qu'il saute par-dessus les vallées de la fonction, créant un comportement chaotique qui ne ressemble plus du tout à la solution.

![Heun avec un pas fin h=0.15](ode_heun_015.png)

Avec $h=0.15$, la correction est spectaculaire par rapport à Euler (qui utilisait le même pas). La courbe rouge colle presque parfaitement à la bleue. L'erreur est en $O(h^2)$, ce qui offre un bien meilleur rapport précision/effort.

## 4. La Méthode de Runge-Kutta 4 (Ordre 4)

### 4.1 Principe
RK4 sonde la dérivée à 4 endroits différents du pas $h$ pour calculer une moyenne pondérée très précise. C'est le standard de l'industrie.

### 4.2 Robustesse et Précision

![RK4 avec un pas grossier h=0.5](ode_rk4_050.png)

**Comparaison frappante :** Là où Heun explosait totalement avec $h=0.5$ (voir Figure 2), RK4 parvient à garder la forme générale de la courbe, bien que grossièrement (triangle). Cela démontre la grande robustesse de RK4.

![RK4 avec un pas moyen h=0.3](ode_rk4_030.png)

Dès $h=0.3$, RK4 devient très précise, alors que Heun aurait encore des erreurs visibles à ce niveau.

![RK4 avec un pas très fin h=0.06](ode_rk4_006.png)

Avec ce pas fin, l'erreur est de l'ordre de $10^{-6}$ ou moins. Visuellement, les points rouges et la ligne bleue sont indiscernables.

## 5. Conclusion Générale

| Méthode | Ordre | Stabilité | Coût Calcul |
| :--- | :---: | :--- | :--- |
| **Euler** | 1 (Faible) | Mauvaise | 1 évaluation / pas |
| **Heun** | 2 (Moyen) | Moyenne | 2 évaluations / pas |
| **Runge-Kutta 4** | 4 (Excellent) | Excellente | 4 évaluations / pas |

L'analyse visuelle confirme la théorie :

1. Pour une esquisse rapide, **Euler** suffit mais reste risqué.
2. Pour un bon compromis, **Heun** est efficace si le pas n'est pas trop grand.
3. Pour de la simulation précise, **RK4** est indispensable. Elle permet d'utiliser des pas plus grands (donc moins d'étapes totales) pour une précision supérieure.
# PI-DeepONet 3D — Étude de faisabilité (*Proof of Concept*)

Cette étude constitue une preuve de concept (*Proof of Concept*) illustrant la capacité d'un modèle **PI-DeepONet** tridimensionnel, une fois entraîné, à prédire quasi instantanément la réponse thérapeutique pour **500 schémas de doses distincts** (par exemple de `0` à `200 mg/m²/jour`).

## Portée et nuances de la modélisation 3D

* **Ce qui est déjà en 3D :**
  * L'équation aux dérivées partielles (EDP) de type Fisher calcule le laplacien en trois dimensions spatiales ($\frac{\partial^2 u}{\partial x^2} + \frac{\partial^2 u}{\partial y^2} + \frac{\partial^2 u}{\partial z^2}$) ainsi que l'évolution dans le temps ($\frac{\partial u}{\partial t}$).
  * Le réseau tronc (*trunk*) reçoit quatre entrées `(x, y, z, t)` et peut donc évaluer la concentration tumorale en n'importe quel point de l'espace 3D à tout instant.

* **Limites de la 3D dans ce prototype :**
  * **Condition initiale à `t = 0` :** elle est calculée par interpolation à partir de capteurs placés uniquement le long de l'axe `x` ; elle ne varie donc pas selon `y` et `z` à l'instant initial.
  * **Graphiques d'évaluation :** les courbes sur les 500 doses sont tracées en un seul point central `(0.5, 0.5, 0.5)` au cours du temps, plutôt que sur l'ensemble du volume 3D.

## Résultats principaux

* L'analyse des dix scénarios les plus performants (*top 10*) indique que l'efficacité thérapeutique maximale (concentration tumorale finale la plus faible) est associée aux doses les plus élevées.
* Bien que cohérent sur le plan intuitif au regard du modèle d'équation considéré, ce résultat demeure **inapplicable en pratique clinique à ce stade**, faute de prise en compte des limites de tolérance, de la toxicité et des contraintes biologiques propres au patient.

## Visualisations

* **Évolution des fonctions de perte (*loss*)** : suivi de la perte totale, de la perte physique (résidu de l'EDP) et de la perte sur la condition initiale au fil des époques.

![Évolution des fonctions de perte](loss_plots.png)

* **Concentration sur 500 doses** : évolution temporelle de la concentration tumorale au centre du domaine pour 500 doses graduées.

![Concentration sur 500 doses](concentration_500_doses_gradient.png)

* **Top 10 des doses** : comparaison des dix doses conduisant aux concentrations tumorales finales les plus faibles.

![Top 10 des doses](top10_doses.png)

## Perspectives et prochaines étapes

Les travaux futurs viseront à intégrer des contraintes physiologiques et cliniques additionnelles afin d'accroître le réalisme biologique des prédictions :

* **Toxicité** (seuils de tolérance et toxicité limitante) ;
* **Microenvironnement tumoral** ;
* **Données d'imagerie par résonance magnétique (IRM)** ;
* **Données omiques**.

## Remarque méthodologique

Toutes les méthodes implémentées dans cette première version n'ont pas vocation à être conservées dans le modèle final. Ce prototype sert avant tout à valider l'approche : il met en évidence l'aptitude du **PI-DeepONet** à généraliser à **500 nouvelles doses**, avec un gain notable d'efficacité computationnelle et de rapidité par rapport aux méthodes numériques conventionnelles.

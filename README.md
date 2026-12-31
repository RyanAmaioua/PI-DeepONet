# PI-DeepONet 3D : étude de faisabilité (preuve de concept)

Cette étude constitue une preuve de concept (*Proof of Concept*) illustrant la capacité d'un modèle PI-DeepONet tridimensionnel, une fois entraîné, à prédire quasi instantanément la réponse thérapeutique pour 500 doses distinctes (par exemple, de `0` à `200 mg/m²/jour`).

## Portée et limites de la modélisation 3D

* **Éléments déjà en 3D :**
  * L'équation aux dérivées partielles (EDP) de type Fisher fait intervenir le laplacien en trois dimensions spatiales ($\frac{\partial^2 u}{\partial x^2} + \frac{\partial^2 u}{\partial y^2} + \frac{\partial^2 u}{\partial z^2}$) ainsi que l'évolution temporelle ($\frac{\partial u}{\partial t}$).
  * Le réseau tronc (*trunk*) reçoit quatre entrées `(x, y, z, t)` et peut donc évaluer la concentration tumorale en tout point de l'espace 3D et à tout instant du domaine d'étude.

* **Limites de la 3D dans ce prototype :**
  * La condition initiale à `t = 0` est calculée par interpolation à partir de capteurs placés uniquement le long de l'axe `x` ; elle ne varie donc pas selon `y` et `z`.
  * Les courbes d'évaluation pour les 500 doses sont tracées au cours du temps en un seul point central `(0.5, 0.5, 0.5)`, et non sur l'ensemble du volume 3D.

## Résultats principaux

* L'analyse des dix scénarios les plus performants (top 10) indique que l'efficacité thérapeutique maximale (concentration tumorale finale la plus faible) est associée aux doses les plus élevées.
* Bien que ce résultat soit cohérent avec le modèle considéré, il demeure inapplicable en pratique clinique à ce stade, faute de prise en compte des limites de tolérance, de la toxicité et des contraintes biologiques propres au patient.

## Visualisations

* **Évolution des fonctions de perte (*loss*)** : suivi de la perte totale, de la perte physique (résidu de l'EDP) et de la perte sur la condition initiale au fil des époques.

![Évolution des fonctions de perte](loss_plots%20%281%29.png)


* **Concentration pour 500 doses** : évolution temporelle de la concentration tumorale au centre du domaine pour 500 doses graduées.

![Concentration pour 500 doses](concentration_500_doses_gradient%20%281%29.png)

* **Top 10 des doses** : comparaison des dix doses conduisant aux concentrations tumorales finales les plus faibles.

![Top 10 des doses](top10_doses.png)

## Perspectives

Les travaux futurs viseront à accroître le réalisme biologique des prédictions en intégrant des contraintes et des données supplémentaires :

* toxicité (seuils de tolérance et toxicité dose-limitante) ;
* microenvironnement tumoral ;
* données d'imagerie par résonance magnétique (IRM) ;
* données omiques.

## Remarque méthodologique

Les méthodes implémentées dans cette première version n'ont pas toutes vocation à être conservées dans le modèle final. Ce prototype sert avant tout à valider l'approche : il vise à montrer l'aptitude du PI-DeepONet à généraliser à 500 doses, avec un gain de rapidité par rapport aux méthodes numériques conventionnelles.

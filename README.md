# PI-DeepONet 3D — Étude de faisabilité (*Proof of Concept*)

Cette étude constitue une preuve de concept (*Proof of Concept*) illustrant la capacité d'un modèle **PI-DeepONet** tridimensionnel, une fois entraîné, à prédire quasi instantanément la réponse thérapeutique pour **500 schémas de doses distincts** (par exemple de `0` à `200 mg/m²/jour`).

## Portée et nuances de la modélisation 3D
* **Ce qui est déjà en 3D :**
  * L'équation aux dérivées partielles (EDP) de type Fisher calcule explicitement le laplacien tridimensionnel ($\frac{\partial^2 u}{\partial x^2} + \frac{\partial^2 u}{\partial y^2} + \frac{\partial^2 u}{\partial z^2}$) couplé à l'évolution temporelle ($\frac{\partial u}{\partial t}$).
  * Le réseau tronc (*trunk*) prend en entrée quatre coordonnées spatio-temporelles `(x, y, z, t)` et peut donc évaluer la solution en tout point d'un domaine 3D au cours du temps.
* **Limites actuelles sur la 3D dans ce PoC :**
  * À `t = 0`, la condition initiale est interpolée à partir d'un nombre limité de capteurs le long d'un seul axe (`x`), ce qui la rend uniforme selon `y` et `z` dans cette première version plutôt que définie comme un volume 3D complexe.
  * Les courbes d'évaluation sur les 500 doses sont extraites en un point central fixe (`(0.5, 0.5, 0.5)`) au fil du temps, sans exploiter encore l'ensemble du volume spatial dans les graphiques fournis.

## Résultats principaux
* L'analyse des dix scénarios les plus performants (*top 10*) indique que l'efficacité thérapeutique maximale (concentration tumorale finale la plus faible) est associée aux doses les plus élevées.
* Bien que cohérent sur le plan intuitif au regard du modèle d'équation considéré, ce résultat demeure **inapplicable en pratique clinique à ce stade**, faute de prise en compte des limites de tolérance, de la toxicité et des contraintes biologiques propres au patient.

## Visualisations prévues
* **Évolution des fonctions de perte (*loss*)** (`loss_plots.png`) : suivi de la perte totale, de la perte physique (résidu de l'EDP) et de la perte sur la condition initiale au fil des époques.
* **Concentration sur 500 doses** (`concentration_500_doses_gradient.png`) : évolution temporelle de la concentration tumorale au centre du domaine pour 500 doses graduées.
* **Top 10 des doses** (`top10_doses.png`) : comparaison des dix doses conduisant aux concentrations tumorales finales les plus faibles.

## Perspectives et prochaines étapes
Les travaux futurs viseront à intégrer des contraintes physiologiques et cliniques additionnelles afin d'accroître le réalisme biologique des prédictions :

* **Toxicité** (seuils de tolérance et toxicité limitante) ;
* **Microenvironnement tumoral** ;
* **Données d'imagerie par résonance magnétique (IRM)** ;
* **Données omiques**.

## Remarque méthodologique
Toutes les méthodes implémentées dans cette première version n'ont pas vocation à être conservées dans le modèle final. Ce prototype sert avant tout à valider l'approche : il met en évidence l'aptitude du **PI-DeepONet** à généraliser à **500 nouvelles doses**, avec un gain notable d'efficacité computationnelle et de rapidité par rapport aux méthodes numériques conventionnelles.

# PI-DeepONet 3D — Proof of Concept

Cette étude constitue une preuve de concept (*Proof of Concept*) démontrant la capacité d'un modèle **PI-DeepONet** en 3D, une fois entraîné, à prédire quasi instantanément la réponse thérapeutique à **500 doses distinctes**.

## Résultats principaux
- L'analyse des **10 meilleurs scénarios (top 10)** montre que l'efficacité maximale est obtenue avec la dose la plus élevée.
- Bien que cohérent sur le plan intuitif, ce résultat reste **inapplicable en pratique clinique** à ce stade.

## Graphiques
![Évolution des loss](loss_plots%20(1).png)
![Concentration 500 doses](concentration_500_doses_gradient%20(1).png)
![Top 10 doses](top10_doses.png)


## Prochaines étapes
L'objectif sera d'intégrer des contraintes physiologiques et cliniques supplémentaires afin de générer des prédictions plus réalistes :
- Toxicité
- Microenvironnement tumoral
- Données d'IRM
- Données omiques

## Remarque
Toutes les méthodes implémentées dans cette première version n'ont pas vocation à être conservées dans le modèle final. Ce prototype sert avant tout à valider l'approche : il met en évidence l'aptitude du PI-DeepONet à généraliser à 500 nouvelles doses, avec un gain notable d'efficacité ou de rapidité par rapport aux méthodes conventionnelles.

# Conditions pour un futur usage en temps réel

Avant de prédire **pendant** la session, il faudrait :

1. Enregistrer chaque événement avec son heure (page vue, ajout au panier, achat).
2. Calculer les variables uniquement avec le passé, à un instant fixé (par exemple après 3 pages).
3. Supprimer ou redéfinir `PageValues`, `BounceRates` et `ExitRates` pour qu'ils n'utilisent aucune information future.
4. Tester sur une période postérieure à l'entraînement.
5. Informer les visiteurs, protéger leurs données et limiter le profilage.
6. Mesurer l'effet d'une offre par une expérience contrôlée (test A/B).
7. Suivre la dérive des données et réentraîner.

Ces données restent à collecter ; aucune n'est inventée ici.

# Cadrage du projet C06

- **Besoin :** repérer les sessions associées à un achat et juger les signaux utilisables par une future assistance commerciale.
- **Cible :** `Revenue` (1 = achat, 0 = non). Unité d'observation : une session.
- **Horizon :** classification **rétrospective**, après la session.
- **Utilisateurs :** analyste e-commerce.
- **Décision (hypothèse de travail) :** examiner au plus 10 % des sessions.
- **Critère de réussite :** AP supérieure à la référence (taux d'achat), résultats défendables.
- **Limites :** pas d'horodatage des événements, un seul site, un an, aucune causalité, risque de profilage.

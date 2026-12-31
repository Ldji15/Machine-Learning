# Estimation du prix unitaire immobilier à Xindian (Taïwan)

Projet R02, apprentissage supervisé (régression), IPSL.

**Auteur :** El Hadji NDAO, Institut Polytechnique de Saint-Louis (UGB)
**Professeur :** Dr. Papa Samour DIOP
## Objectif
Estimer le prix par unité de surface (10 000 TWD par ping, environ 3,3 m²) au moment d'une transaction, et vérifier si le modèle fait mieux qu'une référence constante, y compris dans des zones jamais vues.

## Données
UCI Machine Learning Repository, *Real Estate Valuation*, DOI [10.24432/C5J30W](https://doi.org/10.24432/C5J30W). 414 transactions, 6 prédicteurs, 1 identifiant.
## Organisation
- `data/` : données d'origine (`raw`) et préparées (`processed`)
- `notebook/` : le code commenté
- `docs/` : cadrage, dictionnaire et audit des données
- `models/` : modèle enregistré et sa fiche
- `outputs/` : partitions, scores, prédictions et figures
- `rapport/` : le rapport 

## Lancer le projet
```bash
python -m venv .venv
source .venv/bin/activate      # Windows : .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebook/03_projet.ipynb
```

## Résultats
Modèle retenu : régression polynomiale de degré 2 avec Ridge.

| Sur le test (zones jamais vues) | MAE | R² |
|---|---|---|
| Modèle | 6,89 | 0,47 |
| Référence (médiane) | 9,47 | -0,01 |

Aucun intervalle à 90 % n'est justifié (6 zones de calibration).

## Limites
Modèle valable uniquement pour la zone et la période étudiées. Les relations observées sont des associations, pas des causes.

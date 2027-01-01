# Intention d'achat des sessions de commerce électronique

Projet C06, apprentissage supervisé (classification), Institut Polytechnique de Saint-Louis (UGB).

**Auteur :** El Hadji NDAO  
**Professeur :** Dr. Papa Samour DIOP

## Objectif
Identifier les sessions qui se terminent par un achat et mesurer ce qui vient d'informations connues trop tard.

## Données
UCI, *Online Shoppers Purchasing Intention Dataset*, DOI [10.24432/C5F88Q](https://doi.org/10.24432/C5F88Q). 12 330 sessions, 17 prédicteurs, 15,5 % d'achats.

## Lancer le projet
```bash
pip install -r requirements.txt
jupyter notebook notebook/03_projet.ipynb
```

## Résultats
Modèle retenu : forêt aléatoire, sans `PageValues`.

| Sur le test | Valeur |
|---|---|
| AP (référence : 0,155) | 0,363 |
| ROC-AUC | 0,77 |
| Précision à environ 10 % de sessions examinées | 40 % |
| Rappel | 23 % |

## Organisation
- `data/` : données d'origine (`raw`) et préparées (`processed`)
- `notebook/` : code commenté
- `docs/` : cadrage, dictionnaire, audit, conditions pour le temps réel
- `models/` : modèle enregistré et sa fiche
- `outputs/` : partitions, scores, prédictions, figures
- `rapport/` : rapport et présentation
  

## Limites
Classification rétrospective : elle ne prouve pas qu'on peut prédire avant l'achat. Aucune causalité.

# Classification du trafic réseau d'un campus — UNSW-NB15

Analyse exploratoire, prétraitement et modélisation binaire du trafic réseau (trafic normal / attaque) à partir du jeu de données public **UNSW-NB15**.

Le projet s'articule autour de trois étapes : l'exploration des données (`01_eda`), leur prétraitement et la préparation des jeux d'entraînement et de test (`02_preprocessing`), puis l'entraînement et la comparaison de quatre modèles de classification (`03_models`).

## Contenu du dépôt

```text
.
├── notebooks/
│   ├── 01_eda.ipynb            # Analyse exploratoire
│   ├── 02_preprocessing.ipynb  # Prétraitement, features, folds et pipelines
│   └── 03_models.ipynb         # Modélisation, sélection des seuils, SHAP et analyse des erreurs
├── requirements.txt
└── README.md
```

Les données, les artefacts générés (`data/processed/`, `artifacts/`) ainsi que le rapport final (Word/PDF) ne sont pas versionnés. Ils peuvent être générés à nouveau en exécutant les notebooks.

## Données

Télécharger les deux fichiers CSV du jeu de données UNSW-NB15 :

- `UNSW_NB15_training-set.csv`
- `UNSW_NB15_testing-set.csv`

**Source :** https://research.unsw.edu.au/projects/unsw-nb15-dataset

Placer ensuite les deux fichiers dans le dossier `data/` :

```text
data/
├── UNSW_NB15_training-set.csv
└── UNSW_NB15_testing-set.csv
```

## Installation

Créer un environnement virtuel et installer les dépendances :

```bash
python -m venv .venv

# Windows
.venv\Scripts\activate

# Linux / macOS
source .venv/bin/activate

pip install -r requirements.txt
```

## Exécution

Lancer Jupyter depuis la racine du projet :

```bash
jupyter lab
```

Exécuter ensuite les notebooks dans l'ordre suivant :

1. **`01_eda.ipynb`** — Exploration des données : distributions, profils de trafic, corrélations et analyse des répétitions.
2. **`02_preprocessing.ipynb`** — Prétraitement, création des variables, construction des folds et préparation des pipelines. Ce notebook génère les fichiers `data/processed/*.parquet` et `artifacts/pipeline_*.joblib`.
3. **`03_models.ipynb`** — Entraînement et comparaison des modèles, évaluation sur le jeu de test officiel et génération des tableaux et figures de résultats.

## Méthodologie

- **Cible :** `label` (0 = trafic normal, 1 = attaque). La variable `attack_cat` est exclue des variables d'entrée, car elle contient une information directement liée à la cible et entraînerait une fuite de données (*data leakage*).

- **Gestion des profils identiques :** les lignes présentant les mêmes caractéristiques sont identifiées par hachage. Les folds sont attribués aux profils uniques, puis propagés à leurs occurrences. Ainsi, un profil de trafic et ses répétitions restent toujours dans le même fold, afin de limiter les risques de fuite entre les ensembles d'entraînement et de validation.

- **Deux branches de prétraitement :**
  - **Branche arbres :** 62 variables, avec conservation des valeurs brutes et encodage one-hot des variables catégorielles.
  - **Branche linéaire :** 49 variables, avec transformation `log1p` des variables asymétriques, standardisation et suppression des variables fortement corrélées (corrélation de Spearman supérieure à 0,95).

- **Modèles étudiés :** régression logistique, perceptron multicouche (MLP), forêt aléatoire (*Random Forest*) et XGBoost.

- **Sélection du seuil :** le seuil de classification est déterminé à partir des probabilités *out-of-fold* (OOF) du jeu d'entraînement, sans utiliser les données de test.

- **Reproductibilité :** la graine aléatoire `random_state = 42` est utilisée pour les différentes étapes de modélisation.

## Résultats

Les résultats suivants correspondent à l'évaluation sur le jeu de test officiel, avec un seuil de classification fixé à 0,5.

| Modèle | F1 (validation croisée) | F1 (test) | PR-AUC (test) | FNR | FPR |
|---|---:|---:|---:|---:|---:|
| XGBoost | 0,9636 | **0,9175** | **0,9883** | 3,48 % | 17,01 % |
| Forêt aléatoire | **0,9645** | 0,9107 | 0,9864 | 2,48 % | 20,41 % |
| MLP | 0,9615 | 0,8816 | 0,9837 | 1,85 % | 30,02 % |
| Régression logistique | 0,9503 | 0,8675 | 0,9664 | 7,46 % | 25,50 % |

XGBoost obtient le meilleur F1-score et la meilleure PR-AUC sur le jeu de test, tandis que la forêt aléatoire présente le meilleur F1-score en validation croisée.

Au niveau des catégories d'attaques, les **Fuzzers** restent la famille la plus difficile à détecter, avec un rappel de 0,767 pour XGBoost. À l'inverse, les catégories **Generic**, **DoS** et **Reconnaissance** présentent des performances de détection très élevées.

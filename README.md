# Classification du trafic réseau d'un campus — UNSW-NB15

Analyse exploratoire, prétraitement, modélisation binaire et explicabilité sur le jeu de données public **UNSW-NB15**.

Le projet suit trois étapes :

1. comprendre les données (`01_eda`) ;
2. construire des jeux d'entraînement et de test propres (`02_preprocessing`) ;
3. entraîner, optimiser et comparer quatre modèles, puis sélectionner le meilleur (`03_models`).

## Objectif

Classer chaque flux réseau en deux catégories :

- `0` : trafic normal ;
- `1` : attaque.

La variable `attack_cat` est exclue des variables d'entrée : elle contient la catégorie détaillée de l'attaque et introduirait une fuite directe vers la cible.

## Jeu de données

Télécharger les deux fichiers CSV du jeu UNSW-NB15 :

- `UNSW_NB15_training-set.csv`
- `UNSW_NB15_testing-set.csv`

Source : <https://research.unsw.edu.au/projects/unsw-nb15-dataset>

Placer les fichiers dans `data/` :

```text
data/
├── UNSW_NB15_training-set.csv
└── UNSW_NB15_testing-set.csv
```

Les fichiers traités (`data/processed/*.parquet`) et les artefacts (`artifacts/*.joblib`) sont générés par les notebooks et ne sont pas versionnés.

## Structure du dépôt

```text
.
├── notebooks/
│   ├── 01_eda.ipynb            # Analyse exploratoire
│   ├── 02_preprocessing.ipynb  # Nettoyage, features, folds, pipelines
│   └── 03_models.ipynb         # Modèles, optimisation, seuils, SHAP, erreurs
├── data/
│   ├── UNSW_NB15_training-set.csv
│   └── UNSW_NB15_testing-set.csv
├── artifacts/                  # Pipelines sérialisés, générés localement
├── .env.example                # Modèle de configuration Gemini
├── requirements.txt
└── README.md
```

## Installation

```bash
python -m venv .venv

# Windows
.venv\Scripts\activate

# Linux / macOS
source .venv/bin/activate

pip install -r requirements.txt
```

Le projet nécessite Python 3.10 ou plus récent.

## Configuration Gemini (optionnelle)

L'intégration Gemini sert uniquement à rédiger une explication en langage naturel à partir des contributions SHAP. Elle n'intervient ni dans l'entraînement ni dans la prédiction.

Créer un fichier `.env` à la racine à partir du modèle fourni :

```bash
cp .env.example .env
```

Renseigner ensuite :

```env
GEMINI_API_KEY=votre_cle_api
GEMINI_MODEL=gemini-3.5-flash-lite
```

La clé est disponible depuis Google AI Studio : <https://aistudio.google.com/apikey>

Le fichier `.env` est ignoré par Git et ne doit jamais être commité. Si le modèle renvoie une erreur `404 NOT_FOUND`, utiliser un modèle disponible sur le compte et mettre à jour `GEMINI_MODEL`.

## Exécution

Lancer Jupyter depuis la racine du projet :

```bash
jupyter lab
```

Exécuter les notebooks dans l'ordre :

1. **`01_eda.ipynb`** — distributions, profils de trafic, doublons, corrélations.
2. **`02_preprocessing.ipynb`** — nettoyage, création des variables, folds et pipelines. Génère `data/processed/*.parquet` et `artifacts/pipeline_*.joblib`.
3. **`03_models.ipynb`** — entraînement, validation croisée, optimisation des hyperparamètres, sélection du meilleur modèle, seuils, SHAP et analyse d'erreurs.

## Méthodologie

### Nettoyage et prévention des fuites

- Les lignes identiques sont repérées par hachage.
- Les folds sont calculés sur les flux uniques, puis propagés à leurs copies.
- Un flux et ses doublons restent donc toujours dans le même fold.

### Deux branches de features

- **Branche arbres** : 62 variables, valeurs brutes et encodage one-hot des variables catégorielles.
- **Branche linéaire** : 49 variables, transformation `log1p` des variables asymétriques, standardisation et suppression des variables corrélées à plus de 0,95 (Spearman).

### Modèles

Quatre modèles sont comparés :

- régression logistique ;
- perceptron multicouche (MLP) ;
- forêt aléatoire ;
- XGBoost.

### Validation croisée et seuils

- Validation croisée à 5 folds avec `PredefinedSplit`.
- Le seuil de décision est choisi sur les probabilités out-of-fold du train.
- Le jeu de test officiel n'est jamais utilisé pour choisir le seuil.
- Deux seuils sont examinés : maximisation du F1 et rappel minimal de 95 %.

### Optimisation et sélection

- Recherche aléatoire d'hyperparamètres (`RandomizedSearchCV`) sur les quatre modèles.
- Même découpage en folds pour tous les modèles.
- Score principal : PR-AUC en validation croisée.
- Départage : F1 en validation croisée.
- Le modèle final est sélectionné sur la validation croisée, pas sur le test.

### Explicabilité et analyse d'erreurs

- Importance des variables des modèles arborescents.
- Valeurs SHAP globales et locales.
- Explication de faux négatifs et de faux positifs.
- Analyse du rappel par famille d'attaque.
- Ablation des variables `sttl` et `ct_state_ttl` pour vérifier la dépendance à ces artefacts.
- Génération optionnelle d'une explication en français via Gemini.

## Résultats

### Modèles de référence

Évaluation sur le jeu de test officiel, seuil 0,5, avant optimisation :

| Modèle | F1 (validation croisée) | F1 test | PR-AUC test | FNR | FPR |
|---|---:|---:|---:|---:|---:|
| XGBoost | 0,9636 | **0,9175** | **0,9883** | 3,48 % | 17,01 % |
| Forêt aléatoire | **0,9645** | 0,9107 | 0,9864 | 2,48 % | 20,41 % |
| MLP | 0,9615 | 0,8816 | 0,9837 | 1,85 % | 30,02 % |
| Régression logistique | 0,9503 | 0,8675 | 0,9664 | 7,46 % | 25,50 % |

### Modèle final

Le modèle retenu après optimisation est **XGBoost optimisé**. Il est sélectionné sur le PR-AUC en validation croisée.

| Version | Seuil | F1 test | PR-AUC test | Rappel | FNR | FPR |
|---|---|---:|---:|---:|---:|---:|
| XGBoost optimisé | 0,5 | **0,9160** | 0,9882 | 0,9707 | 2,93 % | 18,22 % |
| XGBoost optimisé | F1 OOF | 0,8928 | 0,9882 | **0,9857** | 1,43 % | 27,26 % |

Le seuil 0,5 est utilisé pour la synthèse et l'analyse d'erreurs. Le seuil F1 OOF constitue une variante « haute sensibilité » : il détecte davantage d'attaques, mais augmente fortement les faux positifs.

Le gain de l'optimisation est marginal sur le test : le F1 passe de 0,9175 pour XGBoost par défaut à 0,9160 pour XGBoost optimisé, avec une PR-AUC quasi identique. Le choix du modèle optimisé repose donc sur la validation croisée, pas sur une amélioration significative du test.

Les **Fuzzers** restent la famille d'attaques la plus difficile à détecter. Les catégories **Generic**, **DoS** et **Reconnaissance** sont détectées avec un rappel très élevé.

## Intégration LLM

Gemini est utilisé comme outil de rédaction, pas comme classifieur :

- le modèle prédit une probabilité d'attaque ;
- SHAP identifie les variables qui influencent cette prédiction ;
- Gemini transforme ces informations en une explication technique en français.

Une explication produite uniquement à partir des valeurs brutes, sans SHAP, serait une interprétation plausible mais non fidèle au modèle. Elle n'est donc pas utilisée comme preuve.

## Limites

- UNSW-NB15 est un jeu de données public de référence, différent d'un trafic réel de campus.
- Les doublons et les profils répétés peuvent influencer les scores malgré la stratégie de folds.
- Le seuil choisi sur l'OOF ne se transfère pas toujours parfaitement au test.
- Les explications SHAP décrivent le comportement du modèle, pas une causalité réseau.
- Les explications générées par LLM doivent être relues : elles ne remplacent pas une analyse de sécurité.

## Reproductibilité

- Graine aléatoire : `random_state = 42`.
- Les folds sont fixés dans `02_preprocessing.ipynb`.
- Les pipelines sont sérialisés dans `artifacts/`.
- Les résultats peuvent être régénérés en exécutant les notebooks dans l'ordre.

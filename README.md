# Prédiction des antécédents cardiaques à grande échelle (BRFSS 2019-2024)

Pipeline Big Data sous **Databricks** et modèles de classification avec **Spark MLlib** pour estimer la probabilité qu'un adulte ait déjà eu un infarctus ou une maladie coronarienne, à partir de 2,6 millions de réponses à l'enquête de santé BRFSS.

Projet académique, Master 2 Data Science, Université d'Angers (décembre 2026).

## Données

- **Source** : [Behavioral Risk Factor Surveillance System (BRFSS)](https://www.cdc.gov/brfss/annual_data/annual_data.htm), enquête téléphonique annuelle des CDC (États-Unis), données publiques.
- **Période** : 6 enquêtes, de 2019 à 2024 (fichiers `LLCP2019.XPT` à `LLCP2024.XPT`).
- **Volume** : 6,54 Go de fichiers SAS, **2 595 044 répondants**, 151 variables communes aux six années.
- Les données ne sont pas incluses dans ce dépôt : le notebook les télécharge directement depuis le site des CDC.

## Architecture des données (Medallion)

| Couche | Table Delta | Contenu | Lignes | Colonnes |
|---|---|---|---:|---:|
| Bronze | `workspace.bronze.brfss_brut` | Six années empilées, sans transformation | 2 595 044 | 152 |
| Silver | `workspace.silver.brfss_propre` | Variables renommées en français, années harmonisées | 2 595 044 | 152 |
| Gold | `workspace.gold.brfss_ml` | Variables autorisées pour la modélisation et cible binaire | 2 567 701 | 38 |

Les tables sont partitionnées par année. En Delta (Parquet compressé), les 6,54 Go d'origine occupent **0,09 Go** pour la couche Bronze et **0,02 Go** pour la couche Gold.

## Méthode

1. **Préparation** : cible binaire `cible_coeur` (infarctus ou maladie coronarienne), suppression des variables à plus de 50 % de valeurs manquantes, recodage des codes spéciaux du BRFSS (88 → 0 ; 77 et 99 → manquant), retrait des colonnes techniques et des **fuites d'information** (diagnostics qui définissent la cible).
2. **Variables** : 36 variables explicatives (6 quantitatives, 30 qualitatives), soit 189 coefficients après encodage one-hot.
3. **Pipeline Spark MLlib** : séparation 80 % / 20 %, imputation (médiane et mode) apprise sur l'entraînement, `StringIndexer`, `OneHotEncoder`, `VectorAssembler`.
4. **Déséquilibre des classes** (8,7 % de malades) : pondération des classes.
5. **Modèles** : régression logistique simple et pondérée, Ridge, Lasso, Elastic Net, Random Forest, Gradient Boosted Trees ; choix de λ et α par **validation croisée** à 3 plis (27 entraînements sur 2 millions d'observations).

## Résultats (échantillon test, 513 514 individus)

| Modèle | AUC | Rappel | Précision | Coefficients non nuls |
|---|---:|---:|---:|---:|
| Logistique simple (non pondérée) | 0,842 | 10,8 % | 54,8 % | 189 |
| **Logistique pondérée** | **0,842** | **78,5 %** | 22,8 % | 189 |
| Ridge | 0,842 | 78,3 % | 22,8 % | 189 |
| Elastic Net | 0,841 | 78,5 % | 22,6 % | 48 |
| Lasso | 0,840 | 78,8 % | 22,4 % | 31 |
| Random Forest | 0,831 | 79,5 % | 21,1 % | — |
| Gradient Boosted Trees | 0,839 | 80,8 % | 21,6 % | — |

- La **pondération des classes** porte le rappel de 10,8 % à 78,5 % sans modifier l'AUC.
- La **validation croisée** retient une pénalité Ridge très faible (λ = 0,001) : avec plus de 2 millions d'observations, le modèle ne surapprend pas.
- **Lasso** conserve une AUC de 0,840 avec seulement 31 coefficients sur 189 (16 %).
- Random Forest et GBT n'apportent pas de gain, pour un temps d'entraînement 2 à 3 fois supérieur.
- **Facteurs associés** (odds ratios du modèle Ridge) : santé perçue mauvaise, antécédent d'AVC, sexe masculin, maladie rénale, diabète, tabagisme quotidien.

Ces résultats décrivent des **associations** dans une enquête transversale et déclarative, pas des relations causales.

## Contenu du dépôt

```
├── README.md
├── notebooks/
│   └── BFSS.ipynb                 # notebook Databricks complet (Bronze → Silver → Gold → modèles)
└── rapport/
    └── rapport_spark_project.pdf  # rapport détaillé
```

## Outils

PySpark, Spark MLlib, Databricks (Free Edition, calcul Serverless), Delta Lake, Parquet, Unity Catalog, pandas, matplotlib.

## Reproduire le projet

1. Créer un compte [Databricks Free Edition](https://www.databricks.com/learn/free-edition).
2. Importer `notebooks/BFSS.ipynb` dans l'espace de travail (Workspace → Import).
3. Exécuter le notebook dans l'ordre : il télécharge les données, crée les tables Bronze, Silver et Gold, puis entraîne et compare les modèles.

## Auteur

Bahissou TCHAGNAO — Master 2 Data Science, Université d'Angers
[GitHub](https://github.com/TCHAGANO) · [LinkedIn](https://www.linkedin.com/in/bahissou-tchagnao-9a91492aa/)

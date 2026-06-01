# 🍽️ Projet ML — Prédiction des Inspections Sanitaires Chicago

> Classification multi-classes · scikit-learn · Python 3 · 167 669 observations

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Nouuuuuuuur/Projet-ML-chicago-food-Elkasra-Nourelhouda/blob/main/chicago_food_ml_Elkasra_Nourelhouda.ipynb)
[![nbviewer](https://img.shields.io/badge/Notebook-nbviewer-orange?logo=jupyter)](https://nbviewer.org/github/Nouuuuuuuur/Projet-ML-chicago-food-Elkasra-Nourelhouda/blob/main/chicago_food_ml_Elkasra_Nourelhouda.ipynb)
[![Dataset](https://img.shields.io/badge/Dataset-Chicago%20Data%20Portal-blue?logo=databricks)](https://data.cityofchicago.org/Health-Human-Services/Food-Inspections/4ijn-s7e5)
[![Python](https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

---

## 📌 Contexte

La ville de Chicago réalise des milliers d'inspections sanitaires chaque année dans ses
établissements alimentaires (restaurants, épiceries, traiteurs…). Chaque inspection aboutit
à l'un de trois résultats :

| Résultat | Description |
|---|---|
| ✅ **Pass** | Normes sanitaires respectées |
| ❌ **Fail** | Infractions critiques — fermeture possible |
| ⚠️ **Pass w/ Conditions** | Conforme sous réserve de corrections |

**Objectif :** prédire automatiquement le résultat d'une inspection à partir des
caractéristiques de l'établissement et de l'historique des violations, afin d'aider
les autorités à **prioriser leurs ressources**.

---

## 📊 Résultats

| Modèle | Accuracy Test | F1-macro Test | F1-macro CV |
|---|:---:|:---:|:---:|
| Decision Tree | 64.1 % | 0.581 | 0.579 ± 0.004 |
| KNN (k=7) | 65.5 % | 0.540 | 0.531 ± 0.002 |
| Gradient Boosting | 69.9 % | 0.592 | 0.589 ± 0.002 |
| 🏆 **Random Forest** | **69.9 %** | **0.604** | **0.598 ± 0.003** |

> **Métrique principale : F1-macro** — choisi pour traiter équitablement les 3 classes
> malgré le déséquilibre (Pass = 57.7 %).

---


## 🔬 Méthodologie

```
Données brutes (200k+)
        │
        ▼
 Filtrage & nettoyage  ──→  167 669 observations
        │
        ▼
 Feature Engineering
  · Violation_Count (comptage des violations)
  · Year / Month (saisonnalité)
  · Risk, Inspection Type, Facility Type
        │
        ▼
 Pipeline sklearn (ColumnTransformer)
  · Catégoriel : OrdinalEncoder
  · Numérique  : StandardScaler
        │
        ▼
 StratifiedKFold (k=5) ──→ 4 modèles comparés
        │
        ▼
 🏆 Random Forest  →  F1-macro = 0.604
```

---


### Dépendances principales

```
pandas>=2.0
scikit-learn>=1.3
matplotlib>=3.7
seaborn>=0.12
jupyter
```

---

## 📁 Dataset

Le dataset est disponible publiquement sur le **Chicago Data Portal** :

🔗 [Food Inspections — City of Chicago Open Data](https://data.cityofchicago.org/Health-Human-Services/Food-Inspections/4ijn-s7e5)

> **Note :** le fichier CSV (~200 MB) n'est pas inclus dans ce repo.

---

## 📄 Rapport

Le rapport complet est disponible ici :
📕 [Rapport_Projet_ML.pdf](./Rapport_Projet_ML.pdf)

Il couvre : exploration des données, pipeline de prétraitement, comparaison des modèles,
analyse par classe, importance des features et pistes d'amélioration.

---

## 👤 Auteure

**Nourelhouda Elkasra** — ISI 
Projet Machine Learning · 2025–2026

---

## 📝 Licence

Ce projet est sous licence [MIT](LICENSE).  
Dataset : © City of Chicago — [Open Data](https://data.cityofchicago.org/)

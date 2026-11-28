# 🧠 Prédiction de la spontanéité à partir de données physiologiques et visuelles

> Modèle de régression qui estime le **niveau de spontanéité** d'une personne à partir de 34 signaux multimodaux : physiologiques, oculaires et faciaux.

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-Data-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

---

## 📌 Contexte

Mesurer automatiquement des comportements humains comme la spontanéité ouvre la voie à des applications en interaction humain-machine, en analyse d'entretiens ou en informatique affective. Ce projet vise à prédire la variable continue `spontaneity` à partir de caractéristiques extraites de capteurs et de vidéo.

## 📊 Données

**34 caractéristiques** par observation :

| Groupe | Variables | Nombre |
|---|---|---|
| Physiologiques | `P1` – `P4` | 4 |
| Oculaires (regard) | `Y1` – `Y4` | 4 |
| Faciales (micro-expressions) | `M1` – `M26` | 26 |

- Ensemble d'entraînement : **218 observations**
- Ensemble de test : **55 observations**
- Aucune valeur manquante ni doublon

## 🛠️ Démarche

1. **Analyse exploratoire** : statistiques descriptives, matrice de corrélation, visualisations
2. **Réduction de dimension**
   - Suppression d'une variable constante (`M19`)
   - Élimination des variables **redondantes** (corrélation > 0,97) : `M13`, `M22`, `M24`
   - **Analyse en composantes principales (ACP)**
3. **Modélisation** : comparaison de trois régresseurs
   - Régression linéaire
   - Régression Ridge
   - Perceptron multicouche (**MLPRegressor**)
4. **Évaluation** avec quatre métriques : RMSE, R², corrélation de Pearson et **coefficient de corrélation de concordance (CCC)**, implémenté manuellement

## 📈 Résultats

Les modèles ont été évalués de deux façons : sur les données d'entraînement, puis par **validation croisée à 5 plis** (sur des données jamais vues), dans `Validation_croisee.ipynb`.

| Modèle | R² entraînement | R² validation croisée | CCC validation croisée |
|---|---|---|---|
| Régression linéaire | 0,22 | -0,11 | 0,12 |
| Ridge (alpha = 0,01) | 0,22 | -0,11 | 0,12 |
| MLP Regressor | 0,91 | -0,35 | 0,26 |
| SVR (noyau RBF) | – | 0,02 | 0,16 |
| k plus proches voisins (k = 10) | – | **0,04** | 0,14 |

### 💡 Ce que j'en retiens
- **Diagnostic de sur-apprentissage :** le MLP atteint R² = 0,91 sur ses données d'entraînement, mais R² = -0,35 sur des données nouvelles. Il mémorise le bruit au lieu d'apprendre une relation générale.
- **Aucun modèle testé ne généralise vraiment** à partir de ces 29 composantes principales (meilleur R² ≈ 0,04) : peu d'observations (218), une cible bruitée, et une ACP qui garde la variance des données sans garantir qu'elle soit liée à la spontanéité.
- Le **CCC** est plus exigeant que la corrélation de Pearson, car il pénalise aussi les écarts d'échelle et de moyenne entre prédictions et valeurs réelles.

## 🚀 Lancer le projet

```bash
git clone https://github.com/johanna-tech/prediction-spontaneite-multimodale.git
cd prediction-spontaneite-multimodale
pip install -r requirements.txt
jupyter notebook EFEMBA_EXAMEN.ipynb
```

## 📁 Structure

```
├── EFEMBA_EXAMEN.ipynb          # Notebook principal (analyse, ACP, modèles)
├── Jeu_De_Donne_Training-2.csv  # Données d'entraînement après réduction
├── Jeu_De_Donne_Test.csv        # Données de test après réduction
├── Validation_croisee.ipynb     # Performance réelle (validation croisée)
├── requirements.txt
└── README.md
```

## 🔭 Pistes d'amélioration
- Sélectionner les variables selon leur lien avec la cible plutôt que par ACP
- Comparer chaque modalité séparément (physiologique, regard, visage) pour savoir laquelle porte le signal
- Valider par participant (*GroupKFold*) pour mesurer la généralisation à une nouvelle personne
- Ajuster l'ACP sur l'entraînement uniquement, puis l'appliquer au test (`pca.transform`)

## 👩‍💻 Auteure

**Johanna** – [GitHub](https://github.com/johanna-tech)

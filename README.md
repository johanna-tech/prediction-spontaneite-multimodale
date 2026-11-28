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

| Modèle | RMSE ↓ | R² ↑ | Pearson ↑ | CCC ↑ |
|---|---|---|---|---|
| Régression linéaire | 0,394 | 0,22 | 0,47 | 0,36 |
| Ridge | 0,394 | 0,22 | 0,47 | 0,36 |
| **MLP Regressor** | **0,133** | **0,91** | **0,96** | **0,95** |

> ⚠️ Ces scores sont mesurés sur les données d'entraînement : la variable cible n'étant pas disponible pour l'ensemble de test, celui-ci a servi à générer les prédictions finales. Une validation croisée permettra d'estimer la performance réelle sur des données inédites (voir *Pistes d'amélioration*).

### 💡 Ce que j'en retiens
- La relation entre les signaux et la spontanéité est **fortement non linéaire** : les modèles linéaires plafonnent à R² = 0,22, alors que le réseau de neurones capte beaucoup mieux la structure des données.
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
├── requirements.txt
└── README.md
```

## 🔭 Pistes d'amélioration
- Évaluer les modèles par **validation croisée k-fold** pour mesurer la généralisation
- Ajuster l'ACP sur l'entraînement uniquement, puis l'appliquer au test (`pca.transform`)
- Optimiser les hyperparamètres du MLP et tester des modèles d'ensemble (Random Forest, XGBoost)
- Mesurer l'importance relative de chaque modalité (physiologique, oculaire, faciale)

## 👩‍💻 Auteure

**Johanna** – [GitHub](https://github.com/johanna-tech)

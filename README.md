# JPMorgan Chase & Co. – Quantitative Research Job Simulation

Travail réalisé en août 2024 pour la simulation virtuelle « Quantitative Research » de JPMorgan Chase & Co. sur la plateforme Forage (certificat : `certification.pdf`).
Les exercices portent sur le prix du gaz naturel, la valorisation d'un contrat de stockage et le risque de crédit d'un portefeuille de prêts. Les jeux de données fournis par le programme sont dans `data/`.

## Contenu

- **Prix du gaz naturel** (`task 1.py`) : modèle tendance linéaire + saisonnalité annuelle ajusté sur les 48 prix de fin de mois (octobre 2020 à septembre 2024). `interpoler(date)` donne un prix à n'importe quelle date ; `fonction_prix_futur(debut, fin)` donne une courbe journalière, par défaut jusqu'au 30/09/2025.
- **Contrat de stockage** (`task 2.py`) : `contrat_prix(...)` parcourt les dates d'injection et de retrait dans l'ordre, refuse les opérations qui dépassent la capacité ou le stock, et cumule achats, ventes, coûts d'injection/retrait et coût de stockage mensuel.
- **Risque de crédit** (`task 3.py`) : régression logistique entraînée sur 10 000 prêts pour estimer la probabilité de défaut, et `expected_loss(...)` pour la perte attendue.
- **Notebook** (`task 4.ipynb`) : énoncés des quatre exercices et sorties enregistrées, dont le découpage des scores FICO en 10 classes (exercice 4).

## Points techniques

- Moindres carrés écrits à la main avec NumPy : régression linéaire pour la tendance, puis projection des résidus sur un sinus et un cosinus de période 365 jours ; amplitude et phase obtenues avec `sqrt` et `arctan2`.
- Interpolation et extrapolation : prix observé si la date est une fin de mois du jeu de données, valeur du modèle sinon.
- Contrat de stockage simulé date par date sur l'union triée des dates, avec deux contraintes : volume maximal de l'installation et stock disponible.
- Régression logistique scikit-learn (solveur `liblinear`) sur cinq variables, dont deux ratios construits : dette totale / revenu et encours du prêt / revenu.

## Stack

Python 3, NumPy, pandas, Matplotlib, scikit-learn, Jupyter.

## Arborescence

```text
.
├── task 1.py           # prix du gaz naturel
├── task 2.py           # contrat de stockage
├── task 3.py           # probabilité de défaut et perte attendue
├── task 4.ipynb        # notebook récapitulatif
├── data/
│   ├── nat_gas.csv
│   └── Task 3 and 4_Loan_Data.csv
└── certification.pdf   # certificat Forage
```

## Installation et utilisation

```bash
pip install numpy pandas matplotlib scikit-learn jupyter
```

Les scripts définissent des fonctions et lisent `data/` en chemin relatif : les lancer depuis la racine du dépôt. Leurs noms contenant des espaces, on les charge avec `runpy` :

```python
import runpy
from datetime import date

t1 = runpy.run_path("task 1.py")
dates, prix = t1["fonction_prix_futur"](t1["date_debut"], t1["date_extrap"])

t2 = runpy.run_path("task 2.py")
t2["contrat_prix"]([date(2022, 1, 1)], [20], [date(2022, 3, 1)], [25], 100000, 10000, 500000, 0.0005)
```

## Limites connues

- `contrat_prix` calcule les achats et les ventes mais ne renvoie que le coût de stockage.
- `expected_loss` crée la colonne `paiment_sur_revenu` alors que le modèle attend `paiment_sur_reven` : appelée sur un prêt brut, elle lève une `KeyError`.
- Le notebook importe des modules (`analyze_price_data`, `commodity_pricing_model`, `credit_risk_analysis`, `bucket_fico_scores`) et lit `data/loan_data.csv`, absents du dépôt : il ne se ré-exécute pas tel quel. Le code de l'exercice 4 n'est pas dans le dépôt.

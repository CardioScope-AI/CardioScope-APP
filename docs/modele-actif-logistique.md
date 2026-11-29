# Régression logistique : modèle actif validé par l’équipe

La release `lr-cleveland-v1` remplace Random Forest pour les nouvelles simulations.
Cette décision de l’équipe s’appuie sur le F1 moyen CV publié (0,8245) ; elle
ne constitue pas une validation clinique ni la preuve d’une supériorité universelle.

Le pipeline comporte l’imputation, la standardisation des variables numériques,
l’encodage des catégories et LogisticRegression (C=1, max_iter=1000, random_state=42).
Il est ajusté uniquement sur les 242 profils d’entraînement, avec le même découpage
stratifié 80/20 (random_state=42). Les 61 profils de test ne règlent aucun paramètre.

Depuis DATA-ML, dans l’environnement Linux épinglé :

```sh
python -m scripts.train_logistic_release
```

Le script refuse d’écraser une release existante. Il recharge le pipeline sauvegardé,
recalcule la validation croisée et les scores de test, et exige qu’ils reproduisent
les rapports publiés avant de publier les empreintes et `verification.json`.
Accuracy test : 0,8852 ; précision : 0,8387 ; rappel : 0,9286 ; F1 : 0,8814.

Configuration APP :

```dotenv
MODEL_PATH=/models/releases/lr-cleveland-v1/pipeline.joblib
COMPARISON_MODEL_PATHS=/models/releases/rf-cleveland-v1/pipeline.joblib,/models/releases/xgb-cleveland-v1/pipeline.joblib
COMPARISON_REPORT_PATHS=/models/comparisons/svm-rbf-cleveland-report-v1/report.json
```

Retirer la fiche rapport logistique de la configuration évite de présenter deux
versions du même modèle. Le catalogue conserve les quatre modèles ; seule la
fiche SVM reste sans pipeline. `/model-info` décrit la release active et `/predict`
utilise réellement son pipeline. Les simulations historiques conservent leur
version d’origine ; elles ne sont pas recalculées.

Transférer le dossier complet de la release, y compris `pipeline.joblib` (hors Git),
sur chaque machine avant le démarrage. Reconstruire le backend puis relancer Compose.
Pour revenir à Random Forest, rétablir son MODEL_PATH et placer la release logistique
dans COMPARISON_MODEL_PATHS, sans dupliquer la version active.

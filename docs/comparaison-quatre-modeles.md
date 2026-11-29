# Quatre modèles dans Données et performances

Le catalogue `/models` contient les releases Random Forest, XGBoost et régression
logistique, ainsi que la fiche rapport SVM RBF. La régression logistique est le
prédicteur actif validé par l’équipe ; voir [la procédure](modele-actif-logistique.md).

## Résultats réellement disponibles

| Modèle | Exactitude CV | Exactitude test | Preuve consultée |
|---|---:|---:|---|
| Random Forest | 0,8181 | 0,8689 | Release RF v1 |
| XGBoost | 0,8017 | 0,9180 | Release XGBoost v1 |
| SVM RBF | 0,8307 | 0,8361 | Rapports SVM publiés par l’équipe |
| Régression logistique | 0,8471 | 0,8852 | Release logistique v1 vérifiée |

Ces scores CV n’ont pas tous le même rôle : ceux du SVM ont servi à choisir C
et gamma parmi 16 combinaisons sur les mêmes plis. Ils peuvent être optimistes
et ne sont pas une estimation par validation imbriquée. Le rapport logistique
évalue les 61 profils de test réservés. Le pipeline exporté reproduit les scores
publiés. L’équipe a retenu la régression logistique sur le F1 moyen CV, sans
conclure à une supériorité universelle ni clinique.

## Extension du contrat /models

Les fiches du catalogue portent `evidence_kind` :

- `model_release` : `artifact_sha256` est le hash du vrai pipeline ;
- `evaluation_report` : `artifact_sha256` vaut null et `evidence_sha256` est le
  hash de la fiche JSON, sans prétendre être le hash d’un modèle.

Les fiches rapport acceptent `model_name: SVC` ou `LogisticRegression`. Leurs
limites indiquent la provenance et l’absence de pipeline associé. Les champs
test absents valent null, jamais zéro. La release logistique inclut sa matrice. Une
fiche rapport ne peut pas être la version active. `/model-info` et `/predict`
conservent leur modèle actif et leurs garanties habituelles.

## Publication et configuration

Depuis DATA-ML, `python -m scripts.export_comparison_reports --kind svm_rbf` et
`python -m scripts.export_comparison_reports --kind logistic_regression` copient
les rapports existants dans `artifacts/comparisons/<version>/`. Le script
contrôle le dataset, le protocole, les valeurs des scores et la cohérence de
la matrice SVM, puis publie un manifeste de hashes des sources et de la fiche.
Il ne réentraîne aucun modèle et ne recalcule pas les scores des collègues.
Un dossier existant est refusé ; une évolution nécessite une nouvelle version
avec `--version`, par exemple `--version lr-cleveland-report-v2`.
Les hashes prouvent la cohérence des fichiers, pas l’identité de leur producteur
ni une validation clinique ou une vérification indépendante des entraînements.

Ajouter dans `.env` APP, sur une seule ligne :

```text
MODEL_PATH=/models/releases/lr-cleveland-v1/pipeline.joblib
COMPARISON_MODEL_PATHS=/models/releases/rf-cleveland-v1/pipeline.joblib,/models/releases/xgb-cleveland-v1/pipeline.joblib
COMPARISON_REPORT_PATHS=/models/comparisons/svm-rbf-cleveland-report-v1/report.json
```

Les releases Random Forest et XGBoost restent disponibles pour comparaison.
Compose transmet les chemins administrés au backend et monte déjà `artifacts`
en lecture seule. Le backend vérifie les empreintes au démarrage et refuse
les noms de fichiers non autorisés. Aucun code Python issu d’un rapport n’est
exécuté. Un bundle déclaré invalide rend le catalogue indisponible sans arrêter
les simulations. Reconstruire les images applicatives puis relancer les services.

Le frontend affiche quatre lignes et quatre choix de détail, les limites et la
matrice de chaque fiche disponible. Consulter une autre fiche ne change jamais
le modèle de simulation. SVM reste identifié comme rapport ; la régression
logistique est désormais une release complète, utilisée pour les simulations.

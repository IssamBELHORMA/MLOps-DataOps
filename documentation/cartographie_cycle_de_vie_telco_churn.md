# Cartographie du cycle de vie d'un modèle — Telco Customer Churn

## 1. Cas réel

- **Problème** : prédire si un client d'un opérateur télécom va résilier son abonnement (`Churn` = Yes/No).
- **Données** : dataset Kaggle *Telco Customer Churn* (IBM), 7 043 clients, 21 colonnes (profil client, services souscrits, contrat, facturation).
- **Type de modèle** : classification binaire tabulaire (ex. régression logistique, Random Forest, XGBoost).
- **Usage métier** : chaque mois, scorer les clients et envoyer une offre de fidélisation à ceux qui ont un risque élevé de churn.

---

## 2. Vue d'ensemble du cycle de vie

```
 ┌──────────┐   ┌──────────────┐   ┌────────────┐   ┌──────────┐   ┌─────────────┐   ┌────────────┐
 │ Données  │──▶│ Entraînement │──▶│ Évaluation │──▶│ Registre │──▶│ Déploiement │──▶│ Monitoring │
 └──────────┘   └──────────────┘   └────────────┘   └──────────┘   └─────────────┘   └────────────┘
       ▲                                                                                    │
       └──────────────────────── ré-entraînement (drift / baisse de perf) ──────────────────┘
```

---

## 3. Détail par étape

### Étape 1 — Données

| | |
|---|---|
| **Entrées** | Fichier brut `Telco-Customer-Churn.csv` (ou extraction CRM / facturation) |
| **Traitements** | Chargement, nettoyage (`TotalCharges` → numérique), suppression de `customerID`, encodage des variables catégorielles, split train / test stratifié |
| **Sorties** | Jeux `train` / `test` propres et versionnés, schéma des données, rapport de qualité |

| Point de rupture | Mitigation |
|---|---|
| `TotalCharges` contient des valeurs vides (" ") → type texte, crash ou NaN | Conversion forcée (`pd.to_numeric(errors="coerce")`) + règle d'imputation documentée (ex. 0 si `tenure = 0`) |
| Changement de schéma (colonne renommée, supprimée, nouveau type) | Validation de schéma automatique (Pandera / Great Expectations) avant tout traitement |
| Fuite de données : `customerID` ou info postérieure à la résiliation utilisée comme feature | Liste explicite des features autorisées, revue de la liste à chaque modification |
| Données non versionnées → impossible de reproduire un modèle | Versionner les données (DVC ou hash du fichier stocké avec le modèle) |
| Déséquilibre des classes (~26 % de churn) | Split stratifié + prise en compte dans l'entraînement (`class_weight`, seuil ajusté) |

---

### Étape 2 — Entraînement

| | |
|---|---|
| **Entrées** | Jeu `train`, pipeline de prétraitement, hyperparamètres, seed |
| **Traitements** | Pipeline scikit-learn (preprocessing + modèle), validation croisée, recherche d'hyperparamètres |
| **Sorties** | Modèle entraîné (`.pkl` / `.joblib`), paramètres, métriques de validation, logs d'expérience |

| Point de rupture | Mitigation |
|---|---|
| Résultats non reproductibles (seed, versions de librairies) | Seed fixée, `requirements.txt` figé, suivi des expériences avec MLflow |
| Prétraitement fait à part du modèle → incohérence entre entraînement et production | Un seul objet `Pipeline` (prétraitement + modèle) sauvegardé ensemble |
| Surapprentissage | Validation croisée, comparaison score train vs validation, régularisation |
| Modèle qui ignore la classe minoritaire (prédit toujours "No") | `class_weight="balanced"` ou rééchantillonnage, suivi du rappel sur la classe "Yes" |

---

### Étape 3 — Évaluation

| | |
|---|---|
| **Entrées** | Modèle entraîné, jeu `test` (jamais vu), métriques et seuils définis avec le métier |
| **Traitements** | Calcul des métriques (Recall, Precision, F1, ROC-AUC), matrice de confusion, comparaison avec le modèle en production / un modèle de base |
| **Sorties** | Rapport d'évaluation, décision Go / No-Go |

| Point de rupture | Mitigation |
|---|---|
| Mauvaise métrique : l'accuracy (~74 % en prédisant toujours "No") donne une fausse impression | Métriques adaptées au déséquilibre : Recall et F1 sur "Yes", ROC-AUC, PR-AUC |
| Jeu de test utilisé pendant le réglage → score trop optimiste | Test isolé dès le split, utilisé une seule fois à la fin |
| Biais sur certains groupes (ex. `SeniorCitizen`, `gender`) | Évaluation par sous-groupe, alerte si écart important |
| Pas de critère d'acceptation clair | Seuils fixés à l'avance (ex. Recall ≥ 0,75 et meilleur que le modèle actuel) |

---

### Étape 4 — Registre

| | |
|---|---|
| **Entrées** | Modèle validé, métriques, version des données et du code |
| **Traitements** | Enregistrement dans un Model Registry (ex. MLflow), attribution d'un numéro de version et d'un statut (*Staging*, *Production*, *Archived*) |
| **Sorties** | Modèle versionné, traçable et récupérable |

| Point de rupture | Mitigation |
|---|---|
| On ne sait plus quel modèle est en production | Registre centralisé avec un seul statut *Production* à la fois |
| Modèle impossible à relier aux données / au code qui l'ont produit | Stocker avec le modèle : hash des données, commit Git, hyperparamètres, métriques |
| Passage en production d'un modèle non validé | Promotion *Staging → Production* conditionnée aux seuils de l'étape 3 (validation manuelle ou CI) |
| Ancien modèle supprimé → pas de retour arrière possible | Conserver les versions précédentes (statut *Archived*) |

---

### Étape 5 — Déploiement

| | |
|---|---|
| **Entrées** | Modèle *Production* du registre, code de service, configuration |
| **Traitements** | Exposition via API (FastAPI) ou job batch mensuel, conteneurisation (Docker), tests |
| **Sorties** | Service de prédiction en ligne : probabilité de churn par client |

| Point de rupture | Mitigation |
|---|---|
| Environnement différent entre dev et prod (versions de librairies) | Image Docker identique en test et en production |
| Données d'entrée invalides (champ manquant, catégorie inconnue comme un nouveau `PaymentMethod`) | Validation des entrées (Pydantic) + `OneHotEncoder(handle_unknown="ignore")` |
| Nouveau modèle moins bon en conditions réelles | Déploiement progressif (canary / shadow) + rollback rapide vers la version précédente |
| API indisponible ou trop lente | Healthcheck, tests de charge, timeout + réponse par défaut |

---

### Étape 6 — Monitoring

| | |
|---|---|
| **Entrées** | Requêtes et prédictions en production, vrais labels (résiliation constatée le mois suivant), métriques techniques |
| **Traitements** | Suivi du drift des données, suivi des performances, suivi technique (latence, erreurs) |
| **Sorties** | Tableaux de bord, alertes, décision de ré-entraînement |

| Point de rupture | Mitigation |
|---|---|
| Data drift : évolution des clients ou des offres (ex. hausse des `MonthlyCharges`, nouvelle offre fibre) | Tests statistiques sur les distributions (PSI, KS) avec Evidently, alertes sur seuil |
| Concept drift : les raisons du churn changent (nouveau concurrent, nouvelle politique tarifaire) | Suivi du Recall / F1 dès que les vrais labels arrivent, ré-entraînement planifié ou déclenché |
| Labels disponibles en retard (le churn n'est connu qu'après coup) | Surveiller en attendant les indicateurs proxy : distribution des scores, taux de clients prédits "à risque" |
| Panne silencieuse : le service répond mais les prédictions sont incohérentes | Alertes sur valeurs anormales (ex. 100 % de "Yes"), logs de chaque prédiction |
| Boucle de rétroaction : les clients ciblés par une offre ne partent pas → le modèle « apprend » mal | Garder un groupe témoin non ciblé pour mesurer l'effet réel |

---

## 4. Synthèse

| Étape | Point de rupture principal | Mitigation clé |
|---|---|---|
| Données | Données sales / schéma qui change / fuite | Validation de schéma + versionnage des données |
| Entraînement | Non reproductible | Pipeline unique + MLflow + seed |
| Évaluation | Mauvaise métrique (accuracy sur données déséquilibrées) | Recall / F1 / ROC-AUC + seuils fixés à l'avance |
| Registre | Perte de traçabilité | Model Registry avec statuts et métadonnées |
| Déploiement | Entrées invalides / régression en prod | Validation Pydantic + Docker + rollback |
| Monitoring | Drift non détecté | Evidently + alertes + ré-entraînement |

**Idée clé** : le cycle de vie est une **boucle**, pas une ligne droite. Le monitoring renvoie vers les données pour ré-entraîner le modèle quand la réalité change.

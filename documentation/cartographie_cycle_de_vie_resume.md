# Cycle de vie d'un modèle — Telco Churn (version courte)

**Cas** : prédire si un client télécom va résilier (`Churn` Yes/No), pour lui proposer une offre avant qu'il parte.

```
Données → Entraînement → Évaluation → Registre → Déploiement → Monitoring
   ▲                                                               │
   └─────────────────────── ré-entraînement ───────────────────────┘
```

| Étape | Entrées | Sorties | Ce qui peut casser | Mitigation |
|---|---|---|---|---|
| **Données** | CSV clients brut | Train / test propres | Valeurs vides (`TotalCharges`), schéma qui change | Validation du schéma + versionnage des données |
| **Entraînement** | Train + hyperparamètres | Modèle entraîné | Résultats non reproductibles | Pipeline unique + MLflow + seed fixe |
| **Évaluation** | Modèle + test | Métriques, Go / No-Go | Accuracy trompeuse (74 % en disant toujours "No") | Recall / F1 + seuil défini à l'avance |
| **Registre** | Modèle validé | Modèle versionné | On ne sait plus quel modèle est en prod | Model Registry avec versions et statuts |
| **Déploiement** | Modèle + API | Prédictions en ligne | Entrée invalide, nouveau modèle moins bon | Validation des entrées + Docker + rollback |
| **Monitoring** | Prédictions + vrais labels | Alertes, dashboards | Les clients changent (drift) | Suivi du drift + ré-entraînement |

**À retenir** : ce n'est pas une ligne droite, c'est une **boucle**. Quand le monitoring détecte un problème, on repart des données.

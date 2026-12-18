# Atelier DVC — README

## 1. Environnement

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Vérifier :

```bash
dvc version
kaggle --version
```

## 2. Dataset

```bash
mkdir -p data/raw
kaggle datasets download -d blastchar/telco-customer-churn -p data/raw --unzip
mv data/raw/WA_Fn-UseC_-Telco-Customer-Churn.csv data/raw/telco_churn.csv
```

Vérifier :

```bash
wc -l data/raw/telco_churn.csv
head -n 5 data/raw/telco_churn.csv
```

## 3. Exécution sans DVC

```bash
python src/prepare.py
python src/train.py
python src/evaluate.py
cat metrics.json
```

## 4. Mise sous DVC

### Étape 2 — Initialiser DVC

```bash
git init
dvc init
git add .dvc/ .dvcignore
git commit -m "chore: initialise DVC"
```

### Étape 3 — Configurer le remote

```bash
mkdir -p /tmp/dvc-storage
dvc remote add -d local /tmp/dvc-storage
dvc remote list
```

### Étape 4 — Versionner le dataset

```bash
dvc add data/raw/telco_churn.csv
git add data/raw/telco_churn.csv.dvc data/raw/.gitignore
git commit -m "data: versionne le dataset Telco"
dvc push
```

Vérification :

```bash
dvc status
cat data/raw/telco_churn.csv.dvc
```

### Étape 5 — Versionner le premier modèle

```bash
python src/prepare.py
python src/train.py
dvc add models/model.pkl
git add models/model.pkl.dvc models/.gitignore
git commit -m "model: versionne le premier modèle"
dvc push
```

### Étape 6 — Passer au pipeline

Avant de déclarer models/model.pkl comme sortie de l’étape train, retirer son
suivi par dvc add :

```bash
dvc remove models/model.pkl.dvc
```

Puis créer dvc.yaml à partir de l’exemple :

```bash
cp dvc.yaml.example dvc.yaml
```

Dans dvc.yaml, compléter les trois étapes. Pour chaque étape, indiquer :

- la commande : cmd: python src/prepare.py | src/train.py | src/evaluate.py
- les dépendances : deps: [src/prepare.py, data/raw/telco_churn.csv],
  [src/train.py, data/processed/train.csv],
  [src/evaluate.py, models/model.pkl, data/processed/test.csv]
- les paramètres utilisés : params: [prepare.test_size, prepare.random_state],
  [train.n_estimators, train.max_depth, train.random_state]
- les sorties : outs: [data/processed], [models/model.pkl] ou metrics: [metrics.json]
  (+ plots: [reports/confusion_matrix.png] pour evaluate)

Exécuter le pipeline :

```bash
dvc repro
dvc metrics show
git add dvc.yaml dvc.lock metrics.json data/.gitignore models/.gitignore reports/.gitignore
git commit -m "pipeline: premier run DVC"
```

### Étape 7 — Démontrer la reproductibilité

Modifier train.n_estimators dans params.yaml, par exemple 200 → 400, puis :

```bash
dvc repro
dvc metrics diff
```

Observer : quelle étape est rejouée ? laquelle ne l’est pas ? pourquoi ?

- **Rejouées** : `train` (le paramètre `train.n_estimators` qu’elle déclare a changé),
  puis `evaluate` (sa dépendance `models/model.pkl` a changé).
- **Non rejouée** : `prepare`. Ni son code, ni ses données, ni ses paramètres
  (`prepare.*`) n’ont changé. DVC compare les hash enregistrés dans `dvc.lock`
  et réutilise `data/processed` depuis le cache.

## 5. Commandes DVC essentielles

Compléter la description de chaque commande :

- dvc init : initialise DVC dans un dépôt Git (crée `.dvc/` et `.dvcignore`).
- dvc remote add : déclare un stockage distant (dossier local, S3, GDrive…) où pousser les données ; `-d` en fait le remote par défaut.
- dvc remote list : affiche les remotes configurés (nom et URL).
- dvc add : met un fichier/dossier sous suivi DVC : le copie dans le cache, crée le fichier `.dvc` (hash) et l’ajoute au `.gitignore`.
- dvc remove : retire le suivi d’un fichier `.dvc` ou d’une étape du pipeline (le fichier de données reste dans l’espace de travail).
- dvc push : envoie les données du cache local vers le remote.
- dvc pull : récupère depuis le remote les données correspondant aux fichiers `.dvc` / `dvc.lock` du commit courant.
- dvc status : indique ce qui a changé (données, code, paramètres) par rapport à ce qui est enregistré, donc ce qui n’est plus à jour.
- dvc repro : exécute le pipeline `dvc.yaml` en ne rejouant que les étapes dont une dépendance, un paramètre ou une sortie a changé, puis met à jour `dvc.lock`.
- dvc dag : affiche le graphe des étapes du pipeline et leurs dépendances.
- dvc metrics show : affiche les métriques déclarées (ex. `metrics.json`).
- dvc metrics diff : compare les métriques de l’espace de travail à celles d’un commit (par défaut `HEAD`).

## 6. Dépannage — à compléter quand l’erreur survient

Noter ici les erreurs rencontrées et la solution appliquée. Ne pas anticiper :
les erreurs font partie de l’apprentissage.

- Erreur : ________________________________________________
  Contexte : ________________________________________________
  Cause : ________________________________________________
  Solution : ________________________________________________

- Erreur : ________________________________________________
  Contexte : ________________________________________________
  Cause : ________________________________________________
  Solution : ________________________________________________

## 7. Journal de bord

- Version de DVC : 3.67.1
- Version du client Kaggle : à relever avec `kaggle --version` après `pip install -r requirements.txt` (requirements : `kaggle>=1.7,<3`)
- Date de téléchargement du dataset : 17/12/2026
- Nombre de lignes et de colonnes du CSV : 7 044 lignes (en-tête comprise), soit 7 043 clients × 21 colonnes
- Remote configuré (nom, chemin) : `local` → `/tmp/dvc-storage` (remote par défaut)
- Hash DVC du dataset : md5 `3b0bfab28a8101b4e4fdd08025a5c235` (970 457 octets)
- Hash DVC du modèle, ou étape qui le produit : produit par l’étape `train` du pipeline (hash dans `dvc.lock`)
- Commande unique de reproduction du pipeline : `dvc repro`
- Métrique principale retenue : F1 sur la classe `Churn = Yes`. Classes déséquilibrées (26,5 % de churn) : l’accuracy est trompeuse. Premier run : accuracy 0,807, F1 0,584, ROC-AUC 0,842
- Paramètre modifié pour la démonstration : `train.n_estimators` 200 → 400
- Étape rejouée après modification : `train`, puis `evaluate`
- Étape non rejouée après modification : `prepare`

## 8. TP2 — Instrumenter l’entraînement avec MLflow

Script : `src/train_mlflow.py`. À chaque exécution, il crée un run dans
l’expérience `churn-classification`, logge les hyperparamètres, `git_commit`,
`dvc_data_hash`, les métriques, `plots/` (matrice de confusion, courbe ROC) et
le modèle, puis enregistre une nouvelle version de `churn-model` avec l’alias
`@staging`.

Terminal 1 — serveur MLflow (reste ouvert) :

```bash
mlflow server --backend-store-uri sqlite:///mlflow.db --artifacts-destination ./mlruns --host 127.0.0.1 --port 5000
```

Terminal 2 — entraînements :

```bash
export MLFLOW_TRACKING_URI=http://127.0.0.1:5000
dvc repro prepare                # données préparées, si besoin
python src/train_mlflow.py       # run 1 : train.max_depth = 8
# modifier train.max_depth dans params.yaml, puis relancer (runs 2 et 3)
python src/train_mlflow.py
```

UI : http://127.0.0.1:5000 → expérience `churn-classification` → cocher les
runs → **Compare**.

| Run | max_depth | accuracy | F1 | ROC-AUC | Version `churn-model` |
|---|---|---|---|---|---|
| | | | | | |
| | | | | | |
| | | | | | |

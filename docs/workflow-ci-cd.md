# Workflow CI/CD

## Objectif

Le workflow Kraken automatise le traitement d'un job depuis son dépôt jusqu'à son déploiement dans Airflow.

## Récupération des dépôts

Le workflow utilise `actions/checkout@v7` pour récupérer :
- Le dépôt du job.
- Le dépôt `kraken`, à la référence `job.workflow_sha`.
- Le dépôt `deployments`, avec la clé SSH `KRAKEN_DEPLOY_KEY`.

L'utilisation de `job.workflow_sha` permet de récupérer la version du code Kraken correspondant au workflow appelé.

## Construction de l'image

Le workflow de construction publie l'image dans GitHub Container Registry (GHCR).

Le déploiement utilise le digest produit par l'étape `build-push`.

La référence construite est :

`ghcr.io/<propriétaire>/<dépôt>@sha256:<digest>`

Le digest permet de référencer précisément le contenu de l'image.

## Protection contre les anciens déploiements

Avant de déployer, le workflow compare :
- `GITHUB_SHA` : le commit qui déclenche le workflow.
- Le dernier commit de `main`, récupéré avec `git ls-remote`.

Si les deux valeurs sont différentes, le déploiement échoue.

Cette vérification empêche un ancien workflow relancé de remplacer une version plus récente dans l'environnement dev.

Pour revenir à une version précédente, le mécanisme prévu est un `git revert`.

## Publication du DAG

Le workflow :
1. Vérifie la présence de `kraken.yml`.
2. Vérifie la présence du digest de l'image.
3. Supprime éventuellement l'ancien DAG au format plat `dags/<job>.py`.
4. Appelle `render_dag.py`.
5. Génère le DAG dans `deployments/dags/dev`.
6. Configure l'identité Git `kraken-bot`.
7. Ajoute les fichiers DAG.
8. Crée un commit de déploiement.
9. Effectue un `git pull --rebase` puis un push vers `main`.

Le push est retenté jusqu'à trois fois en cas de conflit ou d'échec.

## Gestion des erreurs

Le workflow interrompt le déploiement si :
- Le commit n'est plus le dernier commit de main.
- Le digest de l'image est absent.
- Le manifeste est invalide.
- La génération du DAG échoue.
- La publication dans deployments échoue après trois tentatives.

Si aucun `kraken.yml` n'est présent, le workflow indique qu'aucun déploiement n'est nécessaire.

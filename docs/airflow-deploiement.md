# Airflow et synchronisation des déploiements

## Rôle d'Airflow

Apache Airflow orchestre l'exécution planifiée des jobs Kraken.

La configuration utilise Apache Airflow 3.3.2 avec Python 3.12 et le provider Docker.

Dockerfile :

```dockerfile
FROM apache/airflow:3.3.2-python3.12
RUN pip install --no-cache-dir apache-airflow-providers-docker
```

## Docker Compose

Le fichier `airflow/docker-compose.yml` définit deux services :

- `airflow` : serveur Airflow.
- `git-sync` : synchronisation du dépôt `deployments`.

Les deux services partagent le volume Docker `dags-data`.

Airflow utilise le dossier :

`/opt/airflow/dags/current`

Le paramètre `AIRFLOW__CORE__DAGS_FOLDER` définit ce chemin.

## Fonctionnement de git-sync

git-sync récupère le dépôt GitHub `adjafatou/deployments`, branche `main`.

Paramètres principaux :
- `--repo` : dépôt source.
- `--ref=main` : branche à synchroniser.
- `--root=/git` : répertoire racine.
- `--link=current` : lien symbolique vers la version synchronisée.
- `--period=30s` : fréquence de vérification.

Le lien `current` permet à Airflow de consulter la version synchronisée.

## Exécution des jobs

Les DAG utilisent `DockerOperator`.

Cet opérateur demande à Docker de lancer un conteneur à partir de l'image du job.

Le DAG généré prévoit notamment :
- Une image identifiée par digest.
- Un timeout d'exécution.
- Une politique de retries.
- Des variables d'environnement.
- La suppression du conteneur après une exécution réussie (`auto_remove="success"`).

## Exploitation

Pour afficher les services :

```powershell
docker compose -f .\airflow\docker-compose.yml ps
```

Pour consulter les logs de git-sync :

```powershell
docker compose -f .\airflow\docker-compose.yml logs --tail 30 git-sync
```

Pour consulter les fichiers synchronisés :

```powershell
docker exec airflow-airflow-1 ls -laL /opt/airflow/dags/current
```

Ne pas utiliser `docker compose down` pendant la démonstration : cette commande arrête les services et peut perturber les exécutions et l'état d'Airflow.

# Kraken — Documentation technique

## Présentation

Kraken est une chaîne d'intégration et de déploiement continu destinée à automatiser l'exécution de jobs conteneurisés avec Docker et Apache Airflow.

Le projet sépare trois responsabilités :
- Les dépôts des jobs contiennent le code et leur manifeste `kraken.yml`.
- Le dépôt `kraken` contient les workflows GitHub Actions, le générateur de DAG et la configuration Airflow.
- Le dépôt `deployments` contient les DAG générés et consommés par Airflow.

## Architecture générale

```text
Dépôt d'un job
    |
    | Push / Pull Request
    v
GitHub Actions — Kraken
    |
    +--> Validation du manifeste
    |
    +--> Tests et contrôles qualité
    |
    +--> Construction et publication de l'image GHCR
    |
    +--> Récupération du digest SHA-256
    |
    v
render_dag.py
    |
    v
Dépôt deployments
    |
    | Git-sync
    v
Apache Airflow
    |
    v
DockerOperator
    |
    v
Exécution du conteneur du job
```

## Principes importants

- Les workflows automatisent les contrôles et les déploiements.
- Les images sont identifiées par digest afin de garantir une référence immuable.
- Les DAG sont générés automatiquement à partir des manifestes.
- Le dépôt de déploiement est séparé du code des jobs.
- Les changements passent par Git et les contrôles de protection configurés sur les branches.

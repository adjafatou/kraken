# Documentation Kraken

Bienvenue dans la documentation technique du projet Kraken.

## Sommaire

1. [Architecture générale](architecture.md)
2. [Workflow CI/CD](workflow-ci-cd.md)
3. [Génération des DAG](generation-dag.md)
4. [Airflow et déploiement](airflow-deploiement.md)
5. [Qualité, sécurité et rollback](securite-et-rollback.md)

## Résumé

Kraken automatise le contrôle, la construction et le déploiement de jobs conteneurisés.

Les workflows GitHub Actions valident les jobs et construisent les images. Le script `render_dag.py` génère les DAG Airflow à partir des manifestes. Le dépôt `deployments` conserve les DAG générés. Enfin, git-sync transmet les mises à jour à Airflow, qui exécute les jobs avec DockerOperator.

## Dépôts

- `kraken` : workflows, générateur et configuration Airflow.
- `deployments` : DAG générés.
- Dépôts de jobs : code source et manifeste `kraken.yml`.

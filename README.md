# Kraken — CI/CD et orchestration Airflow

Kraken automatise la validation, la construction et le déploiement de jobs conteneurisés avec GitHub Actions, Docker, GHCR et Apache Airflow.

## Architecture

Le projet repose sur trois éléments :
- Les dépôts de jobs : code source et manifeste `kraken.yml`.
- `kraken` : workflows CI/CD, générateur de DAG et configuration Airflow.
- `deployments` : DAG générés et synchronisés avec Airflow.

## Documentation technique

| Document | Contenu |
|---|---|
| [Architecture](docs/architecture.md) | Composants et circulation des données |
| [Workflow CI/CD](docs/workflow-ci-cd.md) | Validation, tests, image et déploiement |
| [Génération des DAG](docs/generation-dag.md) | Validation des manifestes et génération Python |
| [Airflow et déploiement](docs/airflow-deploiement.md) | Docker Compose, Git-Sync et exécution |
| [Sécurité et rollback](docs/securite-et-rollback.md) | Protections GitHub et retour arrière |

## Technologies

- Git et GitHub
- GitHub Actions
- Docker et Docker Compose
- GitHub Container Registry (GHCR)
- Python 3.12 et PyYAML
- Apache Airflow 3.3.2
- DockerOperator et Git-Sync

## Principe de fonctionnement

1. Un job est modifié dans son dépôt.
2. GitHub Actions exécute les contrôles et les tests.
3. L'image Docker est construite et publiée dans GHCR.
4. Le digest de l'image est transmis au générateur `render_dag.py`.
5. Le DAG généré est publié dans `deployments`.
6. Git-Sync récupère les modifications.
7. Airflow orchestre l'exécution du conteneur.

## Exploitation

Les commandes de vérification des services Airflow et de Git-Sync sont documentées dans [Airflow et déploiement](docs/airflow-deploiement.md).

Pour comprendre la procédure de retour arrière, consulter [Sécurité et rollback](docs/securite-et-rollback.md).

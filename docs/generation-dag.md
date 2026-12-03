# Génération des DAG Airflow

## Rôle de render_dag.py

Le script `scripts/render_dag.py` transforme un manifeste `kraken.yml` en fichier Python définissant un DAG Airflow.

Il reçoit les arguments suivants :
- `--manifest` : chemin du manifeste.
- `--dag-id` : identifiant du job.
- `--image` : référence de l'image Docker.
- `--commit` : SHA du commit.
- `--env` : environnement `dev` ou `prod`.
- `--out-dir` : dossier de sortie.

Le fichier généré est placé dans :

`<out-dir>/<env>/<dag-id>-<env>.py`

## Validation du manifeste

Le générateur vérifie notamment :

### Schedule
Le calendrier doit être une chaîne de caractères. Les presets autorisés sont :
`@once`, `@hourly`, `@daily`, `@weekly`, `@monthly`, `@yearly`.

Une expression cron doit comporter cinq champs :
minute, heure, jour du mois, mois et jour de la semaine.

Les valeurs numériques sont contrôlées selon leurs bornes :
- Minutes : 0 à 59.
- Heures : 0 à 23.
- Jour du mois : 1 à 31.
- Mois : 1 à 12.
- Jour de la semaine : 0 à 7.

Les plages inversées et les champs mal formés sont rejetés.

### Paramètres numériques

| Paramètre | Valeur par défaut | Limites |
|---|---:|---:|
| retries | 0 | 0 à 10 |
| retry_delay_minutes | 5 | 1 à 1440 |
| timeout_minutes | 60 | 1 à 1440 |

Les booléens ne sont pas acceptés comme entiers.

### Variables d'environnement

Le champ `env` doit être un dictionnaire dont les clés et les valeurs sont des chaînes de caractères.

### Identifiants et image

Le script vérifie :
- Le format de `dag_id`.
- L'environnement `dev` ou `prod`.
- Le format de la référence d'image avec digest SHA-256.
- Le format du SHA de commit.

## Contenu du DAG généré

Le modèle utilise :
- `DAG` depuis `airflow.sdk`.
- `DockerOperator` depuis le provider Docker.
- Un calendrier défini dans le manifeste.
- Le nombre de retries et le délai associés.
- Un timeout d'exécution.
- Les variables d'environnement du job.
- Une image Docker identifiée par digest.

## Gestion des erreurs

Les erreurs de lecture, de YAML et de validation sont affichées sur la sortie d'erreur. Le script quitte alors avec un code non nul.

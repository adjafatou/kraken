# Qualité, sécurité et retour arrière

## 1. Contrôle qualité

Avant le déploiement, le pipeline doit contrôler le manifeste et exécuter les vérifications prévues par le workflow : tests et contrôles qualité.

Un manifeste invalide doit bloquer la génération du DAG. Une Pull Request ne doit pas pouvoir être fusionnée si un contrôle obligatoire échoue.

Les rapports de tests produits par le workflow sont conservés comme artefacts lorsqu'ils sont configurés.

## 2. Sécurité des images Docker

Les images sont publiées dans GitHub Container Registry (GHCR).

Le déploiement utilise une référence par digest :

`ghcr.io/organisation/job@sha256:<digest>`

Le digest identifie précisément le contenu de l'image. Contrairement à un tag classique, il ne dépend pas d'un nom de version susceptible d'être déplacé.

Le DAG transmet cette référence au DockerOperator.

## 3. Exécution des jobs

Les jobs sont exécutés dans des conteneurs Docker par l'intermédiaire du DockerOperator.

Le DAG généré prévoit :
- une image identifiée par digest ;
- un délai maximal d'exécution ;
- un nombre de tentatives et un délai entre les tentatives ;
- des variables d'environnement ;
- la suppression du conteneur après une exécution réussie.

Les paramètres sont issus du manifeste `kraken.yml` et contrôlés par `render_dag.py`.

## 4. Sécurité des dépôts GitHub

Les dépôts doivent être protégés par des règles de branche adaptées :
- Pull Request obligatoire pour intégrer les changements ;
- contrôles CI requis ;
- approbation par un autre membre ;
- absence de fusion lorsque les contrôles obligatoires échouent.

Une approbation seule ne suffit pas : les contrôles requis doivent également être verts.

La clé SSH `KRAKEN_DEPLOY_KEY` permet au workflow d'écrire dans le dépôt `deployments`. Elle doit rester stockée dans les secrets GitHub et ne jamais être inscrite en clair dans le code.

## 5. Protection contre les anciens déploiements

Avant de publier le DAG dev, le workflow compare le commit déclencheur (`GITHUB_SHA`) au dernier commit de la branche `main` du dépôt du job.

Si les deux SHA sont différents, le déploiement est refusé.

Cela empêche un ancien workflow relancé de remplacer dans `deployments` une configuration plus récente.

Le workflow vérifie également que le digest de l'image est présent avant de poursuivre.

## 6. Procédure de retour arrière (rollback)

Le retour arrière repose sur Git et sur une Pull Request de revert.

Exemple : le calendrier d'un job passe de `0 6 * * *` à `30 6 * * *`.

1. La modification du manifeste est intégrée dans `main`.
2. Le pipeline génère et publie le nouveau DAG dev.
3. Si le changement doit être annulé, on utilise l'action GitHub « Revert » sur la Pull Request fusionnée.
4. Une Pull Request de revert est créée.
5. Un autre membre l'approuve et les contrôles CI sont vérifiés.
6. La Pull Request est fusionnée.
7. Le pipeline traite le nouvel état de `main` et republie le DAG correspondant.
8. Git-Sync récupère le changement et Airflow actualise le DAG.

Le calendrier précédent est ainsi restauré par un nouveau déploiement.

Il ne faut pas relancer un ancien workflow pour revenir en arrière : le contrôle du dernier commit de `main` bloque cette opération.

## 7. Vérifications après rollback

Après la fusion du revert :
- vérifier que le commit de déploiement a été créé dans `deployments` ;
- vérifier que Git-Sync a récupéré le nouveau commit ;
- vérifier le contenu du DAG dans Airflow ;
- vérifier que le calendrier précédent est de nouveau présent.

Le retour arrière doit être démontré dans GitHub et dans Airflow, et pas seulement expliqué dans la documentation.

## 8. Points de vigilance

La présence de règles de protection, d'approbations, d'artefacts et d'exécutions réussies doit être vérifiée directement dans GitHub avant la soutenance.

La documentation décrit le mécanisme prévu ; elle ne remplace pas la preuve de son fonctionnement.

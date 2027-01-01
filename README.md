# Gugules Hardened Images

Gugules Hardened Images fournit des images durcies, reproductibles et prêtes à l’emploi, conçues pour réduire la surface d’attaque tout en conservant une base simple à maintenir.

## Objectifs

- Réduire les vulnérabilités et les composants inutiles
- Proposer des images cohérentes et reproducibles
- Sécuriser les valeurs par défaut
- Faciliter les contrôles et les mises à jour

## Prérequis

- Docker ou un autre moteur compatible OCI
- Git

## Utilisation

Construisez une image depuis la racine du dépôt :

```bash
docker build -t gugules/<nom-image>:<tag> <chemin-du-dockerfile>
```

Exécutez ensuite l’image :

```bash
docker run --rm gugules/<nom-image>:<tag>
```

Adaptez les noms et chemins selon les variantes disponibles dans le dépôt.

## Sécurité

- Utiliser des versions d’images épinglées
- Exécuter les conteneurs avec un utilisateur non privilégié
- Limiter les capacités et le système de fichiers
- Scanner les images avant chaque déploiement
- Ne jamais intégrer de secrets dans les Dockerfiles ou les images

## Tests

Construisez l’ensemble des variantes puis vérifiez qu’elles démarrent correctement et répondent aux exigences de sécurité du projet :

```bash
docker build --tag gugules/hardened:test .
docker run --rm gugules/hardened:test
```

## Contribuer

Les contributions sont les bienvenues :

1. Forkez le dépôt.
2. Créez une branche dédiée.
3. Effectuez vos modifications.
4. Testez les images.
5. Ouvrez une pull request avec le contexte et les résultats des tests.

## Licence

Indiquez ici la licence du projet si elle n’est pas déjà définie dans un fichier `LICENSE`.

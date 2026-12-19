# Lab 10 — Application multi-conteneurs avec Podman Compose

## Préparation des services

![Vérification des outils dans VS Code](captures/01-prerequis.png)

Podman et son fournisseur Compose sont disponibles.

![Dockerfile du service Web](captures/02-web-dockerfile.png)

Le Dockerfile prépare le serveur Node.js sur le port 80.

![Dépendances du service Web](captures/03-web-package.png)

Express est la dépendance du serveur Web.

![Application Node.js dans VS Code](captures/04-web-server.png)

Le serveur renvoie le message d’accueil.

![Dockerfile de l’API](captures/05-api-dockerfile.png)

Le service Flask utilise Python 3.11 et écoute sur le port 5000.

![Dépendances de l’API](captures/06-api-requirements.png)

Flask et psycopg2 permettent d’exécuter l’API et d’accéder à PostgreSQL.

![Code source de l’API](captures/07-api-source.png)

La route /data interroge PostgreSQL et renvoie sa version.

## Configuration Compose

![Services, réseau et volume](captures/08-compose.png)

Le fichier Compose relie Web, API et PostgreSQL au réseau appnet. Le volume pgdata conserve les données.

![Validation de la configuration](captures/09-config.png)

Compose interprète les services, le réseau et le volume.

![Construction et démarrage](captures/11-construction.png)

Podman Compose construit les images et démarre les trois services.

![Page Web dans Chrome](captures/12-web.png)

Le serveur Node.js répond sur le port 8080.

![API Flask dans Chrome](captures/13-api.png)

L’API répond sur le port 5000.

![Version PostgreSQL dans Chrome](captures/14-data.png)

La route /data confirme la communication entre l’API et PostgreSQL.

## Cycle de vie

![Démarrage en mode détaché](captures/15-detache.png)

Les services fonctionnent en arrière-plan.

![État des services](captures/16-services.png)

Les trois conteneurs sont actifs et les ports sont publiés.

![Logs des services](captures/17-logs.png)

Compose regroupe les logs des conteneurs.

![Arrêt des services](captures/18-arret.png)

Les conteneurs restent présents à l’état arrêté.

![Redémarrage des services](captures/19-start.png)

Les trois services sont redémarrés.

![Suppression de l’environnement](captures/20-down.png)

Compose supprime les conteneurs et le réseau. Le volume nommé reste disponible.

![Recréation des services](captures/21-recreation.png)

L’environnement est recréé depuis le fichier Compose.

## Communication interne et variables

![Appel à l’API depuis le conteneur Web](captures/22-dns.png)

Le serveur Web résout le nom api sur le réseau interne et reçoit la version PostgreSQL.

![Variables d’environnement](captures/23-variable.png)

Les services utilisent les noms internes db et api.

![Mise à jour du mot de passe de démonstration](captures/24-password.png)

Le mot de passe du rôle PostgreSQL est mis à jour dans la base existante.

![Variables modifiées dans Compose](captures/25-env-modifie.png)

Les deux services utilisent la nouvelle valeur de démonstration.

![Recréation de PostgreSQL](captures/26-recreate-db.png)

Le conteneur db est recréé en conservant son volume.

![Recréation de l’API](captures/27-recreate-api.png)

L’API charge les variables modifiées.

![Vérification après modification](captures/28-data-apres.png)

La connexion PostgreSQL fonctionne avec la nouvelle configuration.

## Persistance des données

![Création de la table test](captures/29-table.png)

La table test est créée dans PostgreSQL.

![Insertion de la ligne Docker](captures/30-insertion.png)

Une ligne est insérée dans la table.

![Arrêt et suppression des conteneurs](captures/31-down-volume.png)

Le volume pgdata reste disponible après la suppression des conteneurs.

![Relance de l’environnement](captures/32-relance.png)

Compose recrée les trois services.

![Lecture des données persistantes](captures/33-persistance.png)

La ligne Docker est toujours présente dans la table.

## Modification d’un service

![Nouvelle route dans l’API](captures/34-api-modifie.png)

La route /hello renvoie le nouveau message.

![Reconstruction de l’image API](captures/35-build-api.png)

Compose reconstruit uniquement l’image de l’API.

![Mise à jour du service API](captures/36-up-api.png)

Le service est recréé avec son image mise à jour.

![Nouvelle route dans Chrome](captures/37-hello.png)

L’API renvoie le message attendu.

![Construction Web sans cache](captures/38-no-cache.png)

Toutes les couches du service Web sont reconstruites.

## Mise à l’échelle

![Configuration des ports pour les réplicas](captures/39-ports-scale.png)

Des ports locaux distincts sont attribués automatiquement aux trois réplicas.

![Lancement de trois réplicas Web](captures/40-scale.png)

Compose crée les trois instances du service Web.

![Liste des réplicas](captures/41-replicas.png)

Les trois instances Web sont actives sur des ports différents.

![Réponses des trois instances](captures/42-reponses.png)

Chaque réplique renvoie le même message Web.

![Arrêt de l’environnement](captures/43-fin.png)

Le volume de données reste conservé. Le port 8080 est réutilisable.

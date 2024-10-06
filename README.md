# Rendu TD AI14

Auteurs : Nam Khanh Nguyen et Yechao Sun

## Exercice 2 : Base de Données (Postgres)

1. **Récupérer une image Postgres :**

   * **docker pull postgres** // Télécharge la dernière version de l'image PostgreSQL depuis Docker Hub.
   * **docker images** // Consulter les images existantes
   * **docker inspect postgres** // Consulter une image spécifique

2. **Lancer un conteneur BD Postgres :**

   Commande :

   ```bash
   docker run --name Mypsql -p 5432:5432 -e POSTGRES_PASSWORD=MyPassword -d postgres
   ```

   * `--name Mypsql` donne un nom au conteneur.
   * `-p 5432:5432` mappe le port 5432 de la machine hôte au port 5432 du conteneur (port par défaut pour Postgres).
   * `-e POSTGRES_PASSWORD=MyPassword` configure le mot de passe de l'utilisateur `postgres`.
   * `-d` exécute le conteneur en arrière-plan (mode détaché).
   * `postgres` est l'image à utiliser.

3. **Lancer un conteneur Adminer (gestionnaire de base de données) :**

   Commande :

   ```bash
   docker run --name myadminer -p 8080:8080 -d adminer
   ```

    * `--name myadminer` nomme le conteneur.
    * `-p 8080:8080` mappe le port 8080 du conteneur au port 8080 de l'hôte.
    * `-d` exécute en mode détaché.
    * `adminer` est l'image à utiliser. Adminer est un outil de gestion de base de données léger.

4. **Se connecter à la base de données via Adminer :**

   * Accéder à `http://localhost:8080` dans un navigateur. Les informations de connexion sont :
     * **System:** `postgres`
     * **Server:** `172.17.0.1`
     * **Username:** `postgres`
     * **Password:** `MyPassword`
     * **Database:** `postgres`

5. **Utiliser Adminer pour manipuler la base de données :**

    * Pour créer une table "user" :
      * Cliquer sur "Create table"
      * Nommer-la "user"
      * Ajouter les colonnes nécessaires (par exemple, id, nom, email)

    * Pour ajouter des lignes :
      * Sélectionner la table "user"
      * Cliquer sur "New item"
      * Remplisser les champs et sauvegarder

    * Pour afficher le contenu :
      * Sélectionner la table "user"
      * Cliquer sur "Select data"

6. **Afficher les logs et la consommation des ressources des conteneurs :**

   Commandes :

   ```bash
   docker logs Mypsql
   docker stats Mypsql
   ```

     * `docker logs Mypsql` montre les logs du conteneur `Mypsql`.
     * `docker stats Mypsql` affiche la consommation de ressources (CPU, mémoire) en temps réel pour le conteneur `Mypsql`.

7. **Fichier Docker-Compose pour simplifier la configuration :**

   ```yaml
   version: '3.1'
   services:
     db:
       image: postgres
       restart: always
       ports:
         - "5432:5432"
       environment:
         POSTGRES_PASSWORD: example
     adminer:
       image: adminer
       restart: always
       ports:
         - "8080:8080"
   ```

   * Nous définissons deux services : db (PostgreSQL) et adminer.
   * Pour db, nous spécifions l'image PostgreSQL, configurons un redémarrage automatique, mappons les ports et définissons le mot de passe.
   * Pour adminer, nous spécifions l'image Adminer, configurons un redémarrage automatique et mappons les ports.

   * Pour lancer  :
     * Mettre le fichier **docker-compose.yml** dans le répertoire actuel
     * **docker-compose up -d**
     * **docker-compose down** pour arrêter les conteneurs

## Exercice 3 : Proxy Web

1. **Créer deux sites web simples avec deux serveurs web (Nginx) :**

   Fichier `docker-compose.yml` pour les deux serveurs web :

   ```yaml
   version: '3'

    services:
    web1:
        image: nginx
        volumes:
        - ./web1:/usr/share/nginx/html

    web2:
        image: nginx
        volumes:
        - ./web2:/usr/share/nginx/html

    proxy:
        image: nginx
        volumes:
        - ./proxy-conf:/etc/nginx/conf.d
        ports:
        - "80:80"
        depends_on:
        - web1
        - web2
   ```

    * a. Création de deux sites web simples (web1 et web2) :
      * Nous utilisons l'image nginx pour les deux services web.
      * Les volumes mappent les répertoires locaux ./web1 et ./web2 aux répertoires de contenu de Nginx dans les conteneurs.
      * Cela permet de servir du contenu statique différent pour chaque site.

    * b. Création d'un serveur proxy :
      * Nous utilisons également une image nginx pour le proxy.
      * Le volume ./proxy-conf:/etc/nginx/conf.d permet de monter notre configuration de proxy personnalisée.
      * Le port 80 du conteneur est exposé sur le port 80 de l'hôte.
      depends_on assure que les services web1 et web2 sont démarrés avant le proxy.

    * Pour que cette configuration fonctionne correctement, on crée la structure de répertoires comme suivante :

    ```bash
    projet/
    ├── docker-compose.yml
    ├── web1/
    │   └── index.html
    ├── web2/
    │   └── index.html
    └── proxy-conf/
        └── default.conf
    ```

    * Fichier de configuration du proxy (`proxy-conf/default.conf`) : On utilise le fichier fourni dans l'énoncé :

    ```nginx
    server {
        listen 80;
        server_name site1.localhost;
        location / {
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_buffering off;
            proxy_request_buffering off;
            proxy_http_version 1.1;
            proxy_intercept_errors on;
            proxy_pass http://web1:80;
        }
    }

    server {
        listen 80;
        server_name site2.localhost;
        location / {
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_buffering off;
            proxy_request_buffering off;
            proxy_http_version 1.1;
            proxy_intercept_errors on;
            proxy_pass http://web2:80;
        }
    }
    ```

    * Explication du fichier de configuration :
      * Deux blocs server sont définis, un pour chaque site.
      * Chaque bloc écoute sur le port 80 et répond à un nom de serveur spécifique (site1.localhost et site2.localhost).
      * Les directives proxy_set_header configurent les en-têtes HTTP pour le proxy inverse.
      proxy_pass redirige les requêtes vers le service approprié (web1 ou web2).

    * Créer les répertoires web1 et web2 dans le répertoire actuel et y placer des fichiers HTML affichables, par exemple `web1/index.html` :

   ```html
    <!DOCTYPE html>
    <html>
    <head>
        <title>Site 1</title>
    </head>
    <body>
        <h1>Welcome to Web1!</h1>
        <p>This is the homepage for Web1</p>
    </body>
    </html>
    ```

    `web2/index.html` :

     ```html
    <!DOCTYPE html>
    <html>
    <head>
        <title>Site 2</title>
    </head>
    <body>
        <h1>Welcome to Web2!</h1>
        <p>This is the homepage for Web2</p>
    </body>
    </html>
    ```

   * Démarrer Docker dans le répertoire actuel : **docker-compose up -d**.
   * Tester : accéder à http://site1.localhost (et http://site2.localhost) et il va afficher le contenu placé dans le fichier HTML.

## Exercice 4 : Traefik

Traefik est un reverse proxy et un load balancer qui facilite le déploiement de microservices. Il s'intègre  bien avec Docker et offre des fonctionnalités utiles comme la découverte automatique de services et le support de Let's Encrypt pour les certificats SSL/TLS.

Les différentes étapes de cet exercice sont les suivantes :

1. Créer un fichier docker-compose.yml pour Traefik et le service whoami
2. Expliquer la configuration
3. Lancer les services et les tester

Commençons par créer le fichier docker-compose.yml :

```yaml
version: "3.3"

services:

  traefik:
    image: "traefik:v3.1"
    container_name: "traefik"
    command:
      #- "--log.level=DEBUG"
      - "--api.insecure=true"
      - "--providers.docker=true"
      - "--providers.docker.exposedbydefault=false"
      - "--entryPoints.web.address=:80"
    ports:
      - "80:80"
      - "8080:8080"
    volumes:
      - "/var/run/docker.sock:/var/run/docker.sock:ro"

  whoami:
    image: "traefik/whoami"
    container_name: "simple-service"
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.whoami.rule=Host(`whoami.localhost`)"
      - "traefik.http.routers.whoami.entrypoints=web"
```

Explication de la configuration :

1. Service Traefik :
   * Utilise l'image `traefik:v3.1`
   * Configuration via les commandes :
     * `--api.insecure=true` : Active l'API Traefik en mode non sécurisé (à utiliser uniquement en développement)
     * `--providers.docker=true` : Permet à Traefik de détecter les services Docker
     * `--providers.docker.exposedbydefault=false` : N'expose pas automatiquement tous les conteneurs
     * `--entrypoints.web.address=:80` : Définit un point d'entrée nommé "web" sur le port 80
   * Ports exposés :
     * 80:80 pour le trafic HTTP
     * 8080:8080 pour le dashboard Traefik
   * Volume :
     * Monte le socket Docker pour permettre à Traefik d'interagir avec Docker

2. Service Whoami :
   * Utilise l'image `traefik/whoami`, un service simple qui renvoie des informations sur la requête HTTP
   * Labels :
     * `traefik.enable=true` : Permet à Traefik de gérer ce service
     * `traefik.http.routers.whoami.rule=Host(`whoami.localhost`)` : Définit la règle de routage basée sur le nom d'hôte
     * `traefik.http.routers.whoami.entrypoints=web` : Utilise le point d'entrée "web" défini précédemment

Pour tester cette configuration :

1. Sauvegarder le fichier docker-compose.yml dans un nouveau répertoire.

2. Dans ce répertoire, exécuter :

   ```bash
   docker-compose up -d
   ```

3. Ajouter l'entrée suivante au fichier hosts :

   ```bash
   127.0.0.1 whoami.localhost
   ```

4. Tester les services :
   * Accéder à `http://whoami.localhost` dans le navigateur. On voit les informations renvoyées par le service whoami.
   * Accéder à `http://localhost:8080` pour voir le dashboard Traefik.

5. Pour voir les logs en temps réel :

   ```bash
   docker-compose logs -f
   ```

6. Pour arrêter les services :

   ```bash
   docker-compose down
   ```

Cette configuration démontre comment Traefik peut être utilisé comme reverse proxy pour des services Docker. Il détecte automatiquement les nouveaux services et les rend accessibles selon les règles définies dans leurs labels.

Avantages de Traefik par rapport à la configuration Nginx de l'exercice précédent :

1. Traefik détecte les nouveaux services et les configure automatiquement.
2. Pas besoin de reconfigurer le proxy lors de l'ajout de nouveaux services.
3. Offre une vue d'ensemble des services et des routes.
4. Support de Let's Encrypt intégré ce qui facilite la mise en place de HTTPS.

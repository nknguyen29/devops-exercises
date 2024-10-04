# AI14 TD Docker

## EX2
- 1. Récupérer une image postgres (SGBD)
    * **docker pull postgres**
    * **docker images** (Consulter les images existantes)
    * **docker inspect postgres** (Consulter une image spécifique)

- 2. Lancer un conteneur BD (En suivant les indications disponibles sur le lien Docker Hub de l’image)
    * **docker run --name Mypsql -p 5432:5432 -e POSTGRES_PASSWORD=MyPassword -d postgres**
- 3. Lancer un conteneur adminer (database manager)
    * **docker run --name adminer -p 8080:8080 -d adminer**
- 4. Connecter à votre base de données via adminer :
    * a. Accéder à **localhost:8080** via le navigateur
    * b. Entrée correspondante:  system : postgres ; server : 172.17.0.1 ; username : postgres ; password : MyPassword; Database : postgres
- 5. Utiliser adminer pour créer, modifier votre base de données
    * a. Créer une table « user »
    * b. Ajouter des lignes dans cette table
    * c. Afficher le contenu de cette table
- 6. Afficher les logs, la consommation des ressources de vos conteneurs
    * a. Docker logs et docker stats
- 7. Donner le fichier docker-compose pour faciliter la configuration de toute cette partie
    * Créer un fichier **docker-compose.yml** dans le répertoire actuel et y ajouter le contenu fourni par l'énoncé.
    * **docker-compose up -d**
    * **docker-compose down**

## EX3
- Proposer une solution de reverse proxy via docker-compose qui permet de créer deux siteweb (simples : web1 et web2) lancés sur deux serveurs web (Nginx ou apache) différents et créer un serveur de proxy qui va rediriger les requête vers le site 1 ou site 2 selon l’url : site1.localhost ou site2.localhost:
    * Préparer la configuration du fichier docker-compose.yml : ajouter les informations des services et du proxy fournies dans l'énoncé au fichier docker-compose.yml.
    * Créer un fichier de configuration Nginx (ajouter les informations de l'indice de l'énoncé dans ./proxy-conf/default.conf).
    * Créer les répertoires web1 et web2 dans le répertoire actuel et y placer des fichiers HTML affichables, par exemple index.html:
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
    * Démarrer Docker dans le répertoire actuel : **docker-compose up -d**.
    * Tester : accéder à http://site1.localhost (et http://site2.localhost) et il va afficher le contenu placé dans le fichier HTML.

## EX4
- Expliquer le service "Traefik"

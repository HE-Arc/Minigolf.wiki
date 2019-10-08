# Dockerization du backend

* [fil rouge](https://www.digitalocean.com/community/tutorials/how-to-set-up-laravel-nginx-and-mysql-with-docker-compose)
* Ajouter dans le Dockerfile **avant** la ligne "curl",  `nano \`
* Changer les mapping de ports dans le docker-compose:
  * Nginx Service: 80:80 devient 8080:80
* S'assurer qu'on a pas déjà un services qui écoute localement sur le port 3306
* Si problème lors de l'étape 8 lors de l'exécution de la commande `docker-compose up -d`, si l'erreur provient de "mysql-client", il suffit de remplacer la ligne "mysql-client \" dans le Dockerfile par "mariadb-client \".


Output de `docker ps` après premier run de `docker-compose up`:
```shell
CONTAINER ID        IMAGE                  COMMAND                  CREATED             STATUS              PORTS                                        NAMES
2064f40f04cc        nginx:alpine           "nginx -g 'daemon of…"   3 minutes ago       Up 3 minutes        0.0.0.0:443->443/tcp, 0.0.0.0:8080->80/tcp   webserver
2aa482d2c53e        digitalocean.com/php   "docker-php-entrypoi…"   8 minutes ago       Up 8 minutes        9000/tcp                                     app
afc0fbfc2c64        mysql:5.7.22           "docker-entrypoint.s…"   8 minutes ago       Up 4 minutes        0.0.0.0:3306->3306/tcp                       db
```

## Database

En plus du compte root il existe un second compte plus restrictif pour l’accès à la db:
* username: swiped
* pw: root

## En vrac

* Tinker + PsySH: `docker-compose exec app php artisan tinker`


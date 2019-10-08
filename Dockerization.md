# Dockerization du backend

* [fil rouge](https://www.digitalocean.com/community/tutorials/how-to-set-up-laravel-nginx-and-mysql-with-docker-compose)
* Ajouter dans le Dockerfile **avant** la ligne "curl",  `nano \`
* Changer le mapping des ports dans le docker-compose:
  * Nginx Service: 80:80 devient 8080:80
  * S'assurer qu'aucun service local n'utilise le 3306
* Si problème lors de l'étape 8 lors de l'exécution de la commande `docker-compose up -d`, si l'erreur provient de "mysql-client", il suffit de remplacer la ligne "mysql-client \" dans le Dockerfile par "mariadb-client \".


Output de `docker ps` après premier run de `docker-compose up`:
```shell
CONTAINER ID        IMAGE                  COMMAND                  CREATED             STATUS              PORTS                                        NAMES
2064f40f04cc        nginx:alpine           "nginx -g 'daemon of…"   3 minutes ago       Up 3 minutes        0.0.0.0:443->443/tcp, 0.0.0.0:8080->80/tcp   webserver
2aa482d2c53e        digitalocean.com/php   "docker-php-entrypoi…"   8 minutes ago       Up 8 minutes        9000/tcp                                     app
afc0fbfc2c64        mysql:5.7.22           "docker-entrypoint.s…"   8 minutes ago       Up 4 minutes        0.0.0.0:3306->3306/tcp                       db
```

## Commandes utiles

* `systemctl start docker`: docker daemon
* `systemctl enable docker`: docker daemon (permanent)
* `docker-compose up --build`: build les services
* `docker-compose up`: démarre les services
* `docker-compose build --no-cache`: réinitialise les services
* `docker-compose stop`: met les services en stand-by
* `docker-compose down`: coupe les services
* `docker-compose exec nom--du-service command-à-executer`: execute la commande dans le service
  * `docker-compose exec nom--du-service /bin/bash`: ouvre un terminal dans le service
* `docker image rm $(docker images -a -q)`: force la suppression de toutes les images

* `docker images ls`: affiche les images
* `docker image rm id-de-l-image`: efface l'image
* `docker image rm --force id-de-l-image`: force
* `docker image rm $(docker images -a -q)`: supprime en masse
* `docker container ls`: affiche les containers actifs
* `docker volume ls`: affiche les volumes locaux
* `docker volume rm nom-du-volume`: supprime le volume

## Portainer

UI pour le management des containers
* `docker run -d -p 9000:9000 -v /var/run/docker.sock:/var/run/docker.sock portainer/portainer`: run portainer

## En vrac

* Tinker + PsySH: `docker-compose exec app php artisan tinker`


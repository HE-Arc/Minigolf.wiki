## SSH
### Connexion
`ssh poweruser@srvz-webapp.he-arc.ch -p 2201`
### Clonage de la branch dev dans ~/www/html
`git clone --single-branch --branch deploy https://github.com/HE-Arc/Minigolf.git `
## Frontend

*~/www/html/Minigolf/Frontend*

### Variables d'environements
Renommer `.env-example` en `.env` et modifier les lignes suivantes :
```
MAPS_API=AIzaSyDHteX2ozIbX_Yc_ovhbzN_ehRrS6nGIpY
API_HOST=https://swiped.srvz-webapp.he-arc.ch/api/
```
### Installation avec NPM
Installer les dépendances de packages : `npm install`  
Créez votre application avec webpack et minifiez les JS & CSS : `npm run build` qui va en fond lancer `nuxt build`  

### PM2
PM2 est un gestionnaire de processus pour le moteur d’exécution JavaScript Node.js.  
PM2 va nous permettre de lancer nuxt en fond et va s'assurer qu'il soit diponible.

#### Installation
L'installation se fait avec NPM : `npm install pm2 -g`

#### Lancer Nuxt
Lancer `npm run start` avec npm : `pm2 start npm -- start`

#### Tools
`pm2 ls` : Liste les processus
`pm2 delete [pid]` : Supprime le processus qui correspon au pid

## Backend

*~/www/html/Minigolf/Frontend*


### Variables d'environements
Renommer `.env-example` en `.env` et modifier les lignes suivantes :
```
APP_URL=https://swiped.srvz-webapp.he-arc.ch/api/
DB_DATABASE=minigolf
L5_SWAGGER_BASE_PATH=/api
```
### Installation avec Composer
Récupérecer les dépendances : `composer update`
Installer les dépendances : `composer install`.

Si un problème survient lors de la récupération il est possible de de supprimer le fichier `vendor` et de recommencer la procédure.

### Configuration de Laravel avec Artisan
Générer la clé de l'application Laravel : `php artisan key:generate`

Générer la documentation de l'API Swagger : `php artisan l5-swagger:generate`

Génère une clé dans le fichier d'environement utilisé pour signé les tokens : `php artisan jwt:secret`

#### Base de donnée

Modifier `~/www/html/Minigolf/Backend/config/database.php` :
```
// ...
'connections' => [
    // ...
    'mysql' => [
        'driver' => 'mysql',
        'host' => env('MYSQL_HOST', env('DB_HOST', 'localhost')),
        'port' => env('MYSQL_PORT', env('DB_PORT', '3306')),
        'database' => env('GROUPNAME', env('DB_DATABASE', 'forge')),
        'username' => env('GROUPNAME', env('DB_USERNAME', 'forge')),
        'password' => env('PASSWORD', env('DB_PASSWORD', '')),
        'unix_socket' => env('DB_SOCKET', ''),
        'charset' => 'utf8mb4',
        'collation' => 'utf8mb4_unicode_ci',
        'prefix' => '',
        'prefix_indexes' => true,
        'strict' => true,
        'engine' => null,
    ],
    // ...
],
// ...
```

Migration de la base de donnée : `php artisan migrate:refresh`

Peuplement de la base de donnée : `php artisan db:seed`

## NGinx

La parie root pointe sur la partie public de Laravel ou il y a le point d'entré `index.php`.

NGinx test ensuite si l'URI' correspond à .../api ou à .../docs, si c'est le cas alors l'on pointe sur le point d'entré de Laravel définit dans la partie root.

Si aucune des URI ne correspond, alors on définit un reverse-proxy qui va pointer sur le server Node.js qui est sur le même server mais qui écoute sur le port :3000

`var/www/html/config/nginx.conf : `

```
server {
    \\...
    root /var/www/html/Minigolf/Backend/public;
    index index.php index.html index.htm;

    location /api {
        try_files $uri $uri/ /index.php$is_args$args;
    }

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
    \\...
}
```

#### Tools
`sudo service nginx stop` : Stop le server NGinX  
`sudo service nginx start` : Démarre le server NGinX  
`sudo service nginx restart` : Redémarre le server NGinX  

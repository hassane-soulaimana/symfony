# Projet Symfony
# Étape 1 : Vérification des prérequis

## Docker

Vérification de l'installation de Docker :

```bash
docker --version
```

Vérification de Docker Compose :

```bash
docker compose version
```

Ces commandes permettent de vérifier que Docker et Docker Compose sont correctement installés sur la machine.

### Capture d'écran

![alt text](screenshots/docker.png)

---

## Composer

Vérification de Composer :

```bash
composer --version
```

Cette commande permet de vérifier que Composer est installé.

### Capture d'écran

![vérification de Composer.](screenshots/compose.png)

---

## Symfony CLI

Vérification de Symfony CLI :

```bash
symfony --version
```

Cette commande permet de vérifier que Symfony CLI est installé.

### Capture d'écran

Insérer ici la capture d'écran de la vérification de Symfony CLI.

---

---

## Étape 3 : docker-compose.yml

Ce fichier orchestre tous les conteneurs nécessaires au projet.

**Service `app`** — Exécute PHP 8.2-FPM pour faire tourner Symfony. Les fichiers sources sont partagés avec le conteneur via un volume, ce qui permet d'éditer le code sans redémarrer.

**Service `webserver`** — Lance Nginx exposé sur le port `8080`. Il reçoit les requêtes HTTP et les transmet au conteneur PHP via FastCGI.

**Service `database`** — Lance MySQL 8.0 exposé sur le port `3306`. Les variables d'environnement créent automatiquement la base `symfony` avec l'utilisateur `symfony`.

**Service `adminer`** — Interface légère d'administration de la base de données, accessible sur `http://localhost:8081`.

**Service `phpmyadmin`** — Interface graphique complète pour MySQL, accessible sur `http://localhost:8082`.

**Réseau `symfony_network`** — Tous les conteneurs partagent ce réseau interne de type `bridge`, ce qui leur permet de communiquer par nom de conteneur.

**Volumes nommés** — `db_data`, `app_cache`, `app_logs`, `nginx_logs`, `phpmyadmin_data` : permettent de conserver les données même si les conteneurs sont supprimés.

---

## Étape 4 : nginx/default.conf

Ce fichier configure le serveur web Nginx pour servir l'application Symfony.

- `listen 80` : écoute les requêtes HTTP entrantes.
- `root /var/www/html/public` : pointe vers le dossier `public/` de Symfony, où se trouve `index.php`.
- `location /` avec `try_files` : redirige toutes les URLs vers `index.php` pour que le routeur Symfony les traite.
- `location ~ \.php$` : transmet les fichiers PHP au conteneur `app` via FastCGI sur le port `9000`.
- `location ~ /\.ht` : bloque l'accès aux fichiers `.htaccess` pour des raisons de sécurité.

---

## Étape 5 : Dockerfile

Ce fichier construit l'image PHP personnalisée du projet.

- `FROM php:8.2-fpm` : part de l'image officielle PHP 8.2 avec FPM.
- `apt-get install curl unzip git` : installe les outils nécessaires au téléchargement de Composer.
- Les deux lignes `RUN curl...` téléchargent et installent Composer globalement dans `/usr/local/bin/composer`.

---

## Étape 6 : Installation de Symfony

```bash
symfony new app  --webapp
```

Installe Symfony 7.2 avec toutes les dépendances web dans le dossier `app/`.

---

## Étape 7 : Configuration de la base de données

Modification du fichier `app/.env` :

```env
APP_ENV=dev
APP_SECRET="votre_cle_secrete"
DATABASE_URL="mysql://symfony:symfony@symfony_db:3306/symfony"
```

`symfony_db` correspond au nom du conteneur MySQL défini dans `docker-compose.yml` — c'est le nom d'hôte résolu automatiquement par Docker.

### Génération d'une clé secrète forte

```bash
openssl rand -hex 32
```

![Génération de la clé](screenshots/secret.png)

---

## Étape 8 : Démarrage et permissions

```bash
docker compose up -d
```

![Docker Compose up](screenshots/lancer.png)
![Conteneurs actifs](screenshots/docker%20ps.png)

Entrée dans le conteneur et attribution des droits :

```bash
docker exec -it symfony_app bash
chown -R www-data:www-data /var/www/html
chmod -R 775 /var/www/html/var
exit
```

---

## Étape 9 : Vérification des services

| Service     | URL                        |
|-------------|----------------------------|
| Symfony     | http://localhost:8080       |
| Adminer     | http://localhost:8081       |
| phpMyAdmin  | http://localhost:8082       |
| MySQL       | localhost:3306              |

![Page Symfony](screenshots/symfony%207.png)
![phpMyAdmin](screenshots/mysql.png)
![Adminer](screenshots/admin.png)

---

## Étape 10 : Migrations Doctrine

```bash
php bin/console make:migration
php bin/console doctrine:migrations:migrate
```

![Migration](screenshots/migratiion.png)

---

## Étape 11 : Développement de l'application
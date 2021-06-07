# Organisation des configurations
Les fichiers de configuration du service web se trouvent [ici](https://github.com/Mathis-Dory/projet-admin/tree/main/WEB).

Ils ont organisés de la manière suivante :

* Le fichier `etapes_config` est un fichier texte qui rassemble plusieurs commandes utiles à la configuration du service.
* Le Dockerfile permet la création d'une image Docker.
* Le dossier `sites` contient les différentes pages PHP et HTML des sites.
* Le dossier `conf` contient les configurations des différents sites.

# Maintenance
## Procédure pour mettre à jour le(s) logiciel(s) serveur
* Vérifier la version Nginx `nginx -v`
* Faire une backup `cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf.backup`
* Installer les dépendances `sudo apt-get install software-properties-common python-software-properties`
* Ajouter le repository `sudo add-apt-repository ppa:nginx/stable`
* Update `sudo apt-get update`
* Reinstaller Nginx `sudo apt-get install nginx`
* Répondre `No` à la question pour utiliser l'ancienne configuration

## Procédure en cas d'ajout d'une nouvelle page web
* Créer une page web et placer là dans le dossier correspondant au bon site dans le dossier `sites`
* Se rendre dans le fichier conf du site correspondant
* Ajouter la localisation du fichier en se basant sur les exemples déjà présents ( ex: ` location = /test.html {
            root /var/www/b2b/;
            internal;
    }
`
* Ne pas oublier de faire le COPY dans le Dockerfile

## Procédure en cas d'ajout d'un nouveau site

* Créer un nouveau fichier de configuration dans le dossier `conf` avec le nom du site.
* Écrire une configuration en se basant sur une déjà réalisée et en modifiant ce qui doit l'être.
* Renseigner le domain sur site dans le DNS en utilisant un `CNAME`.
* Ne pas oublier de l'ajouter dans le Dockerfile.
# Troubleshooting
## Procédures et collecte d'information
En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug :

* Logs : les logs se trouvent dans le container docker `/var/log/nginx/error.log` et `/var/log/nginx/access.log`/
* Des logs peuvent aussi être accessible avec la commande `docker logs <nom du container>`
* Procédure de test 1 : Vérifier la configuration du serveur Nginx avec `nginx -t`
* Procédure de test 2 : Vérifier le code PHP / HTML

## Erreurs fréquentes

* Erreurs de syntaxe dans le code PHP:
     + Il faut vérifier les logs dans le fichier `/var/log/nginx/error.log` et `/var/log/php7.4-fpm.log`.
* Erreur 500:
     + Vérifier les logs dans le `/var/log/nginx/error.log`.
     + Vérifier que le container tourne avec `docker ps`.
* Erreur de localisation dans les fichiers `.conf`:
     + Il faut bien indiquer l'emplacement exact des fichiers `.html / .php` (dans notre cas `/var/www/`).

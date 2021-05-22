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

# Troubleshooting
## Procédures et collecte d'information
En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug :

* Logs : Fichiers /X/Y/logs.log
* Procédure de test 1 : Taper la commande "...." pour tester la joignabilité du service. Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.
* Procédure de test 2 : Taper la commande "...." pour tester si le service répond XX à une requête YY. Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.
## Erreurs fréquentes
* Oubli de la configuration des ports UDP => le service n'est pas joignable
* Permissions incorrectes sur le fichier XXX => La page demandée ne s'affiche pas
* ...
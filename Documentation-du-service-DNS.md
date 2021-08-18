### Introduction 

Suite à l'analyse DNS, le choix du serveur a été porté pour BIND9 (Berkley Internet Name Daemon). C'est le serveur DNS le plus utilisé sur le WEB, spécialement sur les systèmes de type UNIX (Explication : Famille de systèmes d'exploitation multitâche et multi-utilisateur) et est devenu un standard.  

Plus d'information sur l'analyse DNS : [ici](https://github.com/Mathis-Dory/projet-admin/wiki/Analyse-du-service-DNS#choix-descriptif-pr%C3%A9cis-et-justification-de-la-solution).  

## Arborescence SOA externe
```
/
├── config 
│   ├── db.l1-2.ephec-ti.be 
│   ├── named.conf    
│   ├── named.conf.default-zones
│   ├── named.conf.local
│   └── named.conf.options 
└── Dockerfile  

```
* **`main.cf`** fait référence au fichier de configuration du serveur Postfix. Il contient plusieurs paramètres dont la plupart restent à leurs valeurs par défaut.







# Organisation des configurations
Les fichiers de configuration du service A se trouvent ici (lien vers le répertoire github correspondant).

Ils ont organisés de la manière suivante :

* Les utilisateurs sont définis dans le fichier xxx.cfg
* Le service principal est configuré dans le fichier yyy.cfg
* ...
* ...
# Maintenance
## Procédure pour mettre à jour le(s) logiciel(s) serveur
<Liste des commandes avec explication de chaque étape>

## Procédure en cas d'ajout d'un nouvel utilisateur
<Liste des commandes avec explication de chaque étape>

## Procédure en cas de départ d'un employé
<Liste des commandes avec explication de chaque étape>

## Procédure en cas d'ajout d'une nouvelle page web
<Liste des commandes avec explication de chaque étape>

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
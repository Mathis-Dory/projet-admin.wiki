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

* **`db.l1-2.ephec-ti.be`**
```
;
; BIND data file for local loopback interface
;
$ORIGIN l1-2.ephec-ti.be.
$TTL    604800
@       IN      SOA     ns.l1-2.ephec-ti.be. admin.l1-2.ephec-ti.be. (
                              1         ; Serial
                         604800         ; Refresh
                          86400         ; Retry
                        2419200         ; Expire
                         604800 )       ; Negative Cache TTL
;
@       IN      NS      ns.l1-2.ephec-ti.be.
@       IN      A       135.125.101.213
@       IN      AAAA    fe80::f816:3eff:fe12:95f8
@       IN      MX      10      mail
ns      IN      A       135.125.101.213
        IN      AAAA    fe80::f816:3eff:fe12:95f8
www     IN      A       135.125.101.244 
        IN      AAAA    fe80::f816:3eff:fe3e:2494
b2b     IN      CNAME   www
intranet        IN      CNAME   www
mail    IN      A       135.125.101.213
        IN      AAAA    fe80::f816:3eff:fe12:95f8
smtp    IN      CNAME   mail
pop3    IN      CNAME   mail
sip     IN      A       135.125.101.244
        IN      AAAA    fe80::f816:3eff:fe3e:2494
_sip._udp.l1-2.ephec-ti.be.    SRV 0 0 5060 sip
```

**`db.l1-2.ephec-ti.be`** fait référence au fichier de zone relié directement au fichier de configuration. Un fichier zone est un fichier en texte brut stocké dans un serveur DNS qui contient la représentation réelle de la zone et contient tous les enregistrements pour chaque domaine de la zone. Nous pouvons retrouver plusieurs enregistrements dans ce fichier : A, AAAA, CNAME, MX, SOA, NS, ...  
Pour d'avantages d'informations concernant les enregistrements DNS : [https://www.cloudflare.com/fr-fr/learning/dns/dns-records/](https://www.cloudflare.com/fr-fr/learning/dns/dns-records/).

* **`named.conf`**
```
// This is the primary configuration file for the BIND DNS server named.
//
// Please read /usr/share/doc/bind9/README.Debian.gz for information on the 
// structure of BIND configuration files in Debian, *BEFORE* you customize 
// this configuration file.
//
// If you are just adding zones, please do that in /etc/bind/named.conf.local

include "/etc/bind/named.conf.options";
include "/etc/bind/named.conf.local";
include "/etc/bind/named.conf.default-zones";
```
Le fichier **`named.conf`**  inclut la configuration globale du service DNS du serveur de noms primaire. De plus, il regroupe les autres fichiers de configurations.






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
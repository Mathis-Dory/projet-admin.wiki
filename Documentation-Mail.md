### Introduction 
> Petite précision : la configuration mail n'a pas été faite ou du moins non terminée (responsable configuration mail : Gabrielle Cruz).

Comme convenu dans l'Analyse Mail, le choix s'est porté vers l'utilisation du serveur de messagerie électronique **`Postfix`** et le serveur IMAP et POP3 **`Dovecot`**.  
Plus d'information sur l'Analyse mail : [ici](https://github.com/Mathis-Dory/projet-admin/wiki/Analyse-du-service-Mail#choix-descriptif-pr%C3%A9cis-et-justification-de-la-solution).

## Arborescence Postfix
```
/dmz/mail/postfix
├── etc  
│   └── postfix  
│       ├── main.cf  
│       └── master.cf  
└── var  
    ├── spool  
    │   ├── postfix  
    │   └── mail  
    └── log  
        └── maillog
```
* **`main.cf`** fait référence au fichier de configuration du serveur Postfix. Il contient plusieurs paramètres dont la plupart restent à leurs valeurs par défaut.

* **`master.cf`** définit les démons à lancer; leur nombre et les actions possibles. 

* Les files d'attente sont groupées dans le répertoire : **`/var/spool/postfix/`**. Lorsqu'un message entre dans le système de messagerie Postfix, le premier point d'arrêt du message est la file d'attente. Postfix utilise quatre files d'attente différentes :  
  - `maildrop` : reçoit les messages postés localement (depuis l'hôte lui-même).
  - `incoming` : reçoit aussi bien les messages postés localement que ceux qui arrivent du réseau.
  - `active` : est la file d'attente qui contient les messages en cours d'envoi.
  - `deferred` : contient les messages qui, pour une raison ou une autre, n'ont pas pu être envoyés.

  Le contenu de la file d'attente peut être consulté avec la commande `mailq` ou `postqueue`. 

* Les boîtes de messagerie mbox sont stockées dans **`/var/spool/mail/`**. `mailbox` est la file d'attente des messages destinés aux utilisateurs locaux. 

* Les logs se trouve dans le fichier : **`/var/log/maillog`**. Postfix enregistre tous les échecs et succès dans ce même fichier. 


## Arborescence Dovecot (IMAP et POP3)

```
/dmz/mail/dovecot
├── dovecot.conf
└── conf.d/
│   ├── 10-auth.conf
│   ├── 10-director.conf
│   ├── 10-logging.conf
│   ├── 10-mail.conf
│   ├── 10-master.conf
│   ├── 10-ssl.conf
│   ├── 10-tcpwrapper.conf
│   ├── 15-lda.conf
│   ├── 15-mailboxes.conf
│   ├── 20-imap.conf
│   ├── 20-managesieve.conf
│   ├── ...
│   ├── auth-sql.conf.ext
│   ├── z-evolinux-defaults.conf
│   └── ...
├── dovecot-sql.conf.ext
└── ...
```

* La configuration principale de Dovecot se trouve dans le fichier **`/etc/dovecot/dovecot.conf`** qui inclut de nombreux fichiers séparés dans /etc/dovecot/conf.d/*.conf.  

* **`conf.d`** est un répertoire qui inclut les fichiers de configurations du serveur Dovecot (IMAP et POP3). 

* Le fichier **`10-auth.conf`** fait référence à la configuration des utilisateurs mail (base de données).

* Le fichier **`10-mail.conf`** permet la gestion des mails des utilisateurs.

* Le fichier **`10-master.conf`** définit les protocoles qui doivent être utilisés.

* Le fichier **`10-ssl.conf`** définit les paramètres de sécurité SSL. 

* Le fichier **`auth-sql.conf.ext`** précise l'utilisation d'une quelconque base de données. 

* Le fichier **`dovecot-sql.conf.ext`** fait référence aux informations de connexion à la base de données. 

* Le fichier **`/etc/dovecot/conf.d/z-evolinux-defaults.conf`** contient la configuration de base que nous pouvons retrouver sur : _[https://wiki.evolix.org/HowtoDovecot](https://wiki.evolix.org/HowtoDovecot)_.

## Maintenance Postfix

Afin de mettre à jour Postfix, il faut suivre les différentes commandes ci-dessous : 

* **`service postfix stop`** : afin de stopper le service Postfix.
* **`apt-get install --only-upgrade postfix`** : permet de mettre à jour le service Postfix (uniquement). 
* **`service postfix start`** : cette commande permet de démarrer le service Postfix.

Nous pouvons également utiliser les commandes ci-dessous : 

```
sudo apt-get update
sudo apt-get upgrade postfix
```

## Maintenance Dovecot

Les commandes afin de mettre à jour le service Dovecot sont semblables à celles de Postfix : 

* **`service dovecot stop`** : afin de stopper le service Dovecot.
* **`apt-get install --only-upgrade dovecot`** : permet de mettre à jour le service Dovecot (uniquement). 
* **`service dovecot start`** : cette commande permet de démarrer le service Dovecot.  

Nous pouvons également utiliser les commandes ci-dessous : 

```
sudo apt-get update
sudo apt-get upgrade dovecot
```

## Ajout et suppression utilisateur 

### Ajout d'un nouvel utilisateur
En cas d'utilisation d'utilisateurs UNIX (ceux-ci ont des droits limités, c'est à dire que certaines commandes leurs sont interdites et n'ont pas accès à certaines parties du système, c'est une mesure de sécurité à prendre !) ; La ligne de commande est la suivante : 

``` 
adduser <nom de l'utilisateur>
```

Lorsque cette commande est exécutée, il faut ajouter l'utilisateur au fichier reprenant la liste des utilisateurs. Il faut insérer cette ligne de code dans celui-ci : 
```
<nom> @l1-2.ephec-ti.be <nom>
```

La dernière étape consiste à exécuter une série de commandes afin de mettre à jour le système (afin d'éviter que les configurations précédentes ne soient pas prises en compte) : 
```
postmap /etc/postfix/nom_table
service postfix restart
```
La commande **`postmap`** permet de mettre à jour les changements effectués dans la table (ne pas l'oublier !).

### Suppression d'un utilisateur 
Afin de supprimer le compte d'un utilisateur UNIX nous allons utiliser la commande **`userdel`** : 
```
userdel -f <nom d'utilisateur>
```
**ou**
```
userdel -r <nom d'utilisateur>
```
**`-f`** : Cette option force la suppression du compte utilisateur, même si l'utilisateur est toujours connecté.

**`-r`** : Les fichiers du répertoire de base de l'utilisateur seront supprimés avec le répertoire de base lui-même et le spool de messagerie de l'utilisateur. Les fichiers situés dans d'autres systèmes de fichiers devront être recherchés et supprimés manuellement.

Pour plus d'information concernant la commande **`userdel`** : [https://linux.die.net/man/8/userdel](https://linux.die.net/man/8/userdel).

## Troubleshooting

> **Rechercher de signes évidents**

Lorsque Postfix ne reçoit ou ne distribue pas de courrier, la première chose à faire est de rechercher les erreurs qui empêchent Postfix de fonctionner correctement :

```
grep '(warning|error|fatal|panic):' /some/log/file | more
```

- **`panic`** indique un problème dans le logiciel lui-même que seul le programmeur peut résoudre. Postfix ne peut pas continuer tant que cela n'est pas résolu.

- **`fatal`** est le résultat de fichiers manquants, autorisations incorrectes, de paramètres de fichier de configuration incorrects qu'il est possible de corriger.

- **`error`** signale une condition d'erreur. Pour des raisons de sécurité, un processus Postfix se terminera lorsque plus de 13 d'entre eux se produisent.

- **`warning`** indique une erreur non fatale. Il s'agit de problèmes que l'on ne saitr pas forcément résoudre (comme un serveur DNS cassé ailleurs sur le réseau), mais qui peuvent également indiquer des erreurs de configuration locale qui pourraient devenir un problème pour la suite.

> **Les logs Postfix**

Lorsque Postfix utilise un système de journalisation, c'est-à-dire un enregistrement dans des '_fichiers locaux_' ou '_logs_',  la première chose à faire est d'aller inspecter ces fichiers afin de retrouver une potentielle erreur. Pour le serveur mail : **`/var/log/maillog`** et **`/var/log/mail`**.

> **Les logs Dovecot**

Afin de consulter les logs d'erreurs du service Dovecot nous avons deux options :  

Exécuter les deux commandes ci-dessous (la première pour trouver les logs et la deuxième permet de les lire) : 
```
doveadm log find
doveadm log errors
```

**ou**  

Lire directement dans le fichier : 
```
/var/log/dovecot.log
```

> Plus d'information concernant le Troubleshooting et Debugging Postfix : [http://www.postfix.org/DEBUG_README.html](http://www.postfix.org/DEBUG_README.html)

### Erreurs fréquentes

* Le fournisseur internet bloque le port 25.  
Il est tout à fait possible que certains fournisseurs internet bloque le port 25. Dans ce cas de figure, le protocole sera bloqué et les éventuels mails entrants n'arriveront pas. Si l'on se retrouve dans cette situation, il faut dire à Postfix que l'on écoute sur un autre port que le 25. 

* Une autre erreur peut survenir lorsque le fichier de configuration **`Dovecot 10-master.conf`** est mal configuré.
  - Il important de dire que les deux services ;  Postfix et Dovecot ne peuvent pas avoir de communications ensemble. Sinon ils ne fonctionnent tout simplement pas.  

* Lorsque la mailbox est remplie, le service ne reçoit plus aucun mail entrant.

* Les tests d'envois de mails vers une boite Hotmail sont fortement déconseillés. En effet, le serveur va bien recevoir les mails mais ne va pas les afficher à l'écran. Il est préférable d'utiliser Gmail afin d'effectuer des tests.

### Sources : 
 - https://antoinepernot.fr/articles/installation-mail
 - https://doc.ubuntu-fr.org/postfix
 - https://fr.wikipedia.org/wiki/Postfix
 - https://ubuntu.com/server/docs/mail-dovecot
 - https://postfix.traduc.org/index.php/QSHAPE_README.html
 - https://www.docenligne.com/documentation/vider-les-files-dattentes-postfix.html
 - https://doc.dovecot.org/configuration_manual/quick_configuration/
 - http://okki666.free.fr/docmaster/articles/linux074.htm
 - https://postfix.traduc.org/index.php/OVERVIEW.html
 - http://manpages.ubuntu.com/manpages/trusty/fr/man8/userdel.8.html
 - http://www.postfix.org/DEBUG_README.html
 - https://wiki.evolix.org/HowtoDovecot
 - https://linux.die.net/man/8/userdel



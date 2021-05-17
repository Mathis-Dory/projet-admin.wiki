# Etat de fonctionnement
Toutes les fonctionnalités ont été configurées sur base du [to do](https://github.com/Mathis-Dory/projet-admin/wiki/Analyse-du-service-DNS#eléments-de-configuration).

### Voici les fonctionnalités qui fonctionnent :

* Création d'un Dockerfile
     + Donner la version d'Ubuntu
     + Installer bind9
     + Définir le répertoire utilisé
     + Définir un volume
     + Copier les fichiers utilisés par bind9 dans le répertoire
     + Lancer le service bind9

* Installation de bind9
     + `RUN apt-get update`
     + `RUN apt-get install -y bind9`
     + `RUN apt-get install -y bind9utils`
* Modification du fichier named.conf.options
     + `dnssec-validation auto;`
     + `auth-nxdomain no;`
     + `allow-query {any; };`
     + `allow-recursion {none; };`
     + `listen-on {any; };`
     + `listen-on-v6 { any; };`
     + `recursion no;`
* Création du fichier db.l1-2.ephec-ti.be
     + Ajout du NS `ns	IN	A	135.125.101.213`
     + Ajout du serveur mail `mail	IN	A	135.125.101.213`
     + Ajout du serveur web `wwww	IN	A	135.125.101.244`
     + Ajout du serveur VOIP `sip	IN	A	135.125.101.244`
* Modification du fichier named.conf.local
     + Ajout de la zone `zone "l1-2.ephec-ti.be`
* Implémentation sur le VPS
     + Sur la machine locale
          - `docker build -t dns .`
          - `docker tag dns mathisdory/projet-admin-2:dns`
          - Push l'image sur DockerHub
     + Sur le VPS
          - `docker pull mathisdory/projet-admin-2:dns`
          - `docker run -tdp 53:53 -v config:/etc/bind <image>`


### Ne fonctionnent pas :

* Compatibilité IPV6

# Organisation des fichiers
 Les fichiers de configurations se trouvent dans le répertoire `/etc/bind`.

- Fichier `named.conf.options` contient la configuration générale du service bind9. 
- Fichier `named.conf.local` contient l'enregistrement de la zone l1-2.ephec-ti.be.
- Fichier `named.conf.default-zones` contient les enregistrements des zones par défaut comme localhost.
- Fichier `db.l1-2.ephec-ti.be` contient les RR de la zone l1-2.ephec-ti.be.
- Fichier `named.conf` permet d'include les fichiers ci-dessus.


# Checklist de validation

- Ouvrir un terminal sur le VPS responsable du service DNS.
- Tapez `docker container ls -all` afin de voir si le container est `running`.
   + Si le status est `exited`, il faut démarrer le container avec `docker start`. En cas de problèmes tapez `docker logs` et vérifiez les logs. 
- Si le container est `running` tapez `docker ps` et vérifiez que la commande `/usr/bin/named -g` soit en status `up` et écoute sur le port 53 de TCP et UDP.
   + Si ce n'est pas le cas, assurez vous d'avoir correctement configurer le service, le dockerfile et d'avoir tapez la commande `docker run -tdp 53:53/udp -v config:/etc/bind <image>` lors de la création du container.
- Ouvrir un terminal sur une autre machine.
- Installer dig avec `apt-get install dnsutils`.
- Tapez `dig @135.125.101.213 -t SOA l1-2.ephec-ti.be` afin de vérifier le SOA et regardez si le champ `ANSWER` est à 1 dans la réponse.
- Répétez l'opération pour le NS avec  `dig @135.125.101.213 -t NS l1-2.ephec-ti.be`.
- Répétez l'opération pour le serveur web avec `dig @135.125.101.213  www.l1-2.ephec-ti.be`. Pour les serveurs b2b et intranet, le champ `ANSWER` doit être à 2 car il s'agit de CNAME de www lorsque l'on tape `dig @135.125.101.213  intranet.l1-2.ephec-ti.be` et `dig @135.125.101.213  b2b.l1-2.ephec-ti.be`.
- Testez le serveur mail avec `dig @135.125.101.213 -t MX l1-2.ephec-ti.be`.
- Finalement testez le VOIP avec `dig @135.125.101.213  SRV _sip._udp.l1-2.ephec-ti.be`.
- Si l'un des dig ne fonctionne pas, regardez les logs du container docker et corrigez les erreurs.

# Utilisation simple de Docker

Le service DNS publique a été mis en place avec Docker. Voici les différentes étapes réalisées : 
* Création d'un Dockerfile
     + Il faut tout d'abord installer la dernière version d'Ubuntu avec `FROM ubuntu:20.04`.
     + Il faut ensuite installer l'outil bind9 avec ses dépendance avec `RUN apt-get update`, `RUN apt-get install -y bind9`, `RUN apt-get install -y bind9utils`.
     + Nous nous plaçons dans le bon répertoire avec `WORKDIR /etc/bind`.
     + On monte un volume pour empêcher les modifications ultérieures et enregistrer les données dans le répertoire courant avec `VOLUME ["/etc/bind"]`.
     + Il faut ensuite copier nos fichiers de configuration dans le repertoire courant avec l'instruction `COPY` suivi du chemin local de notre fichier suivi du chemin dans le répertoire courant de l'image Docker. Ce qui donne `COPY config/named.conf /etc/bind/named.conf`.
     + Nous exposons les ports utilisé par notre service, dans notre cas le port 53 avec `EXPOSE 53/tcp`, `EXPOSE 53/udp`.
     + Il reste ensuite à lancer le service bind9 avec `CMD ["/usr/sbin/named", "-g", "-c", "/etc/bind/named.conf", "-u", "bind"].`
* Une fois le Dockerfile crée, il faut maintenant construire l'image grâce à la commande `docker build -t dns .`. Attention à bien être dans le dossier du Dockerfile à ce moment là.
* Grâce à la commande `docker images`, nous pouvons maintenant voir différentes informations par rapport à notre image.
* Nous allons désormais push notre image sur DockerHub mais avant ça nous devons donner un tag à cette image.
* La commande `docker tag dns mathisdory/projet-admin-2:dns` permet de renommer le tag de l'image avec le chemin vers notre repositorie sur DockerHub. mathisdory étant le propriétaire du repositorie, projet-admin-2 étant le nom du repositorie et :dns étant le nom que nous voulons donner au tag.
* Nous pouvons désormais push l'image sur DockerHub avec la commande `docker push mathisdory/projet-admin-2:dns`.
* Une fois cela fait, nous pouvons pull l'image sur notre VPS avec la commande `docker pull mathisdory/projet-admin-2:dns`.
* Lorsque l'image est téléchargée, il faut maintenant lancer un container avec la commande `docker run -tdp 53:53/udp -v config:/etc/bind <image>` avec `<image>` étant l'id de l'image que nous avons récupéré avec `docker images`.
* Il est possible de voir si le container est arrêté ou lancé avec `docker container ls --all`.
* Pour stopper un container il suffit d'utiliser la commande `docker stop` suivi du nom du container et pour relancer un container il faut utiliser `docker start` toujours suivi du nom du container.

# Installation d'un système de monitoring pour le service DNS

Afin de surveiller l'état de notre DNS, j'ai installé sur le VPS responsable du DNS le logiciel Nagios. Ce logiciel très populaire est utilisé par de nombreuses grandes boites tels que Cisco, AirBNB, PayPal et bien d'autres. Il a l'avantage d'être simple à installer, il possède une version gratuite et est disponible en plusieurs langues notamment le français.

## Installation

Pour installer Nagios, je me suis rendu sur le site officiel afin de télécharger une version pour notre VPS sous Debian [ici](https://assets.nagios.com/downloads/nagiosxi/docs/Installing-Nagios-XI-Manually-on-Linux.pdf). 

* Étape 1: se rendre dans le dossier tmp `cd /tmp`.
* Étape 2: télécharger Nagios avec `wget https://assets.nagios.com/downloads/nagiosxi/xi-latest.tar.gz`.
* Étape 3: extraire le fichier `tar xzf xi-latest.tar.gz`.
* Étape 4: se rendre dans le dossier `cd nagiosxi`.
* Étape 5: lancer l'installation avec `sudo ./fullinstall`.
* Étape 6: se rendre sur le panel d'administration `http://<server_address>/nagiosxi`.
* Étape 7: configurer Nagios et créer un compte administrateur.

## Configuration

Une fois loggé en tant qu'administrateur, il faut à présent configurer une surveillance pour notre serveur DNS.

* Étape 1: se rendre sur l'onglet tableau de bord.
* Étape 2: dans l'onglet tâche administrative, il faut cliquer sur `Configurer votre installation de surveillance`.
* Étape 3: cliquez sur `maintenant commencer à surveiller`.
* Étape 4: choisir l'option `DNS Query`.
* Étape 5: entrer le FQDN, ici `l1-2.ephec-ti.be.`.
* Étape 6: suivre les étapes de configurations.
* Étape 7 : se rendre sur la page `maison`.
* Étape 8 : se rendre sur l'onglet `état du service`.

Dans cet onglet, vous pouvez retrouver différentes informations concernant le status du service. En cas de problème, un mail sera envoyé à l'adresse spécifiée lors de la configuration.

## Screen du monitoring

![Image du tableau de monitoring](https://github.com/Mathis-Dory/projet-admin/blob/main/Capture%20d’écran%202021-05-17%20à%2017.10.31.png?raw=true)

   

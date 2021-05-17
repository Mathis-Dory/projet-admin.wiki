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

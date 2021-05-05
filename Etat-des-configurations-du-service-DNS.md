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

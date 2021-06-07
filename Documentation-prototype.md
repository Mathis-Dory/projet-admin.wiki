# Maintenance des VPS
## Connexion

* Sous linux / Mac OS
     + Ouvrir un terminal et taper `ssh utilisateur@ip` puis rentrer le mot de passe fourni par OVH.
* Sous Windows
     + Utiliser un logiciel tel que [PUTTY](https://www.putty.org) afin de se connecter en SSH puis rentrer les identifiants du VPS fourni par OVH.

## Installation et upgrade
Une fois sur le VPS, la première chose à faire et de le mettre à jour avec `sudo apt update && sudo apt upgrade -y` (il est possible qu'un reboot soit nécessaire `sudo reboot`).
VIM pour être utile pour la modification de fichier donc tapez `sudo apt-install vim`.

## Gestion des utilisateurs

L'utilisateur par défaut fourni par OVH n'est pas optimal à la gestion du VPS en groupe. Nous allons donc créer des utilisateurs avec les clés ssh associées.

### Création d'un user
1) ajout d'un utilisateur `sudo useradd -m -d /home/username -s /bin/bash username`
2) on lui donne un mot de passe `passwd username`
### Création d'une clé SSH

* Sur Linux et MACOS
     + Il suffit d'ouvrir un terminal et taper la commande suivante `ssh-keygen -t rsa -b 4096`.
     + Sauvegarder la clé dans le bon repertoire `/home/user/.ssh/id_rsa`.
     + Afficher la clé publique `cat .ssh/id_rsa.pub`.
     + Cette clé doit ensuite être importée sur le VPS il faut alors utiliser SFTP ou la copier et la coller manuellement
* Sur Windows
     + Il suffit de suivre les étapes fournies par PUTTY.

### Importer la clé SSH sur le VPS

* Connecter vous avec votre utilisateur.
* Rendez vous dans le répertoire `.ssh/authorized_keys`.
* Ajouter votre clé publique.

### Finaliser

Assurez vous que le dossier de votre clé ssh vous appartienne avec la commande `chown -R username:username /home/username/.ssh`.
Donner les bonnes permissions au nouvel utilisateur avec `chmod 700 /home/username/.ssh` et `chmod 600 /home/username/.ssh/authorized_keys`.

OPTIONNEL:  Ajoutez l'utilisateur aux administrateurs avec `sudo usermod -a -G sudo username`.

## Organisation des fichiers

* Un utilisateur se trouve dans le chemin `/home/user`.
* Les containers docker se trouve dans le dossier du user associé.
* Les clés ssh autorisés pour un utilisateur se trouvent dans le dossier `/home/user/.ssh/authorized_keys`.
* Le services VOIP présent sur le VPS d'Eliott possède un dossier qui lui est attribué sous le nom de `VOIP` car pour une raison inconnue, son déploiement sur dockerhub est impossible. Ce dossier se trouve pour le moment dans le repertoire de l'utilisateur `debian`.

# Déploiement des services

## VPS d'Eliott

Ce VPS contient les services suivants:
* Service WEB
* Service VOIP
### Service WEB
Pour déployer le service web, il faut:
* se rendre dans le dossier de l'utilisateur correspondant ( actuellement `debian` mais par la suite `eliott`)
* télécharger l'image docker avec `docker pull mathisdory/projet-admin-2:nginx`
* voir l'id de l'image `docker images`
* lancer le container `docker run --name nginx -p 80:80 -p 443:443 -d idImage`
* s'assurer du bon fonctionnement du container avec `docker container ls --all`.
* Ajouter le nom de domaine dans les enregistrements dns.
### Service VOIP
Pour déployer le service voip, il faut:
* importer le dossier `VOIP` présent dans la section `code` de Github et le placer dans l'utilisateur `mathis`.
* installer docker-compose, retrouver la doc [ici](https://docs.docker.com/compose/install/).
* rentrer dans le dossier avec `cd VOIP`
* taper `docker-compose build`
* taper `docker-compose up -d` pour lancer le container
* s'assurer du bon fonctionnement du container avec `docker container ls --all`.
* il est également possible de télécharger l'image avec `docker pull mathisdory/projet-admin-2:voip` mais nous aurons le même problème concernant l'incompatibilité architecture de l'image ARM avec X86. Pour plus d'informations voir le déploiement du service DNS [ici](https://github.com/Mathis-Dory/projet-admin/wiki/Documentation-prototype#service-dns).
* Si nécessaire rentrer dans le container et modifier les ip du fichier `sip.conf` et rajouter l'ip du vps dans les enregistrements DNS.
## VPS de Gabrielle

Ce VPS contient les services suivants:
* Service Mail
* Service DNS
### Service Mail
Pour déployer le service mail, il faut:
* se rendre dans le dossier de l'utilisateur correspondant ( actuellement `debian` mais par la suite `Gabrielle`)
* télécharger l'image docker avec `docker pull mathisdory/projet-admin-2:mail`
* voir l'id de l'image `docker images`
* lancer le container avec `docker run -d -p 25:25 idImage`
* s'assurer du bon fonctionnement du container avec `docker container ls --all`.
### Service DNS
Pour déployer le service dns, il faut:
* se rendre dans le dossier de l'utilisateur correspondant ( actuellement `debian` mais par la suite `mathis`)
* télécharger l'image docker avec `docker pull mathisdory/projet-admin-2:dns`
* il s'agit d'une image avec architecture MACOS M1 ARM, il faut donc effectuer les étapes suivantes pour la faire fonctionner sur l'architecture X86 du VPS ou alors build directement sur le tps en envoyant les fichiers via SFTP:
     + taper `sudo apt-get install qemu binfmt-support qemu-user-static`
     + taper `docker run --rm --privileged multiarch/qemu-user-static --reset -p yes`
     + taper `docker run --rm -t arm64v8/ubuntu uname -m`
* voir l'id de l'image `docker images`
* lancer le container avec `docker run -tdp 53:53/udp -v config:/etc/bind idImage`
* s'assurer du bon fonctionnement du container avec `docker container ls --all`.
* Si nécessaire rentrer dans le container et modifier les ip du fichier `db.l1-2.ephec-ti.be`.
## VPS de Mathis
Ce VPS contient les services suivant:
* Services internes
### Services internes ( Pas encore implémenté )
 
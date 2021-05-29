# Maintenance des VPS
## Connexion

* Sous linux / Mac OS
     + Ouvrir un terminal et taper `ssh utilisateur@ip` puis rentrer le mot de passe fourni par OVH.
* Sous Windows
     + Utiliser un logiciel tel que [PUTTY](https://www.putty.org) afin de se connecter en SSH puis rentrer les identifiants du VPS fourni par OVH.

## Installation et upgrade
Une fois sur le VPS, la première chose à faire et de le mettre à jour avec `sudo apt update && sudo apt upgrade -y` (il est possible qu'un reboot soit nécessaire `sudo reboot`).

## Gestion des utilisateurs

L'utilisateur par défaut fourni par OVH n'est pas optimal à la gestion du VPS en groupe. Nous allons donc créer des utilisateurs avec les clés ssh associées.

### Création d'un user
1) ajout d'un utilisateur `sudo useradd -m -d /home/username -s /bin/bash username`
2) on lui donne un mot de passe `passwd username`
### Création d'un clé SSH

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

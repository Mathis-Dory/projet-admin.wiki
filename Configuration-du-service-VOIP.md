# État de fonctionnement
Toutes les fonctionnalités ont été configurées sur base du [to do](https://github.com/Mathis-Dory/projet-admin/wiki/Analyse-du-service-VOIP#eléments-de-configuration).

### Voici les fonctionnalités qui fonctionnent :

* Les appels vers le directeur sont bien renvoyés chez la secrétaire qui peut décider de transférer ou non.
* Tout le monde possède une voicemail.
* Tout les numéros sont joignables.
* Lors d'un appel vers les comptables, on nous place en file d'attende et on fait sonner les 2 bureaux.
* Les appels vers l'extérieur fonctionnent.
* Les appels depuis l'extérieur renvoient chez la secrétaire.

### Voici les fonctionnalités qui ne fonctionnent pas :

* Un rappel vers l'historique est impossible, il faut retaper manuellement l'adresse.
* Un push vers DockerHub est impossible et provoque une erreur lors de la commande `RUN cd asterisk-16.18.0` malgré que la version soit correcte.

### Etapes de configuration
* Création d'un Dockerfile
     + Donner la version d'Ubuntu
     + Installer les dépendances
     + Définir le répertoire actuel
     + Installer Asterisk
     + Copier les fichiers utilisés par Asterisk dans le répertoire
     + Exposer les ports utilisés par le service ( RTP, SIP, IAX )
     + Lancer Asterisk

* Installation de Asterisk
     + `RUN cd /usr/src/asterisk`
     + `RUN wget http://downloads.asterisk.org/pub/telephony/asterisk/asterisk-16-current.tar.gz`
     + `RUN tar -xvzf asterisk-16-current.tar.gz`
     + `RUN cd asterisk-16.18.0 && ./configure --with-jansson-bundled && make && make install && make samples && make config`

* Modification du fichier `sip.conf` pour la configuration réseau et générale. Parmi les réglages les plus importants, on peut retrouver les suivants:
     + On définit la langue sur français `language=fr`.
     + On autorise les appels externes `allowguest=yes`.
     + On identifie l'ip du serveur `localnet=135.125.101.244`.
     + On définit le port SIP `bindport = 5060`.
     + On autorise la vidéo `videosupport=yes`.
     + On définit les codecs utilisés `allow=alaw` pour l'Europe et `allow=ulaw` pour l'Amérique.

* Modification du fichier `users.conf` pour la création des utilisateurs.
     + Création d'une template qui s'appliquera à tout les utilisateurs. La template est signalée par un `!`.
     + Création des utilisateurs sur base de leur numéro SIP voir [Dialplan](https://github.com/Mathis-Dory/projet-admin/wiki/Analyse-du-service-VOIP#plan-de-numérotation).
     + On attribue un nom, un username, un mot de passe, une mailbox et un contexte aux utilisateurs.

* Modification du fichier `extensions.conf` pour créer les autorisations.
     + On définit le contexte pour définir les personnes pouvant communiquer ensemble.
     + On définit les extensions pour que lorsque l'on tape un numéro, on soit redirigé.
     + On définit un ordre de priorité dans les actions ( Dial, Voicemail, Hangup ).
     + On définit qui a le droit d'appeler qui.

* Modification du fichier `voicemail.conf`.
     + Définir les paramètres généraux de la voicemail.
     + On attribue chaque voicemail à un numéro SIP, un mot de passe, un utilisateur et une adresse mail.

* Modification du fichier `logger.conf` pour gérer les paramètres des logs.
     + On change le format des dates `dateformat=%F %T`.
     + On définit quels logs ont veut afficher.
     
* Modification du fichier `rtp.conf`.
     + On définit le premier port RTP et le dernier port RTP avec un step de 10.

* Modification du fichier `features.conf` pour permettre le transfert.
     + #1 pour rediriger un appel
     + *2 pour se rediriger

* Modification du fichier `queues.conf` pour permettre de créer une file d'attende pour les comptables.
     + On définit une stratégie d'appel.
     + On modifie quelques paramètres généraux.
     + On définit les numéros pour lesquels on veut créer une file.

### Organisation des fichiers
 Les fichiers de configurations se trouvent dans le répertoire `/etc/asterisk`.

- Fichier `sip.conf` contient les paramètres réseaux et quelques paramètres généraux.
- Fichier `users.conf` contient la liste des utilisateurs avec leurs numéros.
- Fichier `extensions.conf` contient les permissions d'appels.
- Fichier `rtp.conf` contient la configuration pour le protocole RTP.
- Fichier `features.conf` contient la configuration des transferts d'appels.
- Fichier `queues.conf` contient la configuration des files d'attendes pour certains numéros.
- Fichier `voicemail.conf` contient la configurations et paramètres des voicemail.
- Fichier `logger.conf` contient les paramètres des logs.

# Utilisation de docker-compose

Pour la configuration du service VOIP, j'ai utilisé l'outil docker-compose dont voici la configuration:

* Il faut tout d'abord crée un Dockerfile.
     + Installation d'Ubuntu avec `FROM ubuntu:20.04`.
     + Installation des dépendances pour le service Asterisk avec `RUN apt update && apt upgrade -y `, `RUN apt install iputils-ping -y `, `RUN apt install net-tools -y`, `RUN apt install dnsutils -y`, `RUN apt-get install wget -y`, `RUN apt install -y apt-utils \
  build-essential \
  wget \
  openssl \
  libxml2-dev \
  libncurses5-dev \
  uuid-dev \
  sqlite3 \
  libsqlite3-dev \
  pkg-config \
  libjansson-dev \
  libedit-dev \
  libssl-dev`.
     + On se place dans le répertoire courant avec `WORKDIR /usr/src/asterisk`.
     + On lance l'installation d'Asterisk avec `RUN cd /usr/src/asterisk
RUN wget http://downloads.asterisk.org/pub/telephony/asterisk/asterisk-16-current.tar.gz
RUN tar -xvzf asterisk-16-current.tar.gz
RUN cd asterisk-16.18.0 && ./configure --with-jansson-bundled && make && make install && make samples && make config`.
     + Une fois cela fait, il nous reste plus qu'a copier nos fichiers de configuration avec `COPY config/sip.conf /etc/asterisk
COPY config/rtp.conf /etc/asterisk
COPY config/users.conf /etc/asterisk
COPY config/extensions.conf /etc/asterisk
COPY config/voicemail.conf /etc/asterisk
COPY config/features.conf /etc/asterisk
COPY config/queues.conf /etc/asterisk
COPY config/logger.conf /etc/asterisk`.
     + Comme dans le Dockfile du DNS, nous devons à présent exposer les ports utilisés avec `EXPOSE 5060/tcp
EXPOSE 5060/udp
EXPOSE 4569/udp
EXPOSE 4569/tcp
EXPOSE 19000-19090/udp`.
     + Finalement lancer Asterisk avec `CMD ["asterisk","-f"]`.
     + Le Dockerfile peut être retrouvé [ici](https://github.com/Mathis-Dory/projet-admin/blob/main/VOIP/Dockerfile).
* Une fois cela fait, nous devons crée un fichier docker-compose.yml.
     + Ce fichier contient tout d'abord la version de docker-compose `version: '3.8'`.
     + Nous devons ensuite lister les services que nous voulons lancer avec notre docker-compose, dans ce cas-ci VOIP. 
`services:
    voip:`.
     + Nous demandons de build l'image avec `build: .`.
     + Nous allons ensuite lui indiquer sur quels ports nous voulons lancer le container avec ` ports:
            - '5060:5060/tcp'
            - '4569:4569/tcp'
            - '5060:5060/udp'
            - '4569:4569/udp'
            - '19000-19090:19000-19090/udp'`.
     + Le docker-compose peut être retrouvé [ici](https://github.com/Mathis-Dory/projet-admin/blob/main/VOIP/docker-compose.yml).
* Une fois ces étapes faites, nous devons envoyer nos fichiers sur le VPS soit via le dockerhub (voir l'utilisation simple de Docker [ici](https://github.com/Mathis-Dory/projet-admin/wiki/Etat-des-configurations-du-service-DNS#utilisation-simple-de-docker) ) ou alors via un transfert sftp.
* Une fois les fichiers sur le VPS, nous n'avons plus besoin de faire un `docker run`. Il suffit simplement de taper la commande `docker-compose build`. Attention à être dans le répertoire du docker-compose.
* Une fois cela fait, il suffit de taper `docker-compose up` pour lancer le container ( un -d peut être ajouté pour le lancer en deamon ) ou `docker-compose down` pour l'arrêter.


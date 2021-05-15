# Etat de fonctionnement
Toutes les fonctionnalités ont été configurées sur base du [to do](https://github.com/Mathis-Dory/projet-admin/wiki/Analyse-du-service-VOIP#eléments-de-configuration).

### Voici les fonctionnalités qui fonctionnent :

* Les appels vers le directeur sont bien renvoyés chez la secrétaire qui peut décider de transférer ou non.
* Tout le monde possède une voicemail.
* Tout les numéros sont joignables.
* Lors d'un appel vers les comptables, on nous place en file d'attende et on fait sonner les 2 bureaux.
* Les appels vers l'extérieur fonctionnent.
* Les appels depuis l'extérieur renvoient chez la secrétaire.

### Voici les fonctionnalités qui ne fonctionnent pas :

* Lorsque l'on appel les comptables, si c'est le bureau 2 qui décroche, la voix ne passe pas.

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


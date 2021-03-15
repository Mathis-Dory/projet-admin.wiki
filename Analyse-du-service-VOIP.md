
# Besoins techniques
Il faut établir un adressage pour le service VOIP ce qui signifie que tout les téléhpones IP de l'entreprise devront avoir leur propre adresse.
Premièrement, les clients pourront contacter le bureau de la secrétaire à l'adresse contact@woodytoys.be. Il faut donc que le service soit accesible via internet. En 2 ème lieu, les employés doivent être capable de communiquer au sein même de l'entreprise en utilisant ce service tant sur place que en déplacement. Il est possible de voir cette organisation de la façon suivante:

* Les ouvriers disposent d'un poste téléphonie IP afin de communiquer avec les autres départements.
* La secrétaire est capable de contacter n'importe qui via un soft phone sur son ordinateur.
* Le service comptable est divisé en 2 bureaux. Ce département dispose d'un numéro unique qui redirigera les appels vers le premier comptable disponnible. Ce département possède également un numéro par bureau. Ils sont capables de communiquer à l'extérieur et avec n'importe qui en interne excepté le directeur.
* Le département des commerciaux se trouve dans 1 seul et même bureau. Ils disposent de smartphones afin de pouvoir communiquer au sein même de l'entreprise même lors de déplacement ainsi que de joindre des personnes externes à l'entreprise. De plus, ils peuvent communiquer avec n'importe qui excepté le directeur.
* Le directeur possède un numéro pouvant joindre l'extérieur et tout le monde en interne. Cependant, son numéro ne peut être accesible que si les appels sont en fait des appels qui ont été redirigé par la secrétaire.

Finalement, les employés doivent tous posséder leur propre boîte vocale.

Attention au fait que WoodyToys est sur le point de racheter une entreprise concurrente. Il faut donc que les 2 réseaux téléphoniques soit accesibles en minimisant les changements dans le plan d'adressage.

Il est également demandé de prévoir un système pour la visio-conférence et un système de passerelles SIP vers la téléphonie classique.

# Identification et comparaison des solutions possibles
## Descriptif des solutions possibles
* A. Solution Freeswitch: services d'interconnexion des protocoles et serveur / PBX.
* B. Solution Asterisk: Serveur / PBX.
* C. Solution 3CX: Basé sur Asterisk.


## Comparatif
|   | Solution  | Prix par an  | Taille | Particularités | Protocoles| OS |
|---|---|---|---|---| --- | --- |
|  A |  Freeswitch|  Gratuit & Opensource | 8,05MB  | VOIP, vidéoconference avec chat et partage d'écran, connexion avec l'exterieur  | SIP, XMPP  | Linux, MacOS, Windows, FreeBSD |
|   B|  Asterisk (freeBPX) | Gratuit & Opensource OU Propriétaire  | ???| Le plus courant et le plus utilisé, beacoup de documentation disponnible en anglais et français cependant la configuration reste plutôt complexe | IAX, SIP, H320, H323 | Linux, MacOS, Windows, FreeBSD et bien d'autres |
|   C|  3CX| Gratuit pendant 1 an puis 345€/ an  | ???| Basé sur Asterisk |  IAX, SIP, H320, H323 | Linux, Windows |

			
## Choix, descriptif précis et justification de la solution
Nous avons décider de créer notre service VOIP en utilisant Asterisk car non seulement ce service est 100% gratuit mais en plus il est extrèmement répandu dans le monde d'UNIX. De plus bien que l'installation et la configuration de cette solution soit plutôt complexe, la nombreuse documentation est un gros point positif. Ce service a déjà fait ses preuves au sein des entreprises car elle possède une grande flexibilité et propose de nombreux services tel que une boite vocale ou des appels en conférence. Asterisk est encore régulièrement mis à jour ce qui ne motive une fois de plus à choisir cette solution plutôt qu'une autre car de nombreux services VOIP sont abandonnés tel que Trixbox. Asterisk peut être combiné avec FreePBX afin d'obtenir une interface graphique pour les utilisateurs. FreePBX se veut gratuit, opensource, intuitif, sécurisé, compatible avec de nombreux OS.

## Eléments de configuration
### Pour installer Asterisk, voici les étapes qu'il faudra suivre :

- [ ] Ouvrir un terminal.
- [ ] Entrez `sudo apt update` puis `sudo apt upgrade` .
- [ ] Installez les dépendances `sudo apt install build-essential libxml2-dev libncurses5-dev linux-headers-"uname -r" libsqlite3-dev libssl-dev libedit-dev uuid-dev libjansson-dev`.
- [ ] Installez Asterisk avec:

 `mkdir /usr/src/asterisk`

`cd /usr/src/asterisk`

`wget http://downloads.asterisk.org/pub/telephony/asterisk/asterisk-16-current.tar.gz`

`tar -xvzf asterisk-16-current.tar.gz`

`cd asterisk-16.0.1 `                         <--- Modifiez cette ligne en fonction de la version d'Asterisk

`./configure --with-jansson-bundled`

`make menuselect`

- [ ] Dans le menu qui s'affiche, allez dans Core Sound Package et cochez à l'aide de la touche Espace CORE-SOUNDS-FR-ULAW. Quittez en pressant la touche Echap. Allez ensuite dans Music On Hold File Packages, décochez MOH-OPSOUND-WAV et cochez MOH-OPSOUND-ULAW. Enfin, allez dans Extras Sound Packages et cochez EXTRA-SOUNDS-FR-ULAW.
- [ ] Revenez à l'écran principal et appuyez sur Echap pour terminer et pressez S pour sauvegarder.
- [ ] Entrez les commandes suivantes:

`make`

`make install`

`make samples`

`make config`

- [ ] Lancez Asterisk : `/etc/init.d/asterisk start`.
-[ ] Lancez la console avec : `sudo asterisk -rvvvv`.
- [ ] Si vous avez l'erreur "Unable to connect to remote asterisk (does /var/run/asterisk.ctl exist?)", assurez-vous que vous avez bien démarré la console Asterisk en root.


Configuration d'Asterisk en français: https://doc.ubuntu-fr.org/asterisk

Documentation officielle: https://wiki.asterisk.org/wiki/display/AST/Home/

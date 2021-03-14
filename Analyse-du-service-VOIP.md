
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
* C. Solution Trixbox: Basé sur Asterisk.


## Comparatif
|   | Solution  | Prix par an  | Taille | Particularités | Protocoles|
|---|---|---|---|---| --- | --- |
|  A |  Freeswitch|  Gratuit & Opensource | 8,05MB  | VOIP, vidéoconference avec chat et partage d'écran, connexion avec l'exterieur  | SIP, XMPP  |
|   B|  Asterisk (freeBPX) | Gratuit & Opensource OU Propriétaire  | 2,1 MB| Le plus courant et le plus utilisé, beacoup de documentation disponnible en anglais et français cependant la configuration reste plutôt complexe | IAX, SIP, H320, H323 |
|   C|  Trixbox | Gratuit & Opensource  | 2,1 MB| Basé sur Asterisk |  Mail Delivery Agent |

			
## Choix, descriptif précis et justification de la solution
Nous avons décider de créer notre service VOIP en utilisant Asterisk car
## Eléments de configuration
### Pour installer Asterisk, voici les étapes qu'il faudra suivre :


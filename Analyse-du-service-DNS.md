
# Besoins techniques

_**1. Plan d’adressage IP :**_  

L’atelier, le hangar ainsi que le bureau sont reliés via une infrastructure IP.     
C’est pourquoi, il faut implémenter un plan d’adressage qui va déterminer les adresses IP du réseau. Les ordinateurs et les imprimantes de celui-ci vont devoir être liés à une adresse IP fixe. Il n'est donc pas demandé d'implémenter une attribution _IP dynamique_ (Dynamic Host Configuration Protocol).

***

_**2. Infrastructure DNS :**_

L’infrastructure de noms de domaine permet la conversion d’une adresse IP en nom ou domaine ou inversement. Cela consiste donc à configurer sur chaque poste de travail une association IP/nom de domaine.

Celle-ci va également permettre à tous les employés de l’entreprise WoodyToys d’accéder au WEB /Internet (`service interne`). De plus, l’infrastructure va accorder l’accès aux clients au site WEB de l’entreprise (`service externe`).  

> _**Configuration à mettre en place :**_

**Important :** il n’est pas demandé de gérer les services de résolution de noms ni du fournisseur d’accès, ni d’autres fournisseurs extérieurs.

### _**Un serveur DNS cache / forwarder externe : résolveur DNS récursif**_ :  
 
Celui-ci est le serveur qui interrogent directement les machines terminales comme les ordinateurs ainsi que les imprimantes. Ces machines terminales ne parlent jamais directement aux serveurs faisant autorités (SOA : Start Of Authority).  
  
Il va permettre de réaliser des requêtes récursives DNS à la place des clients. Le résolveur en question va répondre aux requêtes récursives du client en envoyant des requêtes itératives aux différents serveurs DNS jusqu’à trouver une réponse.  

- Dans le fichier config (.conf) :
  - `« Allow-recursion »` doit dans ce cas-ci s’étendre à notre réseau. (Les IP sur les différents machines de notre réseau doivent au préalable être implémentées).
  - `« Listen-on »` doit inclure toutes les interfaces (any).
- Démarrer le serveur avec `<nom du fichier de .conf > -g `.
- Vérifier que le serveur fonctionne correctement en faisant un ping vers Internet.

<details>
<summary> <b>Différence entre une requête récursive et itérative</b> </summary>
<p>
Dans une recherche <b><i>récursive</i></b>, un serveur DNS continue d'interroger d'autres serveurs DNS jusqu'à ce qu'il ait une adresse IP à renvoyer au client.  

Dans une requête DNS <b>itérative</b>, chaque requête DNS répond directement au client avec une adresse d'un autre serveur DNS à interroger, et le client continue d'interroger les serveurs DNS jusqu'à ce que l'un d'eux réponde avec l'adresse IP correcte pour le domaine concerné.  
</p>
</details>  

### _**Deux serveurs SOA (Start of Authority) : serveurs primaires :**_

1. Un serveur SOA _**interne**_ sécurisé (exemple : domain.local)
2. Un serveur SOA _**externe**_ (exemple : .be).  

Ces deux serveurs DNS possèdent deux noms de domaines différents.

> _**Explications :**_  

Le SOA fait autorité sur sa zone. Il s’agit d’un serveur contenant la correspondance entre adresses IP et noms de domaine pour une zone donnée. Il ne renverra donc sur aucun serveur s’il reçoit une requête, contrairement au résolveur DNS.

> _**Configuration à mettre en place :**_  

* Création d’un fichier de zone _**forward**_. Une requête ‘forward’ retourne l’adresse IP d’un nom d’hôte. Les machines devant figurer dans ce fichier de zone sont le serveur SOA, le résolveur et le Proxy Web.  

Chaque serveur DNS est responsable d'une zone. Si un client souhaite interroger un domaine spécifique, le serveur DNS recherchera les enregistrements correspondants dans les fichiers de zones, et procèdera successivement à des recherches dans les serveurs de niveaux inférieurs jusqu’à ce qu’il atteigne la cible.

* Création d’un fichier de zone _**reverse**_. Même principe que la configuration forward.  
Une requête ‘reverse’ retourne le nom d’hôte d’une adresse IP donnée. 

### _**Un serveur DNS cache / forwarder interne : Proxy DNS :**_  
Un _**Proxy DNS**_ est un type de serveur auquel l’on peut se connecter et qui falsifie la position géographique où se trouve l’ordinateur.  
L’implémentation de celle-ci va permettre aux employés de l’entreprise WoodyToys de faire des recherches sur Internet en toute sécurité.

> _**Important**_ :  

* L’accès au Web / Internet se fait uniquement via ce serveur : meilleure sécurité des informations personnelles des employés.  
* Uniquement accès au domaine local via forward de la requête au _**SOA interne**_.  
* Il faut bien vérifier qu’il ne répond qu’aux clients concernés par la zone. Comme il s’agit d’une zone interne, il ne faut pas répondre aux requêtes venant de l’extérieur. C'est le principe même d'un Proxy Web interne.

### _**Deux serveurs secondaires :**_ 

Un serveur secondaire est un serveur qui prendra le relais en cas de panne du serveur primaire. Il contient donc les mêmes informations de configuration que le serveur primaire SOA.

1. Serveur SOA secondaire interne
2. Serveur SOA secondaire externe

***

_**3. Contrôle de trafic Web généré par les employés :**_  

Il s’agit d’une méthode d’enregistrement et d’évaluation des informations concernant le trafic Web / Internet des employés de l'entreprise Woodytoys.

***

_**3. Gestion des identités des employés pour l’utilisation des services internes :**_  

C’est un point important à implémenter. La sécurité des informations des employés au sein de l’entreprise est primordiale. 

***

_**4. Sécurité DNS:**_  

> _**DNSSEC :**_  

Implémentation d’une signature cryptographique des enregistrements DNS via ‘DNS Security’.  
Le protocole DNSSEC renforce l'authentification du DNS en utilisant des signatures numériques basées sur la cryptographie à clé publique.  

L’authentification de l’origine des données permet au résolveur de vérifier cryptographiquement que les données qu’il a reçues proviennent bien de la zone qu’il pense être la source.  
Il y a une réelle protection de l’intégrité des données via le protocole DNSSEC standardisé par l'IETF.  

> _**TSIG : Transaction Signature**_   

C'est un protocole réseau qui permet une certaine sécurité des serveurs DNS.  
Il est utilisé pour fournir une forme d'authentification pour les mises à jour dynamiques des bases de données DNS. Il peut également être utilisé entre serveurs pour les requêtes.

>  _**Séparer les services en deux zones bien distinctes :**_  

Différencier DNS _**interne**_ et _**externe**_: cela comprend donc deux noms de domaine _différents_.

> _**Serveur SOA interne :**_  

Son rôle est de fournir les mappings DNS pour les hôtes et les services internes de l’entreprise WoodyToys. Ce serveur de noms est uniquement accessible par le résolveur DNS interne (Proxy). 

> _**Serveur SOA externe :**_  

C’est le serveur qui fait autorité pour le domaine externe (ex : domain.be).  
**Important** : Il va interdire la récursion !  

***


# Identification et comparaison des solutions possibles

## Descriptif des solutions possibles : les différents _serveurs DNS_ disponibles :
* BIND (Berkley Internet Name Daemon)
* PowerDNS 
* dbndns 
* djbdns
* Microsoft DNS

## Comparatif des différents serveurs DNS : 
|   | Linux | Windows | Mac-OS | Authoritative  | Récursive  | Secondaire | DNSSEC | TSIG | IPv6 | Gratuit |
|---|---|---|---|---| ---| --- |--- |--- |--- | ---|
| **BIND** |   OUI |  OUI | OUI | OUI |  OUI | OUI | OUI |  OUI |  OUI  | OUI  |
| **Power DNS** |  OUI | NON | Beta | OUI |  OUI |  OUI |OUI |  OUI |   OUI | OUI  |
| **dbndns** | OUI | NON | OUI | OUI  |  OUI |  OUI |NON | NON  |  OUI  | OUI  |
| **djbdns** | OUI | NON | OUI | OUI  |  OUI |  OUI |PARTIAL |  NON | PARTIAL   | OUI |
| **Microsoft DNS** | NON| NON| NON| OUI  | OUI  | OUI | OUI  |  OUI |  OUI  | NON  |
			
## Choix, descriptif précis et justification de la solution
Suite à l'analyse, nous préconisons l'utilisation du serveur _**BIND9**_ (Berkley Internet Name Daemon). C'est le serveur DNS le plus utilisé sur le WEB, spécialement sur les systèmes de type UNIX (Explication : Famille de systèmes d'exploitation multitâche et multi-utilisateur) et est devenu un standard.  

De plus, ce serveur est disponible sur la majorité des systèmes d'exploitation actuels (Linux, Windows, Mac-OS, BSD et Solaris). Contrairement aux autres serveurs DNS qui eux ne permettent pas leur implémentation sous Windows et / ou MacOS.  
BIND permet la création de serveurs dit 'Authoritative' (SOA ou serveur primaire), 'Récursive' (Forwarder / cache, Résolveur) et des serveurs secondaires (copie conforme d'un serveur SOA).  

Au niveau de la sécurité des serveurs DNS, BIND possède une large gamme d'outils. Celle-ci permet d'obtenir une sécurité accrue sur les différents serveurs DNS.  

Premièrement, BIND inclut _**DNSSEC**_ ou _'DNS Security'_. C'est un protocole qui renforce l'authentification du DNS en utilisant des signatures numériques basées sur la cryptographie à clé publique. Il y a donc une réelle protection des données via ce protocole de sécurité.   
  
Deuxièmement, BIND inclut  le protocole réseau _**TSIG**_ (Signature de transaction). Il est utilisé pour fournir une forme d'authentification pour les mises à jour dynamiques des bases de données DNS. Il peut également être utilisé entre serveurs pour les requêtes.  
Pour finir, l'utilisation de ces deux protocoles sera implémentée dans le projet actuel.

Le serveur BIND nous permet également de faire de l'IPv6, ce qui n'est pas le cas pour les serveurs _'djbdns'_. En outre, l'utilisation de l'IPv4 sera de mise pour ce projet actuel pour une raison d'une gestion plus aisée des différentes adresses IP au sein du réseau. De plus, lors d'une éventuelle évolution de l'infrastructure réseau, le passage d'IPv4 à IPv6 est toujours possible grâce à BIND.

Pour conclure, ce projet *d'Administration Systèmes* fait partie du cadre scolaire (EPHEC LLN). C'est pourquoi, l'utilisation d'un serveur DNS gratuit est obligatoire. Nous adopterons donc pour les serveurs BIND qui sont totalement gratuit au public. 

***

## Eléments de configuration  

- [ ] Configurer toutes les machines du réseau et y assigner à chacune une adresse IP. Pour se faire, il faut se référer au schéma réseau !



Pour installer les différents serveurs BIND, voici les étapes qu'il faudra suivre :

- [ ] Installer BIND9 via la commande `apt-get install bind9`  

> _**Pour les deux serveurs SOA (interne et externe) :**_  

#### 1. Configurer les options de BIND sur le DNS maître (SOA)  

- [ ] Editer le fichier `/etc/named.conf` et ajouter l'adresse IP du serveur DNS primaire.
- [ ] Configurer le mode 'authoritative sur la machine.
- [ ] Autoriser les réseaux ou zones sur lesquelles on peut envoyer ces requêtes en cas de réponse vide (`allow-query;`).
- [ ] Vérifier qu'il accepte les requêtes sur la bonne interface et le plus important : qu'il ne réponde qu'aux clients concernés par la zone.
- [ ] Configurer également pour qu'il ne réponde pas au requêtes récursives car c'est le rôle du résolveur.
- [ ] Via la commande `forwarders { }; ` déclarer le résolveur correspondant. S'il s'agit de la configuration du serveur externe, l'adresse IP du résolveur externe doit être incorporée dans ce fichier. Inversément avec le SOA interne -> Proxy.

#### 2. Création de deux fichiers de zones pour chaque serveur DNS : _**résolution standard**_ (nom de domaine en adresse IP : forward) et _**résolution inverse**_ (IP en nom de domaine). Tout ça pour un même domaine.  

- [ ] Création de deux fichiers de zones : `_/var/named/named.mydmn.org_` et `_/var/named/named.1.168.192.in-addr.arpa_`.
- [ ] Déclarer les différentes machines faisant partie de cette zone.
- [ ] Vérifier que le paramétrage n'a aucune erreur avec la commande `named-checkconf` et `named-checkzone`.
- [ ] Lancer les serveurs avec la commande `named -c /etc/bind/named.conf -g` : named.conf étant le fichier de configuration.
- [ ] Vérifier le bon fonctionnement du SOA avec la commande `nslookup <query> <IP SOA>`.
- [ ] Afin que tout le réseau ait accès à la zone, indiquer au résolveur qu'il peut forwarder les requêtes concernant la zone en question au serveur SOA.

***

> _**Pour le serveur DNS cache / forwarder externe:**_  

- [ ] Aller au répertoire `/etc/bind/`
- [ ] Editer le fichier named.conf avec nano ou vi
- [ ] Pour la directive `allow-recursion` : étendre vers les machines externes et Internet
- [ ] Pour la directive `listen-on` : configurer celle-ci afin que cela écoute sur toutes les interfaces
- [ ] Création des fichiers de zones
- [ ] Lancer le serveur avec la commande `named -g`
- [ ] Tester le résolveur depuis le SOA externe avec la commande `dig @<IP bind> www.google.com`

***

> _**Le serveur DNS cache / forwarder interne : Proxy DNS :**_  
Il faut appliquer la même configuration que pour le résolveur externe MAIS :  

- [ ] Pour la directive `allow-recursion` : uniquement étendre vers les machines internes (sécurité)
- [ ] Pour la directive `listen-on` : configurer celle-ci afin que la machine écoute uniquement sur les IP internes

***

> _**Configuration des deux serveurs esclaves / secondaires :**_  

On peut reprendre le même paramétrage que pour le serveur maître à quelques exceptions près. En commençant par le fichier /etc/named.conf :
  
- [ ] Remplacer l'adresse IP pour la directive `listen on` par sa propre IP (celle de la machine secondaire).
Ensuite :  
- [ ] Recopier les fichiers de configuration se trouvant dans le répertoire /var/named du SOA correspondant.

***

> _**Configuration de la sécurité DNS :**_    

_**Configuration DNSSEC**_ : Insérer sur chaque serveur DNS les trois lignes de commandes suivantes pour l'activer :  

- [ ] `dnssec-enable yes;`
- [ ] `dnssec-validation yes;`
- [ ] `dnssec-lookaside auto;`  
  
_**Configuration TSIG : 'Transaction Signature'**_

- [ ] Création d'un fichier pour le TSIG (exemple : `/named/keys`).
- [ ] Exécuter cette commande au même répertoire : `dnssec-keygen –a HMAC-SHA512 –b 512 –n HOST tsig-saturne.mydmn.org-jupiter.mydmn.org`. `saturne` étant le serveur maître et `jupiter` étant l'esclave.
- [ ] Deux fichiers vont alors être créés : `.key` et `.private`
- [ ] Il y a ensuite la possibilité de modifier les deux fichiers afin que le *TSIG* soit configurer correctement.
- [ ] Plus d'informations concernant la sécurité DNS : [*Plus d'infos*](https://www.it-connect.fr/chapitres/securiser-les-flux-dns-tsig-et-dnssec/)




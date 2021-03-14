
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

> _**TSIG :**_   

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
Suite à l'analyse, nous préconisons l'utilisation du serveur _**BIND**_ (Berkley Internet Name Daemon). C'est le serveur DNS le plus utilisé sur le WEB, spécialement sur les systèmes de type UNIX (Explication : Famille de systèmes d'exploitation multitâche et multi-utilisateur) et est devenu un standard.  

De plus, ce serveur est disponible sur la majorité des systèmes d'exploitation actuels (Linux, Windows, Mac-OS, BSD et Solaris). Contrairement aux autres serveurs DNS qui eux ne permettent pas leur implémentation sous Windows et / ou MacOS.  
BIND permet la création de serveurs dit 'Authoritative' (SOA ou serveur primaire), 'Récursive' (Forwarder / cache, Résolveur) et des serveurs secondaires (copie conforme d'un serveur SOA).  

Au niveau de la sécurité des serveurs DNS, BIND possède une large gamme d'outils. Celle-ci permet d'obtenir une sécurité accrue sur les différents serveurs DNS.  

Premièrement, BIND inclut _**DNSSEC**_ ou _'DNS Security'_. C'est un protocole qui renforce l'authentification du DNS en utilisant des signatures numériques basées sur la cryptographie à clé publique. Il y a donc une réelle protection des données via ce protocole de sécurité.   
  
Deuxièmement, BIND inclut  le protocole réseau _**TSIG**_ (Signature de transaction). Il est utilisé pour fournir une forme d'authentification pour les mises à jour dynamiques des bases de données DNS. Il peut également être utilisé entre serveurs pour les requêtes.  
Pour finir, l'utilisation de ces deux protocoles sera implémentée dans le projet actuel.

Le serveur BIND nous permet également de faire de l'IPv6, ce qui n'est pas le cas pour les serveurs _'djbdns'_. En outre, l'utilisation de l'IPv4 sera de mise pour ce projet actuel pour une raison d'une gestion plus aisée des différentes adresses IP au sein du réseau.  

Pour conclure, ce projet *d'Administration Systèmes* fait partie du cadre scolaire (EPHEC LLN). C'est pourquoi, l'utilisation d'un serveur DNS gratuit est obligatoire. Nous adopterons donc pour les serveurs BIND qui sont totalement gratuit au public. 

***

## Eléments de configuration
Pour installer les différents serveurs BIND, voici les étapes qu'il faudra suivre :


- [ ] Installer BIND9 via la commande `apt-get install bind9`
> _**Pour les deux serveurs SOA (interne et externe) :**_  

1. Configurer les options de BIND sur le DNS maître (SOA)
- [ ] Editer le fichier `/etc/named.conf` et ajouter l'adresse IP de du serveur DNS primaire.
- [ ] Préciser que l’on souhaite utiliser le mode récursif lorsque des requêtes sont émises (`Récursion yes;`).
- [ ] Autoriser les réseaux ou zones sur lesquelles on peut envoyer ces requêtes en cas de réponse vide (`allow-query;`).
- [ ] Via la commande `forwarders { }; ` déclarer le résolveur correspondant. S'il s'agit de la configuration du serveur externe, l'adresse IP du résolveur externe doit être incorporée dans ce fichier. Inversément avec le SOA interne -> Proxy.

2. Création des fichiers **deux** zones pour chaque serveur DNS : _**résolution standard**_ (nom de domaine en adresse IP) et _**résolution inverse**_ (IP en nom de domaine). Tout ça pour un même domaine.
- [ ] Création de deux fichiers de zones : `_/var/named/named.mydmn.org_` et `_/var/named/named.1.168.192.in-addr.arpa_`  

<details>
<summary>Exemple configuration fichier de zone (résolution _**standard**_)</summary>  
<p>  
$TTL 3600  
  
@ IN SOA masterdns.mydmn.org. root.mydmn.org. (  
        20170423         ; serial  
        10800              ; refresh  
        3600                ; retry  
        604800             ; expire  
        86400              ; minimum  
)  
  
@  IN          NS     masterdns.mydmn.org.  
@  IN          NS     slavedns.mydmn.org.  
@  IN          A           192.168.1.150  
@  IN          A           192.168.1.151  
@  IN          A           192.168.1.152  
@  IN          A           192.168.1.153  
</p>
</details>  
<details>
<summary>Exemple configuration fichier de zone (résolution *_inverse_*)</summary>  
<p>  
$TTL 86400  
  
@       IN SOA  masterdns.mydmn.org. root.mydmn.org. (  
                                20170423 ; serial  
                                    3600 ; refresh  
                                    1800 ; retry  
                                  604800 ; expire  
                                   86400 ; minimum  
)  
@               IN      NS      masterdns.mydmn.org.  
@               IN      NS      slavedns.mydmn.org.  
@               IN      PTR     mydmn.org.  
masterdns       IN      A       192.168.1.172  
slavedns        IN      A       192.168.1.173  
client1         IN      A       192.168.1.150  
client2         IN      A       192.168.1.151  
client3         IN      A       192.168.1.152  
client4         IN      A       192.168.1.153  
172             IN      PTR     masterdns.mydmn.org.  
173             IN      PTR     slavedns.mydmn.org.  
150             IN      PTR     client1.mydmn.org.  
151             IN      PTR     client2.mydmn.org.  
152             IN      PTR     client3.mydmn.org.  
153             IN      PTR     client4.mydmn.org.  
</p>
</details> 

- [ ]  Connecter le NAS au réseau local et le démarrer. Y accéder depuis le navigateur d'un autre poste via l'adresse xx.xx.xx.xx, et suivre la procédure d'installation.
- [ ]  Sur le PC du client, installer le logiciel ZZZZ pour permettre l'intégration du NAS à l'explorateur de fichiers
- [ ]  ...
- [ ]  ...
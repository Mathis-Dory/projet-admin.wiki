Responsable : Eliott Lepage
### Schéma réseau LOGIQUE:

![alt tag](https://github.com/Mathis-Dory/projet-admin/blob/main/Sch%C3%A9ma_r%C3%A9seau_v5.png)  

L'image ci-dessus représente le schéma réseau de l'entreprise WoodyToys qui comprend trois zones bien distinctes :  
- Zone Interne (en bleu).  
- Zone DMZ (en jaune).  
- Zone Entreprise (en rouge).  

> _**Zone Interne :**_  

La zone interne du réseau est qualifiée de zone "sécurisée". On y retrouve tous les services internes du réseau ainsi que les données confidentielles, sensibles. 

- Le _**SOA (Start Of Authority) interne**_ est un serveur qui fait autorité sur la zone. Il s’agit d’un serveur contenant la correspondance entre adresses IP et noms de domaine pour la zone correspondante. Il ne renverra donc sur aucun serveur s’il reçoit une requête, contrairement au résolveur DNS. 
- Le _**résolveur interne**_. Son rôle est de répondre aux requêtes récursives en recherchant le serveur de noms faisant autorité ou un cache de DNS contenant le résultat de la requête en question. 
- Le _**serveur WEB ERP**_ qui est uniquement joignable par les autres machines du réseau interne. Il contient les pages du site de gestion ERP.
- La _**base de données**_ contenant les données sensibles des employés de l'entreprise. Elle est uniquement accessible en interne, non-disponible sur Internet.  

> _**Zone DMZ  : Demilitarized Zone :**_

C'est la zone isolée du réseau interne par un firewall. Ce sous-réseau contient les machines étant susceptibles d'être accédées depuis Internet et depuis la zone interne du réseau.

- Le _**SOA externe**_ est le serveur qui fait autorité sur la zone DMZ.
- le _**serveur Mail**_ : Il va acheminer sur Internet des mails d'un expéditeur à un ou plusieurs destinataires selon les règles du protocole réseau SMTP. Il doit pouvoir être accédé depuis Internet et depuis la zone interne. 
- Le _**serveur VoIP**_ : Il permet d'effectuer des appels via Internet. Il doit également pouvoir être accédé depuis Internet et depuis la zone interne.
- Les deux _**serveurs WEB**_ (B2B.woodytoys.be et www.woodytoys.be). Ces deux serveurs détiennent les fichiers de configuration de leur site WEB correspondant. 

> _**Zone Entreprise :**_  

Cette zone est divisée en plusieurs sous-réseaux représentant les différentes parties "physiques" de l'entreprise.
On retrouve l'atelier, la direction, les commerciaux, la comptabilité et enfin le secrétariat.

### Schéma réseau PRATIQUE :  

![alt tag](https://github.com/Mathis-Dory/projet-admin/blob/main/Sch%C3%A9ma_pratique_v5.png)  

L'image ci-dessus représente le schéma réseau pratique de l'entreprise WoodyToys.
Nous pouvons remarquer que les différents services sont répartis sur trois VPS.  
Nous distinguons deux zones principales, l'Intranet qui comprend tous les services internes au réseau.
En ce qui concerne la deuxième zone, la zone DMZ, les services sont répartis sur deux VPS différents. Le choix du fait de diviser les services sur deux VPS différents pour la zone DMZ est la suivante : C'est une question d'organisation et de gestion des services au sein des VPS. Le fait de les mettre sur plusieurs VPS facilite la configuration et la gestion des différents services. 
(La base de données a été implémentée dans le VPS de Eliott et non dans le VPS de Gabrielle car celle-ci doit être accessible pour le serveur web.)

afin de séparer ceux qui doivent être accessibles uniquement en interne et ceux qui doivent être accessibles à la fois à l'intérieur et à l'extérieur

> _**Récapitulatif :**_   

 - Le VPS de Gabrielle se charge de la zone DMZ. Cette zone est isolée du réseau interne par un firewall. Ce sous-réseau contient les machines étant susceptibles d'être accédées depuis Internet et depuis la zone interne du réseau. C'est pourquoi on a décidé d'inclure le serveur Mail et le SOA externe dans ce VPS.
 - Le VPS de Mathis se charge des services internes au réseau de l'entreprise. Cette zone est qualifiée de zone "sécurisée". On peut y retrouver différents services (SOA interne, résolveur DNS, l'ERP WEB et enfin la base de données) ainsi que les VLAN des différents postes utilisateurs (L'atelier, la direction, le commercial, l'administration et enfin le secrétariat.
 - Le VPS de Eliott se retrouve dans la zone DMZ (Demilitarized Zone). Il contient trois services : le VoIP, les deux serveurs WEB (www.woodytoys.be et B2B.woodytoys.be) et la base de données du site WEB. Comme mentionné précédemment, cette zone est dédiée à isoler les machines étant susceptibles d'être accédées depuis Internet.

Les ports exposés par les VPS sont indiqués sur le schéma ci-dessus.


> _**Sécurité :**_
Chaque VPS est sécurisé avec Fail2Ban et UFW (Uncomplicated Firewall).

Dernière précision, nous utilisons les containers _**Docker**_ afin d'implémenter nos différents services.  


## Configuration transposable :

Les configurations apportées lors de ce projet seront facilement transposable vers une quelconque réelle entreprise. Cette transposabilité exige tout de même quelques précautions à prendre au niveau des configurations et de la structure des fichiers. Il y aura surement des problèmes lors de celle-ci car nous restons tout de même des étudiants et non des professionnels. Nous travaillons uniquement avec des containers Docker et des VPS mais lorsque cette transposabilité va se faire sur du vrai matériel, il est vrai qu'il y aura certains problèmes qui vont survenir.

Pour conclure, il serait tout à fait possible de transposer les fichiers de configurations vers une entreprise quelconque. Ceux-ci sont accessible sur notre repository GitHub. Chaque service fait référence à un fichier bien spécifique, cela facilite donc la compréhension des différents fichiers de configuration. Lien vers celui-ci : https://github.com/Mathis-Dory/projet-admin

## Sources :

- https://www.deltasight.fr/resolveur-dns-prive-grace-a-bind9/
- https://blog.varonis.fr/dns-kezako/#:~:text=R%C3%A9solveur%20DNS%20r%C3%A9cursif%20%3A%20un%20r%C3%A9solveur,le%20r%C3%A9sultat%20de%20la%20requ%C3%AAte.&text=Le%20serveur%20de%20noms%20faisant%20autorit%C3%A9%20est%20l'autorit%C3%A9%20finale,les%20noms%20et%20adresses%20IP.
- https://www.forcepoint.com/cyber-edu/firewall
- https://doc.ubuntu-fr.org/fail2ban
- https://moodle.ephec.be/pluginfile.php/216825/mod_resource/content/0/Admin-Res-Sys-II_3_DNS.pdf
- https://moodle.ephec.be/pluginfile.php/216830/mod_resource/content/0/Admin-Res-Sys-II_4_Web.pdf
- https://fr.wikipedia.org/wiki/Serveur_de_messagerie_%C3%A9lectronique

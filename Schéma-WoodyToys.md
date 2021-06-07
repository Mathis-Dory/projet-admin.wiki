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

![alt tag](https://github.com/Mathis-Dory/projet-admin/blob/main/sch%C3%A9ma_pratique_v6.png)  

L'image ci-dessus représente le schéma réseau pratique de l'entreprise WoodyToys.
Nous pouvons remarquer que les différents services sont répartis sur trois VPS.  
Nous distinguons deux zones principales, l'Intranet qui comprend tous les services internes au réseau.
En ce qui concerne la deuxième zone, la zone DMZ, les services sont répartis sur deux VPS différents.  
   
La répartition sur les différents VPS tient compte des services qui doivent uniquement être accessibles en interne et ceux qui doivent être accessible à la fois en interne et en externe. Pour ce qui est des VPS de Eliott et Gabrielle, les différents services ont été répartis selon une question d'uniformité. Il faut tout de même souligner le fait que les services WEB ainsi que la base de données doivent se retrouver sur le même VPS (VPS Eliott).

> _**Récapitulatif :**_   

 - Le VPS de Gabrielle se charge de la zone DMZ. Cette zone est isolée du réseau interne par un firewall. Ce sous-réseau contient les machines étant susceptibles d'être accédées depuis Internet et depuis la zone interne du réseau. C'est pourquoi on a décidé d'inclure le serveur Mail et le SOA externe dans ce VPS.
 - Le VPS de Mathis se charge des services internes au réseau de l'entreprise. Cette zone est qualifiée de zone "sécurisée". On peut y retrouver différents services (SOA interne, résolveur DNS, l'ERP WEB et enfin la base de données) ainsi que les différents postes utilisateurs (L'atelier, la direction, le commercial, l'administration et enfin le secrétariat).
 - Le VPS de Eliott se retrouve dans la zone DMZ (Demilitarized Zone). Il contient trois services : le VoIP, les deux serveurs WEB (www.woodytoys.be et B2B.woodytoys.be) et la base de données du site WEB. Comme mentionné précédemment, cette zone est dédiée à isoler les machines étant susceptibles d'être accédées depuis Internet.

Les ports exposés par les VPS sont indiqués sur le schéma ci-dessus.


> _**Sécurité :**_
Chaque VPS est sécurisé avec Fail2Ban et UFW (Uncomplicated Firewall).

Dernière précision, nous utilisons les containers _**Docker**_ afin d'implémenter nos différents services.  


## Configuration transposable :
Afin de rendre la portabilité possible pour ce projet, il doit être configuré de la manière la plus proche possible de celle d'un réseau dans la vie réelle. Afin de transposer les configurations sur une quelconque autre machine, nous avons utilisé des Dockerfile et Docker-compose.
Par contre, des soucis de compatibilité peuvent avoir lieux. 
Si l'entreprise en question souhaite utiliser des adresses IP différentes que celles configurées dans ce projet, il va falloir les changer afin de permettre une liaison correcte. Il faut également préciser que chaque service (Web, DNS, Mail, ...) se trouve sur un docker différent et que le VoIP a été configuré avec un docker-compose. Le reste des fichiers de configuration ainsi que les fichiers sources des pages web sont transposables, aucune modification ne doit être apportée afin que ceux-ci soient compatibles.

Pour conclure, il serait possible de transposer les fichiers de configurations vers une entreprise quelconque. Ceux-ci sont accessible sur notre repository GitHub. Chaque service fait référence à un fichier bien spécifique, cela facilite donc la compréhension des différents fichiers de configuration. Lien vers celui-ci : [https://github.com/Mathis-Dory/projet-admin](https://github.com/clementinesacre/AdminReseauxII)

## Sources :

- https://www.deltasight.fr/resolveur-dns-prive-grace-a-bind9/
- https://blog.varonis.fr/dns-kezako/#:~:text=R%C3%A9solveur%20DNS%20r%C3%A9cursif%20%3A%20un%20r%C3%A9solveur,le%20r%C3%A9sultat%20de%20la%20requ%C3%AAte.&text=Le%20serveur%20de%20noms%20faisant%20autorit%C3%A9%20est%20l'autorit%C3%A9%20finale,les%20noms%20et%20adresses%20IP.
- https://www.forcepoint.com/cyber-edu/firewall
- https://doc.ubuntu-fr.org/fail2ban
- https://moodle.ephec.be/pluginfile.php/216825/mod_resource/content/0/Admin-Res-Sys-II_3_DNS.pdf
- https://moodle.ephec.be/pluginfile.php/216830/mod_resource/content/0/Admin-Res-Sys-II_4_Web.pdf
- https://fr.wikipedia.org/wiki/Serveur_de_messagerie_%C3%A9lectronique

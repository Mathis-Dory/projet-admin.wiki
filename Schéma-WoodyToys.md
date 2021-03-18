Responsable : Eliott Lepage
### Modélisation du schéma réseau de l'entreprise WoodyToys :

![alt tag](https://github.com/Mathis-Dory/projet-admin/blob/main/Sch%C3%A9ma_r%C3%A9seau.png)  

L'image ci-dessus représente le schéma réseau de l'entreprise WoodyToys qui comprend trois zones bien distinctes :  
- Zone Interne (en bleu).  
- Zone DMZ (en jaune).  
- Zone Entreprise (en rouge).  

> _**Zone Interne :**_  

La zone interne du réseau est qualifiée de zone "sécurisée". On y retrouve tous les services internes du réseau ainsi que les données confidentielles, sensibles. Les différents services faisant parties de celle-ci sont :  

- Le _**SOA (Start Of Authority) interne**_ est un serveur qui fait autorité sur la zone. Il s’agit d’un serveur contenant la correspondance entre adresses IP et noms de domaine pour la zone correspondante. Il ne renverra donc sur aucun serveur s’il reçoit une requête, contrairement au résolveur DNS. 
- Le _**résolveur interne**_. Son rôle est de répondre aux requêtes récursives en recherchant le serveur de noms faisant autorité ou un cache de DNS contenant le résultat de la requête en question. 
- Le _**serveur WEB ERP**_ qui est uniquement joignable par les autres machines du réseau interne. Il contient les pages du site de gestion ERP.
- La _**base de données**_ contenant les données sensibles des employés de l'entreprise. Elle est uniquement accessible en interne, non-disponible sur Internet.  

> _**Zone DMZ  : Demilitarized Zone :**_

C'est la zone isolée du réseau interne par un firewall. Ce sous-réseau contient les machines étant susceptibles d'être accédées depuis Internet et de la zone interne du réseau. Les différents services faisant parties de celle-ci sont :  

- Le _**SOA externe**_ est le serveur qui fait autorité sur la zone DMZ.
- le _**serveur Mail**_ : Il va acheminer sur Internet des mails d'un expéditeur à un ou plusieurs destinataires selon les règles du protocole réseau SMTP. Il doit pouvoir être accédé depuis Internet et depuis la zone interne. 
- Le _**serveur VoIP**_ : Il permet d'effectuer des appels via Internet. Il doit également pouvoir être accédé depuis Internet et depuis la zone interne.
- Les deux _**serveurs WEB**_ (B2B.woodytoys.be et www.woodytoys.be). Ces deux serveurs détiennent les fichiers de configuration de leur site WEB correspondant. 

> _**Zone Entreprise :**_
Cette zone est divisée en plusieurs sous-réseaux représentant les différentes parties "physiques" de l'entreprise.


Cette zone est la zone 'Entreprise' et qui contient plusieurs sous-réseaux.
Chaque sous-réseau contient une adresse IP et il aura accès à la zone interne ainsi que externe.

Cette zone se compose de plusieurs sous-réseaux représentant les différentes parties physiques de l'entreprise. On retrouve l'atelier, la direction, les commerciaux, la comptabilité et enfin le secrétariat.





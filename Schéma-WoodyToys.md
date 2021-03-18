Responsable : Eliott Lepage
### Modélisation du schéma réseau de l'entreprise WoodyToys :

![alt tag](https://github.com/Mathis-Dory/projet-admin/blob/main/Sch%C3%A9ma_r%C3%A9seau.png)  

L'image ci-dessus représente le schéma réseau de l'entreprise WoodyToys qui comprend trois zones bien distinctes :  
- Zone Interne (en bleu).  
- Zone DMZ (en jaune).  
- Zone Entreprise (en rouge).  

> _**Zone Interne :**_  

La zone interne du réseau est qualifiée de zone "sécurisée". On y retrouve tous les services internes du réseau ainsi que les données confidentielles, sensibles. Les différents services faisant parties de celle-ci sont :  

- Le _**serveur WEB ERP**_ qui est uniquement joignable par les autres machines du réseau interne. Il contient les pages du site de gestion ERP.
- Le _**résolveur interne**_. Son rôle est de répondre aux requêtes récursives en recherchant le serveur de noms faisant autorité ou un cache de DNS contenant le résultat de la requête en question.
- Le _**SOA (Start Of Authority) interne**_ est un serveur qui fait autorité sur la zone. Il s’agit d’un serveur contenant la correspondance entre adresses IP et noms de domaine pour la zone correspondante. Il ne renverra donc sur aucun serveur s’il reçoit une requête, contrairement au résolveur DNS.
- La _**base de données**_ contenant les données sensibles des employés de l'entreprise. Elle est uniquement accessible en interne, non-disponible sur Internet.







- https://blog.varonis.fr/dns-kezako/#:~:text=R%C3%A9solveur%20DNS%20r%C3%A9cursif%20%3A%20un%20r%C3%A9solveur,le%20r%C3%A9sultat%20de%20la%20requ%C3%AAte.&text=Le%20serveur%20de%20noms%20faisant%20autorit%C3%A9%20est%20l'autorit%C3%A9%20finale,les%20noms%20et%20adresses%20IP.
- 


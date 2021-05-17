## Identification des risques

Sur base du top 10 OWASP qui est disponible [ici](https://owasp.org/www-project-top-ten/) nous pouvons retrouver :

* A1 Injection
     + Se produit quand une donnée non fiable est envoyée à un interpréteur en tant qu'élément d'une commande ou d'une requête. Le pirate est donc en mesure d'envoyer des commandes et des requêtes directement depuis cet interpréteur. On parle généralement d'injection SQL ou LDAP.

* A2 Broken identification
     + Permet d'usurper l'identité de un ou plusieurs comptes sur base d'une mauvaise implémentation du système d'authentification en détournant par exemple un jeton ou en récupérant un mot de passe.

* A3 Sensitive Data Exposure
     + Cette vulnérabilité se produit lorsque des données sensibles comme des mots de passes, des informations bancaires ou autres types de données sensibles se retrouvent exposées de manière non sécurisée. Afin de contrer cela, un chiffrement est nécessaire.

* A4 XML External entities
     + Cette attaque se produit lorsque l'entrée XML contenant une référence à une entité externe est traitée par un analyseur XML mal configuré. Cette attaque peut conduire à la divulgation de données confidentielles, à un déni de service, à la falsification de demandes côté serveur, à l'analyse des ports du point de vue de la machine où se trouve l'analyseur et à d'autres impacts sur le système.

* A5 Broken Access Control
     + Cette attaque se produit lorsque les permissions données aux utilisateurs sont mal configurées. Cela peut conduire à un accès aux comptes d'autres utilisateurs, à une exposition des fichiers sensibles, à la modification des données d'autres utilisateurs, à ma modification des droits d'accès, etc.

* A6 Security Misconfiguration
     + Se produit lorsque l'on utilise des configurations par défaut non sécurisées, des en-têtes HTTP mal configurées, des configurations incomplètes ou que l'on ne tient pas à jour son application.

* A7 Cross Site Scripting (XSS)
     + Cette faille permet d'injecter du contenu dans un page et donc de modifier le rendu de cette page. Cela est très utile pour des pratiques tel que le fishing ou le vol de cookies.

* A8 Insecure Deserialization
     + La désérialisation non sécurisée est une vulnérabilité qui se produit lorsque des données non fiables sont utilisées pour abuser de la logique d'une application, causer un déni de service (DoS, Deny of Service), ou même exécuter du code arbitraire. La plupart du temps, cette faille est exploitée grâce au système du _Man In The Middle_.

* A9 Using Components with Known Vulnerabilities
     + Les composants, tels que les bibliothèques, frameworks et autres modules logiciels, fonctionnent avec les mêmes privilèges que l'application. Si un des composantes se retrouve exploité, cela peut entrainer une perte de données et compromettre la sécurité d'un serveur.

* A10 Insufficient Logging & Monitoring
     + La plupart des études de failles montrent que le temps nécessaire pour détecter une faille est supérieur à 200 jours. Si un système est laissé à l'abandon, alors cela augmente considérablement les chances des pirates d'exploiter une faille.

## Contre-mesures contrant les risques identifiés

| Solution | Fail | Explications |
| --- | --- | --- |
| Surveillance des logs et maintenance du serveur | A9, A10 | Tenir à jour son serveur est le meilleur moyen de prévenir des fails et de minimiser les risques |
| EASPI | A1, A2, A4, A7 | API développée par OWASP permettant aux développeurs de tester la sécurité de leurs codes en protégeant par exemple les formulaires des injections |
| ModSecurity | 

Il faut également protéger les formulaires afin d'éviter les attaques de types injections. Il est également possible de forcer les utilisateurs à utiliser des mots de passe forts et imposer un délai de connexion dans le cas d'un trop gros nombre de tentatives échouées afin d'éviter des attaques force brut sur l'authentification. Il est également suggéré d'utiliser l'authentification à double facteur. Il faut également imposer un délai de validité aux jetons de connexions et éviter d'exposer les id de connexions dans les urls. Un certificat SSL/TLS permet également de chiffrer les données en transit et permet donc d'éviter d'exposer les données sensibles. Il faut également vérifier que les en-têtes HTTP proviennent de notre serveur et pas d'un autre endroit afin d'empêcher les attaques par détournement de cliques ou les failles XSS. L'utilisation d'un WAF (Web Application Firewall) peut également nettement améliorer la sécurité de notre serveur. Étant donné que notre serveur web se trouve sur un VPS OVH, nous possédons par défaut une couverture anti-DDOS fournie par OVH.

## Choix des contre-mesures et justification.

| ESAPI | MODSECURITY | FAIL2BAN | OpenSSL | Faire des backups | Certbot |
| --- | --- | --- | --- | --- | --- |
|API développée par OWASP permettant aux développeurs de tester la sécurité de leurs codes | WAF permettant de filtrer les requêtes | Fail2Ban est un outil qui permet de sécuriser les connexions au serveur web | OpenSSL permet de chiffrer les données en transit sur le serveur est permet donc d'obtenir un certificat SSL pour HTTPS | Faire des backups est un bon moyen d'assurer l'intégrité des informations en cas de piratages informatiques| Permet la création d'un certificat HTTPS |
## Identification des risques résiduels (non-couverts par des contre-mesures)

Notre service web est en grande partie sécurisé par les contre-mesures mise en place voir le [tableau](https://github.com/Mathis-Dory/projet-admin/wiki/Sécurisation-du-service-web#choix-des-contre-mesures-et-justification) ci dessus. Cependant, en informatique rien n'est sécurisé à 100%. Il faut donc rester vigilant et surveiller les logs du serveur web afin de prévenir toute attaques ou tentatives d'attaques. 
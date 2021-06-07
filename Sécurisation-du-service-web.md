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

| Solution | Faille | Explications |
| --- | --- | --- |
| Surveillance des logs et maintenance du serveur | A9, A10 | Tenir à jour son serveur est le meilleur moyen de prévenir des fails et de minimiser les risques |
|ESAPI | A1, A2, A4, A7 | API développée par OWASP permettant aux développeurs de tester la sécurité de leurs codes en protégeant par exemple les formulaires des injections |
| ModSecurity | La plupart des fails du top 10 OWASP | Est un WAF ( Web Application Firewall) qui permet de protéger un serveur Apache/Ngnix de nombreuses attaques reprises dans le top 10 OWASP |
| Fail2Ban | A2, A6 | Fail2Ban permet de d'analyser les logs et en cas de flood de bloquer une adresse IP. Il protège donc des attaques de type force brut |
| Certbot | A2, A3, A6, A8 | Certbot est une entité de certification qui permet de chiffré les communications au seins du serveur afin de protéger les données sensibles |
| Anti DDOS | A4, A8, A9 | Notre VPS est hébergé chez OVH qui propose par défaut une protection anti DDOS |
| Protection des ports | A6 mais engendrer un accès vers d'autres failles | Il faut faire attention à ne pas exposer des ports sensibles car l'exploitation de ports non sécurisés peut entrainer une faille et ouvrir une porte au pirate vers un accès administrateur par exemple |
| Sauvegarde de backups | Toutes les failles | Faire des backups est le meilleur moyen d'assurer une intégrité des données en cas de problèmes |
| Verification des droits des utilisateurs | A5 | Il faut faire attention à ne pas accorder des droits trop puissants aux utilisateurs afin que ceux-ci ne les utilisent pas de manière malveillante |
| UFW | A6 | Uncomplicated Firewall est un firewall permettant notamment de protéger les ports des serveurs |
## Choix des contre-mesures et justification.

Dans le cadre du projet, nous allons utiliser Certbot pour le certificat HTTPS étant donné qu'il est gratuit et très simple d'utilisation. Le fait de crypter les échanges est une solution qui protège de la plupart des failles OWASP. De plus, nous allons mettre en place UFW afin de protéger les ports. Un fail2Ban est également une bonne option afin de vérifier les logs et protéger des attaques flood. Nous allons également configurer les permissions utilisateurs afin de nous assurer que les utilisateurs n'aient pas accès à des fichiers sensibles. En ce qui concerne les formulaires, nous allons aussi les sécuriser afin d'éviter les attaques de types injections. Pour cela, nous allons devoir modifier le code PHP en ajoutant des vérifications dans les formulaire.

## Identification des risques résiduels (non-couverts par des contre-mesures)

Notre service web est protégé par la plupart des failles OWASP. Cependant, nous pourrions encore renforcer la sécurité en utilisant par exemple l'API ESAPI pour nous assurer que notre code est bien protégé des injections. Nous devrions également mettre en place un système de backups automatique et utiliser un WAF tel que ModSecurity pour maximiser la sécurité de notre service web. Nous nous trouvons le cadre d'un projet et il n'y aura donc plus de suite à notre serveur. Dans la réalité, nous devrions surveiller les logs et nous occuper de la maintenance afin de tenir nos applications à jour.

## Étapes de sécurisation

* Certbot
     + Se rendre dans le container Nginx.
     + Installer Certbot `apt install python3-certbot-nginx`.
     + Tester la configuration Nginx avec `nginx -t`.
     + Installer le certificat HTTPS pour le web public et le b2b `certbot --nginx -d b2b.l1-2.ephec-ti.be -d www.l1-2.ephec-ti.be`.
     + Répondre aux différentes questions.
     + Choisir l'option numéro 2 pour le Webroot.

* UFW
     + Se rendre dans le VPS
     + Installer UFW `sudo apt-get install ufw`.
     + Vérifier le status avec `sudo ufw status`.
     + Activer UFW avec `sudo ufw enable`.
     + Afficher les règles avec `sudo ufw status verbose`.
     + On autorise le traffic sortant avec `sudo ufw default allow outgoing` et on interdit le traffic entrant avec `sudo ufw default deny incoming`.
     + On autorise le port 22 en TCP et UDP pour SSH `sudo ufw allow 22`.
     + On autorise le port 443 pour HTTPS avec `sudo ufw allow 443`.
     + On autorise le port HTTP 80 avec `sudo ufw allow 80`.
     + On n'autorise pas le port 3306 de la db MySQl avec `sudo ufw deny 3306`.
     + Ne pas oublier de réactiver les règles avec `sudo ufw enable`.
     + La configuration peut être modifiée afin de correspondre avec les autres services ( ex: sudo ufw allow 5060 pour autoriser SIP pour le VOIP ).

* Fail2ban
     + Se rendre sur le VPS.
     + Installer Fail2Ban `sudo apt-get install fail2ban`.
     + `systemctl status fail2ban` pour voir le status de fail2ban.
     + `systemctl enable fail2ban` pour un lancement automatique de fail2ban.
     + `systemctl start fail2ban` pour lancer fail2ban.
     + Le fichier de configuration de trouve dans `/etc/fail2ban/jail.conf`.

* Sécurisation des formulaires
     + Afin de sécuriser les formulaires, nous devons directement nous rendre dans les fichiers de code.
     + Se rendre dans le container avec `docker exec -ti nginx /bin/bash`.
     + Se rendre dans `/var/www/b2b` et ouvrir le fichier `index.php`.
     + Nous allons rajouter htmlentities() devant chaque variable PHP faisant référence à un input ( ex : htmlentities($POST["article"]) ). Cela permet d'éviter les failles XSS.
     + Si nous avions utilisé une requête `SELECT * FROM b2bboutique` qui en plus, utilisait une condition dépendante de l'input des formulaires, nous aurions du ajouter `$mysqli->real_escape_string()` devant les variables faisant référence à un input afin de nous protéger des injections SQL.

* Permissions des fichiers
     + Se rendre dans le container docker.
     + Changer le propriétaire root des dossiers et fichiers `/var/www` par web ( il faut avoir crée le user web ), avec la commande `chown -R web:web /var/www/`.
     + Faire la même chose pour les dossiers et fichiers `/etc/nginx`.
     + Réduire les permissions accordées avec `chmod -R 555 web /var/www` pour n'autoriser que la lecture et l'execution.

* Permissions d'accès à la DB
    + la connexion en tant que `root` à la db depuis le container nginx doit être refusée mais autorisé l'utilisateur `admin`.
    + Il faut se connecter au container de la db.
    + Modifier le user `root` afin de n'autoriser qu'une connexion en localhost, cela permettra de refuser tout autre connexion par exemple, celle depuis le container nginx `ALTER USER 'root'@'localhost' IDENTIFIED BY 'mysqlb2b`.
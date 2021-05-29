## Identification des risques

Tout d'abord, en ce qui concerne l'intranet (ERP-WEB et la base de données)  nous pouvons évidemment citer les top 10 OWASP expliqué pour la sécurisation du service web [ici](https://github.com/Mathis-Dory/projet-admin/wiki/Sécurisation-du-service-web#identification-des-risques).

Pour le SOA interne et le résolveur les risques sont les suivants:

* Attaques MITM ( Man In The Middle )
     + Spoofing & Cache poisoning
          * Cette attaque permet d'empoisonner les caches DNS, ce qui peut par exemple servir à rediriger les requêtes vers un autre appareil ( Client A veut visiter Site B, il sera renvoyé sur Site C à la place). Pour cela, le pirate doit d'abord renifler le réseau (spoofing) afin d'identifier les requêtes visées.
* Deny of Service
     + Cette attaque consiste à envoyer une multitude de requêtes en même temps au serveur DNS afin qu'il soit surchargé et donc mis hors service.


## Contre-mesures contrant les risques identifiés

Les contre-mesures de l'ERP-WEB et de la base de données sont pareilles à celles du service web. Nous pouvons les retrouver [ici](https://github.com/Mathis-Dory/projet-admin/wiki/Sécurisation-du-service-web#contre-mesures-contrant-les-risques-identifiés).

Contre-mesures additionnels pour les services internes par rapport à celles du web public:

| Solution | Faille | Explications |
| --- | --- | --- |
| Masquer la version de bind | Tout types | En cybersécurité, moins on donne d'information au mieux c'est. Nous allons donc masquer la version de bind9 afin que les pirates ne puissent pas se renseigner sur les failles existantes |
| Anti DDOS OVH | Deny of Service | OVH propose par défaut une anti DDOS pour les VPS |
| Isolation des services internes en dehors de la DMZ | MITM | Le fait d'isoler nos services internes permet de les rendre "invisibles" aux yeux de l'internet public et de configurer des restrictions au niveau des requêtes |
| Mise en place d'un firewall | DDOS, MITM | Le firewall peut nous permettre d'approuver ou rejeter des requêtes afin de mieux contrôler le flux de notre zone interne |

## Choix des contre-mesures et justification.

Nous allons mettre en place un certificat HTTPS pour l'ERP web en utilisant CertBot ainsi qu'un firewall tel que UFW afin de ne pas exposer les ports de la base de données. Fail2ban va également nous être utile pour éviter les attaques flood et pour vérifier les logs. Pour le SOA interne et le résolveur, nous allons définir quels requêtes sont autorisées et nous allons également cacher la version de bind9. Par défaut l'anti DDOS d'OVH est activé.

## Identification des risques résiduels (non-couverts par des contre-mesures)

Nous ne connaissons pas les limites du système anti DDOS d'OVH mais une grosse attaque pourrait sans doute faire tomber ce système. Des backups de l'intranet devrait également être réalisée afin d'assurer une intégrité des données en cas de problème. ModSecurity peut également être utile pour l'intranet et des maintenances régulières sont nécessaires pour une bonne optimisation de la sécurité. Il faudrait également chiffrer les requêtes DNS et les authentifier à l'aide de DNSSEC et DOT (DNS OVER TLS) mais cela se fait dans le DNS public.

## Étapes de sécurisation

* Certbot
     + Se rendre dans le container Nginx.
     + Installer Certbot `apt install python3-certbot-nginx`.
     + Tester la configuration Nginx avec `nginx -t`.
     + Installer le certificat HTTPS pour l'intranet `certbot --nginx -d intranet.l1-2.ephec-ti.be`.
     + Répondre aux différentes questions.
     + Choisir l'option numéro 2 pour le Webroot.

* UFW (normalement déjà configuré via le web public)
     + La configuration peut être retrouvée [ici](https://github.com/Mathis-Dory/projet-admin/wiki/Sécurisation-du-service-web#Étapes-de-sécurisation)
     + S'assurer que le port 3306 de la base de données a bien été sécurisée.

* Fail2Ban (normalement déjà configuré via le web public)
      + La configuration peut être retrouvée [ici](https://github.com/Mathis-Dory/projet-admin/wiki/Sécurisation-du-service-web#Étapes-de-sécurisation)

* Cacher la version de bind9
     + Se rendre dans le container du DNS public.
     + Se rendre dans `/etc/bind/`.
     + Modifier le fichier `named.conf.options`.
     + Rajouter la ligne suivante `version "unknown";`
     + Relancer le container.

* Filtrer les requêtes DNS (Mise en place des ACL (Access List)
     + Se rendre dans le container du DNS.
     + Se rendre dans `/etc/bind/`.
     + Modifier le fichier named.conf.local.
     + Rajouter les ACL des services de la zone interne `acl internals {
  135.125.101.225;
  135.125.101.244;
  135.125.101.213;
  localhost;
};`
     + Pour la `view internal`, ajouter la ligne `match-clients { internals; };` et `allow-recursion { internals; };`.
     + Relancer le container.
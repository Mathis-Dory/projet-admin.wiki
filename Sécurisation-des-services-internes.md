## Identification des risques

Tout d'abord, en ce qui concerne l'intranet (ERP-WEB et la base de données)  nous pouvons évidemment citer les top 10 OWASP expliqué pour la sécurisation du service web [ici](https://github.com/Mathis-Dory/projet-admin/wiki/Sécurisation-du-service-web#identification-des-risques).

Pour le SOA interne et le résolveur les risques sont les suivants:

* Attaques MITM ( Man In The Middle )
     + Spoofing & Cache poisoning
          * Cette attaque permet d'empoisonner les caches DNS, ce qui peut par exemple servir à rediriger les requêtes vers un autre appareil ( Client A veut visiter Site B, il sera renvoyé sur Site C à la place). Pour cela, le pirate doit d'abord renifler le réseau (spoofing) afin d'identifier les requêtes visées.
* Deny of Service
     + Cette attaque consiste à envoyer une multitude de requêtes en même temps au serveur DNS afin qu'il soit surchargé et donc mis hors service.


## Contre-mesures contrant les risques identifiés

Les contre mesures de l'ERP-WEB et de la base de données sont pareilles à celles du service web. Nous pouvons les retrouver [ici](https://github.com/Mathis-Dory/projet-admin/wiki/Sécurisation-du-service-web#contre-mesures-contrant-les-risques-identifiés).

Voici le tableau des contre mesures pour le SOA interne et le résolveur:

| Solution | Faille | Explications |
| --- | --- | --- |
|DNSSEC | Attaques MITM | DNSSEC permet de signer les données DNS afin de s'assurer de l'authenticité de celles-ci |
| Anti DDOS OVH | Deny of Service | OVH propose par défaut une anti DDOS pour les VPS |
| DOT | Attaques MITM | Dns Over TLS permet de crypter les données DNS afin de les rendre illisible |
| Dns Over HTTPS | Attaques MITM | Alternative à DOT mais utilise le protocole HTTPS à la place |

## Choix des contre-mesures et justification.

Nous allons mettre en place un certificat HTTPS pour l'ERP web en utilisant CertBot ainsi qu'un firewall tel que UFW afin de ne pas exposer les ports de la base de données. Fail2ban va également nous être utile pour éviter les attaques flood et pour vérifier les logs. Pour le SOA interne et le résolveur, nous utiliserons DNSSEC car il est extrêmement populaire et permet de s'assurer de la validité des requêtes DNS ainsi que DOT afin de les chiffrer. Par défaut l'anti DDOS d'OVH est activé.

## Identification des risques résiduels (non-couverts par des contre-mesures)

Nous ne connaissons pas les limites du système anti DDOS d'OVH mais une grosse attaque pourrait sans doute faire tomber ce système. Des backups de l'intranet devrait également être réalisée afin d'assurer une intégrité des données en cas de problème. ModSecurity peut également être utile pour l'intranet et des maintenances régulières sont nécessaires pour une bonne optimisation de la sécurité.
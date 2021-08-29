## Identification des risques

### Interception des paquets : messages uniques non authentifiés  
  - L'attaque de l'homme du milieu (HDM) ou **`man-in-the-middle attack (MITM)`** a pour but d'intercepter les communications entre deux entités, sans que ni l'une ni l'autre ne puisse se douter que le canal de communication a été compromis.  
  - Réponses falsifiés
    - **`Phishing`** : lors de l'envoi d'une réponse contenant l'adresse IP du site falsifié. Ainsi le fraudeur peut récupérer des informations personnelles de sa victime dans le but d'usurper l'identité de la personne.   
    
      **Solutions :** 
      - Mettre à jour les serveurs DNS.
      - Configurer le serveur DNS pour qu'il ne résolve directement que les noms des machines du domaine sur lequel il a autorité.
      - Limiter le cache et vérifier qu'il ne garde pas les enregistrements additionnels.
---

### Corruption des données d'un serveur
  - **`Cache poisoning`** : c'est une technique permettant de leurrer les serveurs DNS afin de leur faire croire qu’ils reçoivent une réponse valide à une requête qu’ils effectuent, alors qu’elle est frauduleuse.

  **Solutions :** Les meilleures méthodes pour empêcher une attaque par empoisonnement du cache DNS incluent la mise à jour régulière du programme et la suppression régulière des caches DNS des machines et des systèmes réseau.

---

### Déni de service
  - **`Les attaques DDoS`** se produisent généralement à l’aide d’un botnet (explications : [botnet](https://www.kaspersky.fr/resource-center/threats/botnet-attacks)). L’attaquant utilise un réseau d’ordinateurs infectés par des logiciels malveillants pour envoyer de grandes quantités de trafic vers une cible, comme un serveur. Le but est de surcharger la cible et de ralentir ou de l’écraser.

---

## Contre-mesures contrant les risques identifiés

### Sécurisation du DNS 
 - **`DNSSec

## Choix des contre-mesures et justification.

## Identification des risques résiduels (non-couverts par des contre-mesures)
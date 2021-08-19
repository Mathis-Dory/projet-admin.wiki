### Introduction
> Petite précision : la configuration mail n'a pas été faite ou du moins n'est pas terminée (responsable configuration mail : Gabrielle Cruz).  

Plus d'informations concernant l'analyse ainsi que la documentation mail : [mail](https://github.com/Mathis-Dory/projet-admin/wiki/Analyse-du-service-Mail) et [documentation](https://github.com/Mathis-Dory/projet-admin/wiki/Documentation-Mail).

## Identification des risques et solutions :

### Confidentialité : messages POP, IMAP et SMTP en clair et intégrité :

Un des principaux défauts des protocoles SMTP, POP et IMAP est que les messages circulent en clair sur le réseau.  
Ainsi il est possible à l'aide d'un sniffer de capturer les trames. Celles-ci n'étant pas cryptées, on peut alors y lire les données.
Pour contrer cela de plus en plus de gens ont recours à une méthode de chiffrage de les mails importants.  

**Solutions :**
  * Méthode de chiffrage : **`S/MIME`**
    * Données signées et sous enveloppe
    * Utilisation de la cryptographie asymétrique
  * PGP : Pretty Good Privacy : est un logiciel de chiffrement cryptographique. PGP se propose de garantir la confidentialité et l'authentification pour la communication des données.
  * La vigilance et la sensibilisation des personnes.
  * Sécuriser les adresses email, ainsi que les adresses IP.
  * Un double contrôle en cas d’email impliquant une transaction financière.

### La technique du spoofing :  

L’usurpation d’identité via e-mail est de plus en plus utilisée par les hackers. Il s’agit d’une technique de piratage visant à induire en erreur le destinataire d’un message électronique, grâce à une adresse mail ressemblant fortement à celle d’un expéditeur connu.  

**Solutions :** 
  * Rester vigilant.
  * Se méfier des pièces jointes étranges.
  * Changer régulièrement vos mots de passe.
  * Vérifier les liens avant de cliquer.

### Le spam :

Si le serveur mail est mal configuré, il peut servir de serveur relais. Cette technique est très utilisée par les spammeurs qui sont toujours en quête de serveurs mal sécurisés. Via le spam, ils peuvent envoyer leurs messages de spam tout en étant difficilement repérables.

**Solutions :**  
 * ``Filtres`` :
   * Basés sur le format et sur le contenu du message
   * Exemple : SpamAssassin
     *  Le but de ce logiciel est de filtrer le trafic des courriels pour éradiquer les courriels reconnus comme pourriels ou courriels non sollicités.
   * White/Black lists
 * ``La législation``  


#### Installation du filtre anti spam : 
```
apt-get install -y spamassassin spamc
```
Après avoir exécuté cette commande, il faut faire quelques modifications dans le fichier MASTER de PostFix.
```
sudo nano /etc/postfix/master.cf
```
Et ajouter / modifier : 
```
smtp      inet  n       -       -       -       -       smtpd
-o content_filter=spamassassin
```
Enfin, ajouter en fin de fichier de configuration : 
```
spamassassin unix -     n       n       -       -       pipe
user=spamd argv=/usr/bin/spamc -f -e /usr/sbin/sendmail -oi -f ${sender} ${recipient}
```
Ne pas oublier de démarrer spamassassin ainsi que de redémarrer Postfix : 
```
service spamassassins start
service postfix stop 
service postfix start
```


Pour plus d'informations concernant **`SpamAssassin`** : [https://www.pycolore.fr/debian/serveur-mail/spamassassin.html](https://www.pycolore.fr/debian/serveur-mail/spamassassin.html).

### Le phishing :   

L’hameçonnage ou 'phishing' est une technique utilisée par des fraudeurs pour obtenir des renseignements personnels dans le but de perpétrer une usurpation d'identité.

**Solutions :**
  * Lorsqu'un mail semble douteux, ne pas cliquez sur les pièces jointes qu'il contient.
  * Vérifier que le site web en question est sécurisé ( « https » ).
  * Ne pas communiquer des informations personnelles par mail.
  * ...


### Sources : 
- https://blog.microlinux.fr/postfix-dovecot-ssl-centos-7/
- https://www.hostinger.fr/tutoriels/mail-pop3-smtp-imap
- https://trustpair.fr/blog/spoofing-attention-aux-usurpations-adresses-mail/
- https://www.google.com/searchq=PGP&rlz=1C1NDCM_frBE864BE864&oq=PGP&aqs=chrome..69i57j0i512l3j46i512j0i67j0i512l3j46i175i199i512.1253j0j7&sourceid=chrome&ie=UTF-8
- https://fr.wikipedia.org/wiki/Hame%C3%A7onnage
- https://www.economie.gouv.fr/particuliers/phishing-hameconnage-filoutage#

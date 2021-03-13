
# Besoins techniques
Chaque employé doit posséder une adresse mail suivant le format _nom.prenom@woodytoys.be_.
L'entreprise doit elle posséder 2 adresses génériques à savoir:
* contact@woodytoys.be -> redirigé chez la secrétaire
* b2b@woodytoys.be -> redirigé chez les commerciaux

Les employés doivent pouvoir consulter leur courrier électronique ( service de stockage mail ) et en envoyer depuis un client mail classique donc hors web.
Ils doivent également pouvoir utiliser leurs mail lors d'un déplacement hors usine.

# Identification et comparaison des solutions possibles
## Descriptif des solutions possibles
* A. Solution PostFix : fondé par Google
* B. Solution Exim : fondé par l'université de Cambridge
* C. Solution SendMail : service le plus ancien
* D. Solution Dovecot : service développé plus récemment
## Comparatif (non finalisé)
|   | Solution  | Prix par an  | Taille | Backup  | Autre |
|---|---|---|---|---| --- |
| A  | PostFix  |  Gratuit & Opensource | 4,4MB | Backup MX  |    |
|  B |  Exim |  Gratuit & Opensource |   | 1,8MB |    |
|   C|  Sendmail | Gratuit & Opensource  | 2,1 MB|   |	   |
|   D|  Dovecot| Gratuit & Opensource  | 2,1 MB|   |	   |
			
## Choix, descriptif précis et justification de la solution
Suite à l'analyse, nous préconisons la solution du NAS parce que <argument 1> et <argument 2>. Le modèle XX avec des disques durs YY paraît particulièrement adapté au client parce que <argument 3> et <argument 4>. Le NAS possède en plus un serveur web permettant de consulter les photos depuis l'extérieur du réseau domestique du client. (etc.)

## Eléments de configuration
Pour installer la solution, voici les étapes qu'il faudra suivre :

- [ ] Installer les disques durs dans les slots prévus.
- [ ]  Connecter le NAS au réseau local et le démarrer. Y accéder depuis le navigateur d'un autre poste via l'adresse xx.xx.xx.xx, et suivre la procédure d'installation.
- [ ]  Sur le PC du client, installer le logiciel ZZZZ pour permettre l'intégration du NAS à l'explorateur de fichiers
- [ ]  ...
- [ ]  ...
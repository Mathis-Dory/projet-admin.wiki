Dans le cadre de ce projet nous avons choisi NGINX. C'est un serveur web open-source mais il est également utilisé comme reverse proxy, cache proxy et load balancer. 
> Ses avantages
+ Faible utilisation de la mémoire
+ Comprend un large éventail en terme de documentation
+ Vitesse de traitement rapide
+ Grande prise en charge de connexions simultanées
+ ...

_Sources : [https://kinsta.com/fr/base-de-connaissances/qu-est-ce-que-nginx/](https://kinsta.com/fr/base-de-connaissances/qu-est-ce-que-nginx/)_

_Documentation sur NGINX : [http://nginx.org/en/docs/](http://nginx.org/en/docs/)_

_Documentation sur la sécurité : [http://nginx.org/en/security_advisories.html](http://nginx.org/en/security_advisories.html)_

## Étapes de la configuration du service WEB
La configuration du service WEB comprend l'implémentation de deux pages web (ne tenant pas compte des pages d'erreurs 40x et 50x)
+ Le site statique sert de site vitrine pour les clients : [https://www.l1-2.ephec-ti.be/](https://www.l1-2.ephec-ti.be/) : 
![site_statique.png](https://github.com/Mathis-Dory/projet-admin/blob/main/WEB/site_statique.png)

+ Le site de vente en ligne réservés aux revendeurs (B2B) : [https://b2b.l1-2.ephec-ti.be/](https://b2b.l1-2.ephec-ti.be/)
![site_b2b.png](https://github.com/Mathis-Dory/projet-admin/blob/main/WEB/site_b2b.png)

### Configurations

1. Cette directive va créer une image nginx sur base du Dockerfile ([ url ](https://github.com/Mathis-Dory/projet-admin/blob/main/WEB/Dockerfile))    
`docker build -t nginx .`   
2. La commande docker run crée un container docker à partir d'une image donnée, dans ce cas ci l'image 'nginx' et va le démarrer   
`docker run --name nginx -p 80:80 -p 443:443 -d nginx (local)`  
2. Ceci est la version de la commande pour le vps   
`docker run --name nginx -p 80:80 -p 443:443 -d mathisdory/projet-admin-2:nginx (vps)`   
3. Permet de créer un tag qui sera push et accessible par tous les membres du groupe sur Docker Hub  
`docker tag nginx mathisdory/projet-admin-2:nginx`  



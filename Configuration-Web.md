# Etat de fonctionnement
## semaine 18/04:
- [X] : création du service web contenant le site vitrine en local. 
- [X] : création du fichier Dockerfile


## semaine 25/04:
déploiement du service sur le vps. Le VPS supposé héberger le service rencontre des problèmes, afin de contourner le problème nous nous sommes servis d'un autre vps à disposition.
- [X] : site vitrine mis en ligne et accessible à tous

## semaine 02/05:
création et configuration du service web B2B en local.
- [X] : création d'un fichier docker-compose.yml
- [X] : NginX
- [X] : php
- [X] : mysql


## semaine 16/05:
déploiement du service web B2B sur vps, pour contourner les problèmes que nous rencontrons avec certains de nos vps le service a été déployé sur le vps de charles
- [X] : site b2b en ligne et accesible a tous

## semaine 23/05:
configuration du fichier php et de la base de données afin d'afficher correctement les données sur le site. la page php ne communique pas comme elle devrait avec la base de données une fois mise en ligne. 

## semaine 30/05:
- [X] : configuration terminée le service b2b est mis en ligne et affiche correctement les données.




# Fonctionne : 

Le service web hébergeant le site vitrine fonctionne correctement et est accessible à tous

Le service web hébergeant le site b2b fonctionne lui aussi correctement, il est accessible à tous via l'adresse: http://176.96.231.191/

# Ne fonctionne pas : 

les sites ne sont que des versions maquettes afin de tester les configuration réseau effectuées. Par conséquent ils ne sont pas représentatifs de l'entreprise. Le site vitrine est donc un exemple de site hébergé de la même manière que le serait le site de l'entreprise. 
Le site b2b lui est une page contenant le minimum de code pour communiquer et afficher les données de la base de donnée de l'entreprise.

Nous avons rencontrés des problèmes avec certains de nos vps ce qui nous a contraints à changer la répartition de certain services pour s'assurer que ceux ci soient fonctionnels. 


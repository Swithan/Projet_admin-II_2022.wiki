# Besoins techniques

- L'entreprise désire avoir un portail présentant ses produits. C'est une vitrine statique développé en HTML et CSS exclusivement. (www.woodytoys.be)
- Un site de vente en ligne dédié au revendeurs devra également être disponible. Ce dernier est développé en PHP et nécessite un accès vers une base de données MySql. 

# Solutions

- Apache
- Nginx
- Caddy-server
- Lighttpd

Cette liste est non exhaustive, mais reprends les solutions les plus utilisées et documentées.

## Description des solutions

### Apache

Apache est le serveur le plus répandu depuis plusieurs années. Ses principaux avantages sont:

- Multi-plateforme
- Modulable
- Facilité de configuration

### Nginx

Nginx est une solution plus récente qui est devenue populaire grâce à sa solution de gestion de plus de 10.000 connections simultanées. Il est depuis très régulièrement utilisé. Avantages: 

- Rapidité (surtout pour le contenu statique)
- Leger
- Sécurité
- Peut servir de Reverse Proxy

### Caddy-server

En tant que serveur web open-source, Caddy semble une solution intéressante. En voici quelques avantages:

- Sécurité : HTTPS automatique
- Rapidité (équivalent aux meilleurs)
- Facilité de configuration (JSON)

Un grand désavantage est que Caddy est largement moins répandu que Apache ou Nginx, ce qui signifie que les ressources d'information et d'aides sont limitées. 

### Lighttpd

Une des solutions les plus légères du marché, Lighttpd possède également des avantages: 

- Légèreté 
- Rapidité (comparable aux meilleurs)

Lighttpd est, tout comme Caddy moins populaire, ce qui rends sa configuration plus difficile. 

## Comparatif

| | Rapidité | Sécurité | Communauté | Facilité | Légèreté | Autre |
| --- |:---:|:---:|:---:|:---:|:---:|:---:|
|  Apache  | ✅ | ➕/➖ | ✅ | ✅ | ➖ | Modulable |
|   Nginx  | ✅ | ✅ | ✅ | ✅ | ✅ | Reverse Proxy |
|   Caddy  | ✅ | ✅ | ➖➖ | ➖ | ➖ | / |
| Lighttpd | ✅ | ➖ | ➖➖ | ➖ | ✅ | / |

## Choix et justification

En conclusion, Apache et Nginx sont les 2 solutions qui sortent du lot. Elles sont toutes deux très utilisées et donc documentées.  Nous avons finalement décidés d'utiliser Nginx pour répondre au besoins. La principale raison est l'aspect sécurité qui est plus poussé avec Nginx. En plus de cela, Nginx est plus léger et plus rapide lorsqu'il faut répondre à une grande quantité de requêtes. 

Schéma et justification : [Schéma réseau](https://github.com/Swithan/Projet_admin-II_2022/wiki/Sch%C3%A9ma-r%C3%A9seau#web-public)

## Eléments de configuration

Pour le site vitrine : 

- [ ] Créer les fichiers de configuration Nginx
- [ ] Créer les fichiers du site web
- [ ] Créer le fichier de configuration Docker
- [ ] Déployer le site web sur le serveur adéquat 

Pour le site B2B:

- [ ] Créer les fichiers de configuration Nginx
- [ ] Créer les fichiers du site web
- [ ] Créer le fichier de configuration Docker pour Nginx
- [ ] Déployer le site web sur le serveur adéquat 


- [ ] Créer les fichiers de configuration MySQL
- [ ] Créer le fichier de configuration Docker pour MySQL
- [ ] Déployer la base de données sur le serveur adéquat

### Sources
- https://geekflare.com/fr/open-source-web-servers/
- https://serverguy.com/comparison/apache-vs-nginx/
- https://www.freelancinggig.com/blog/2017/05/25/lighttpd-vs-nginx-need-know/
- https://blog.logrocket.com/comparing-best-web-servers-caddy-apache-nginx/
# Besoins

## Besoins fonctionnels

- L'entreprise désire avoir un portail présentant ses produits. C'est une vitrine statique développé en HTML et CSS exclusivement. (www.woodytoys.be)
- Un site de vente en ligne dédié au revendeurs devra également être disponible. Ce dernier est développé en PHP et nécessite un accès vers une base de données MySql. 

## _Besoins techniques_

_Pour répondre aux besoins fonctionnels, 2 serveurs web sont nécessaires. Le premier servira a rendre le site vitrine accessible. Le second devra être lié à une base de données afin d'afficher du contenu dynamique. Chacun de ces services devra également être disponible au travers d'une délégation DNS. Un record adéquat devra donc également être ajouté au services DNS externe et interne._
# Solutions

- Apache
- Nginx
- Caddy-server
- Lighttpd

Cette liste est non exhaustive, mais reprends les solutions les plus utilisées et documentées.

## Description des solutions

### Apache

Apache est le serveur le plus répandu depuis plusieurs années. Ses principaux avantages sont:

- Multi-plateforme : _Accessible sous Linux, Windows et MacOS_ [1] 
- Modulable : _Apache possède une multitude de modules qui peuvent être activés ou non en fonction des besoins_ [1] [2] [4]
- Facilité de configuration : _La configuration principale est effectuée dans 1 seul fichier_ [4]

### Nginx

Nginx est une solution plus récente qui est devenue populaire grâce à sa solution de gestion de plus de 10.000 connections simultanées. Il est depuis très régulièrement utilisé. Avantages: 

- Rapidité : _Nginx gère les requêtes de façon asynchrone qui permet de plus efficacement gérer la charge_ [1] [6] [7]
- Leger : _La base de Nginx est légère. Il est cependant possible d'ajouter des plugins tiers._ [2] 
- Sécurité : _Nginx propose une liste de conseils de sécurité. Par rapport a Apache : Code source plus petit qui signifie moins de failles potentielles_ [5] [2]
- Peut servir de Reverse Proxy [1] [2]

### Caddy-server

En tant que serveur web open-source, Caddy semble une solution intéressante. En voici quelques avantages:

- Sécurité : Permet la mise en place de HTTPS automatique [1] [4]
- Rapidité : Vitesse de rendu équivalente aux meilleures solutions du marché [4] [6]
- Facilité de configuration : Configuration de fichiers JSON [4]

Un grand désavantage est que Caddy est largement moins répandu que Apache ou Nginx, ce qui signifie que les ressources d'information et d'aides sont limitées. Caddy est également plus efficace avec les paramètres par défaut, ce qui ne convient pas forcément aux besoins. [1]

### Lighttpd

Une des solutions les plus légères du marché, Lighttpd possède également des avantages: 

- Légèreté : _Lighttpd a été conçu pour optimiser la charge processeur et utiliser une quantité très faible de mémoire RAM_ [1] [3] [7]
- Rapidité : _Vitesse de rendu équivalente aux meilleures solutions du marché_ [3] [7]

Lighttpd est, tout comme Caddy moins populaire, ce qui rends sa configuration plus difficile. Il est également mono-thread, ce qui limite ses performances sur des machines multi-core. [1] [3]

## Comparatif

| | Rapidité | Sécurité | Communauté | Facilité de mise en place | Légèreté | Autre |
| --- |:---:|:---:|:---:|:---:|:---:|:---:|
|  Apache  | ✅ | ➕/➖ | ✅ | ➕/➖ | ➖ | Modulable |
|   Nginx  | ✅ | ✅ | ✅ | ➕/➖ | ✅ | Reverse Proxy |
|   Caddy  | ✅ | ✅ | ➖➖ | ➖ | ➖ | / |
| Lighttpd | ✅ | ➖ | ➖➖ | ➖ | ✅ | / |

## Choix et justification

_En conclusion, Apache et Nginx sont les 2 solutions qui sortent du lot. Elles sont toutes deux très utilisées et donc documentées.  Nous avons finalement décidés d'utiliser Nginx pour répondre au besoins. La principale raison est l'aspect sécurité qui est plus poussé avec Nginx. Beaucoup de ressources y sont disponibles que ce soit des guides ou des modules supplémentaires. Nginx est également plus léger et nécessite moins de mémoire RAM. Il est aussi plus rapide, surtout lorsqu'il faut répondre à une grande quantité de requêtes. Dernièrement, pouvoir utiliser le Reverse Proxy proposé par Nginx peut s'avérer un plus pour l'entreprise._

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

[1] : Ankush, Geekflare, "7 serveurs Web Open Source pour les petits et grands sites", 29 janvier 2022, https://geekflare.com/fr/open-source-web-servers/, Consulté le 8 avril 2022

[2] : Kavya Bali, Serverguy, "Apache Vs NGINX – Which Is The Best Web Server for You?", 5 janvier 2021, https://serverguy.com/comparison/apache-vs-nginx/, Consulté le 8 avril 2022

[3] : Kitty Gupta, FreelancingGig, "LIGHTTPD VS NGINX: WHAT YOU NEED TO KNOW", 25 mai 2017, https://www.freelancinggig.com/blog/2017/05/25/lighttpd-vs-nginx-need-know/, Consulté le 8 avril 2022

[4] : Ayooluwa Isaiah, LogRocket, 5 octobre 2021, "Comparing the best web servers: Caddy, Apache, and Nginx", https://blog.logrocket.com/comparing-best-web-servers-caddy-apache-nginx/, Consulté le 8 avril 2022

[5] : Documentation officielle Nginx, https://docs.nginx.com/nginx/admin-guide/security-controls/, Consulté le 22 avril 2022

[6] : Ferdinand Mütsch, Hackernoon, "Caddy — a modern web server (vs. nginx)", 9 janvier 2017, https://hackernoon.com/caddy-a-modern-web-server-vs-nginx-e9e4abc443e, Consulté le 22 avril 2022

[7] : Liron, IWF1, "Apache Vs Nginx Vs Lighttpd: Comparing Performance, Resource Usage And Features", 24 novembre 2017, https://iwf1.com/apache-vs-nginx-vs-lighttpd-comparing-performance-resource-usage-and-features/2, Consulté le 22 avril 2022

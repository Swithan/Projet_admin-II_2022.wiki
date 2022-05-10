# Modélisation du réseau

Nous avons choisi de répartir l'implémentation des services sur 3 VPS:
- VPS Arnaud: service mail et service web
- VPS Nathan: service VoIP et base de données mySQL
- VPS Charles: services internes et resolver DNS 

## avantages:
Répartir les différents services sur plusieurs VPS assure une meilleure sécurité. ainsi le prototype est moins exposé aux pannes ou aux attaques DNS car le DNS interne n'est pas sur le même VPS que le serveur DNS externe. Cette architecture permet de limiter les risques de pannes généralisées des services du réseau.

## inconvénients: 
Cette architecture implique plus de maintenance du fait que le réseau repose sur plusieurs VPS. Il y a besoin de **firewall** entre les différents VPS afin de protéger le trafic. Ce choix génère un coût plus élevé que car il y a trois VPS au lieu d'un. 

# Subnets:

## Zone intranet ( 172.17.0.0/28)

172.17.0.1 : DB

172.17.0.2 : Resolveur

172.17.0.3 : SOA Interne

172.17.0.4 : FTP

## Zone DMZ ( 172.17.0.16/28)

172.17.0.17 : SOA Externe

172.17.0.18 : WEB B2B

172.17.0.19 : WEB WWW

172.17.0.20 : MAIL

172.17.0.21 : VOIP

# Schéma du prototype

![admin projet](https://user-images.githubusercontent.com/65119804/159514690-33fd6b8b-0338-45c2-ad5a-87b727ffe677.png)


## explications du schéma:

le schéma présente 2 zones, la zone **intranet** et la zone **DMZ**. 

### la Zone Intranet: cette zone ne dispose que d'un seul VPS qui héberge: 

**VPS Charles**

- un container Docker contenant BIND9 le service SOA interne  (port: 53)
- un container Docker contenant BIND9 le resolver
- un container Docker contenant Apache   (port: 53)
- un container Docker contenant les services internes

### la Zone DMZ: cette zone dispose des deux autres VPS qui héberge respectivement: 

**VPS Nathan**

- un container Docker contenant Asterisk pour le service VoIP.  (port: 5060)
- un container Docker contenant MySQL pour le base de données.  (port: 3306)
- un container Docker contenant Nginx pour héberger le site B2B lié à la base de données MySQL  (port: 80/443)

**VPS Arnaud**

- un container Docker contenant Pop/Imap   (port: 587)
- un container Docker contenant SMTP pour le service mail.  (port: 25)
- un container Docker contenant Nginx pour héberger le site vitrine de l'entreprise.  (port: 80/443)
- un container Docker contenant Bind9 pour le service SOA externe.   (port: 53)

# Limites du prototype

Le prototype présenté ici représente le résultat de notre travail dans le cadre du projet d'Admin II. Nous avons donc établi un prototype avec les moyens dont nous disposions afin de répondre au mieux au cahier des charges du client. Bien que ce prototype soit fonctionnel il n'est cependant pas directement transposable dans le réseau réel de l'entreprise sans quelques modifications dans son architecture.

Les postes simulés seront remplacés par des machines réelles, entrainant potentiellement des problèmes d'incompatibilités matérielles ou logicielles dans l'installation. De plus si l'entreprise n'utilise pas Docker chaque container devra être remplacé par une machine réelle, ce qui engendrera des coûts supplémentaires.  

# Lexique

**firewall**: "Traduit en français par le terme de pare-feu, un firewall désigne dans le monde informatique un logiciel ou un matériel dont la principale fonction est d'assurer la sécurité d'un réseau. Dit autrement, le firewall se présente comme une barrière de sécurité ou un mur empêchant certaines informations de sortir d'un réseau informatique. Côté fonctionnement, le firewall contrôle et filtre le trafic d'informations entre différentes zones (Internet et un réseau interne), grâce à différents critères de filtrage comme l'adresse IP d'origine ou de destination, la taille des données, etc." [1]

# source

[1] "Firewall : définition, traduction et acteurs"

   auteur: la rédaction du journal du net

   dernière date de mise à jour: 09/01/19 09:01

   url: https://www.journaldunet.fr/web-tech/dictionnaire-du-webmastering/1203449-firewall-definition-traduction-et-acteurs/#:~:text=Traduit%20en%20fran%C3%A7ais%20par%20le,la%20s%C3%A9curit%C3%A9%20d'un%20r%C3%A9seau.



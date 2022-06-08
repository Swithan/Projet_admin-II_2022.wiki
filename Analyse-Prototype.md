# Modélisation du réseau

Nous avons choisi de répartir l'implémentation des services sur 3 VPS:
- VPS Arnaud: service mail et service web
- VPS Nathan: service VoIP et base de données mySQL
- VPS Charles: services internes et resolver DNS 

Nous avons opté pour cette répartition afin d'utiliser tous les VPS que nous avons à disposition (3 VPS). Un VPS sera consacré à la zone intranet et les deux autres à la zone DMZ. Nous avons choisi cette répartition car dans le cadre du projet d'adminII nous avons un VPS chacun a disposition, de plus nous devons nous plier aux contraintes de répartition des tâches dans le but de valider suffisamment de compétences nécessaires. C'est pourquoi nous avons choisi de répartir de cette manière les différents services, ainsi la répartition des tâches est équitable, de plus le fait de disposer de plusieurs VPS va permettre de soulager leurs charges de travail ainsi les performances seront plus fiables que si tous les services reposaient sur un seul VPS. 

 


## inconvénients: 

Il y a besoin de **firewall** entre les différents VPS afin de protéger le trafic. 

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
![admin projet (2)](https://user-images.githubusercontent.com/65119804/167860003-76237cd7-722e-47a4-b4cc-4d136ab78d49.png)



## explications du schéma:

le schéma présente 2 zones, la zone **intranet** et la zone **DMZ**. 

### la Zone Intranet: cette zone ne dispose que d'un seul VPS qui héberge: 

**VPS Charles**

- un container Docker contenant BIND9 le service SOA interne  (port: 53 --> udp/tcp) 
- un container Docker contenant BIND9 le resolver (port 53 --> udp/tcp)
- un container Docker contenant Apache   (port: 53 --> udp/tcp)
- un container Docker contenant les services internes (port 389 --> udp/tcp)

### la Zone DMZ: cette zone dispose des deux autres VPS qui héberge respectivement: 

**VPS Nathan**

- un container Docker contenant Asterisk pour le service VoIP.  (port: 5060 --> udp)
- un container Docker contenant MySQL pour le base de données.  (port: 3306 --> tcp)
- un container Docker contenant Nginx pour héberger le site B2B lié à la base de données MySQL  (port: 80/443 --> udp/tcp)

**VPS Arnaud**

- un container Docker contenant Pop/Imap   (port: 587 --> tcp)
- un container Docker contenant SMTP pour le service mail.  (port: 25 --> tcp)
- un container Docker contenant Nginx pour héberger le site vitrine de l'entreprise.  (port: 80/443 --> udp/tcp)
- un container Docker contenant Bind9 pour le service SOA externe.   (port: 53 --> udp/tcp)

# Limites du prototype

Le prototype présenté ici représente le résultat de notre travail dans le cadre du projet d'Admin II. Nous avons donc établi un prototype avec les moyens dont nous disposions afin de répondre au mieux au cahier des charges du client. Bien que ce prototype soit fonctionnel il n'est cependant pas directement transposable dans le réseau réel de l'entreprise sans quelques modifications dans son architecture.

Les postes du personnel sont simulé dans le prototype, il y aura probablement plus de postes à prévoir pour chaque zone par rapport au prototype donc des modifications dans la répartition des adresses IP à prévoir. Docker permet aussi d'éviter les incompatibilités logicielles, si le réseau de l'entreprise ne travail pas sur Linux des incompatibilités pourraient se révéler avec des logiciels lors de la mise en place sur les machines.
Il sera préférable d'utiliser des serveurs réels plutôt que des VPS lors de la mise en place définitive dans le réseau réel de l'entreprise, pour des raisons de sécurité et de performances évidentes. 
Les services web hébergent ici des sites maquettes afin de s'assurer du bon fonctionnement de toute la configuration du réseau. Ils ne sont donc pas du tout représentatifs des sites web de l'entreprise et ne peuvent être transposés dans leur état actuel.
Tout comme la base de données de l'entreprise devra remplacer celle du prototype les sites web aussi devront être remplacés par ceux de client.  

# Lexique

**firewall**: "Traduit en français par le terme de pare-feu, un firewall désigne dans le monde informatique un logiciel ou un matériel dont la principale fonction est d'assurer la sécurité d'un réseau. Dit autrement, le firewall se présente comme une barrière de sécurité ou un mur empêchant certaines informations de sortir d'un réseau informatique. Côté fonctionnement, le firewall contrôle et filtre le trafic d'informations entre différentes zones (Internet et un réseau interne), grâce à différents critères de filtrage comme l'adresse IP d'origine ou de destination, la taille des données, etc." [1]

# source

[1] "Firewall : définition, traduction et acteurs"

   auteur: la rédaction du journal du net

   dernière date de mise à jour: 09/01/19 09:01

   url: https://www.journaldunet.fr/web-tech/dictionnaire-du-webmastering/1203449-firewall-definition-traduction-et-acteurs/#:~:text=Traduit%20en%20fran%C3%A7ais%20par%20le,la%20s%C3%A9curit%C3%A9%20d'un%20r%C3%A9seau.



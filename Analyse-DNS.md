# Besoins fonctionnels

Le client, l’entreprise WoodyToys, a besoin d'un nom de domaine afin que les clients puissent accéder au site web via l'adresse http://www.woodytoys.be/


# Besoins techniques

Le projet nécessite pour cela d'un serveur DNS (Domain Name Server) afin de fournir un nom de domaine accessible par les utilisateurs sur internet: 
- portail web public : www.woodytoys.be
- site de vente en ligne réservé aux revendeurs  : www.b2b.woodytoys.be

# Solutions

## Description des solutions

- BIND: est le serveur DNS le plus utilisé sur Internet (79 % des serveurs en 2008)[9], spécialement sur les systèmes de type UNIX et est devenu de facto un standard. IL est recommandé pour les métiers Direction & Management et est couramment utilisé par des PME et TPE.[1]
- PDNSD: est un serveur proxy DNS de mise en cache créé à l'origine par Thomas Moestl et actuellement géré par Paul Rombouts. pdnsd est configurable par un fichier de configuration ou en utilisant le programme pdns-ctl fourni avec le paquet.[2]
- DJBDNS: La suite logicielle djbdns est une implémentation du protocole DNS faite par Daniel J. Bernstein à la suite de sa frustration envers les failles de sécurité de BIND. D'après une analyse faite en 2004, tinydns (la partie serveur), est le second servant le plus de domaines, bien que troisième concernant son utilisation.Le 28 décembre 2007, Bernstein verse le code de djbdns dans le domaine public afin de ne pas entrer en conflit avec les licences libres. Cela a ainsi permis l'apparition de forks, dont l'un des plus notable est dbndns, du projet debian.[3]



## Comparatif [6][7]

|   DNS   | mode autoritaire | récursivité | cache | DNSSEC | IPV6 | software gratuit | interface |
|---------|------------------|-------------|-------|--------|------|------------------|-----------|
| BIND    |    oui           |     oui     |  oui  |  oui   |oui   |oui               |Ligne de commande sur internet|
| PDNSD   | capacité limitée |     oui     |  oui  |  non   |oui   |oui               |Ligne de commande et pdnsd-ctl programme|
| DJBDNS  |    oui           |     oui     |  oui  |prise en charge incomplète|prise en charge incomplète| oui |Ligne de commande et internet|

#### lexique
mode autoritaire: un serveur est appelé autoritaire car il sauvegarde des informations sécurisées qui concernent une zone particulière de l’espace de noms de domaine dans sa base de données DNS. [4]

récursivité: Une recherche DNS récursive est l'endroit où un serveur DNS communique avec plusieurs autres serveurs DNS pour rechercher une adresse IP et la renvoyer au client. Cette recherche est différente d'une requête DNS itérative, où le client communique directement avec chaque serveur DNS impliqué dans la recherche. [5]

DNSSEC: Domain Name System Security Extensions

## Choix et justification

Nous avons opté pour BIND car il convient à nos besoins, il est open source donc gratuit, c'est le plus répandu (70% environ des dns sur le web en 2005 [8] et 79% en 2008 [9]), il est très stable et a une énorme communauté ce qui en fait un des mieux documenté. il est sécurisé grâce à sa prise en charge du DNSSEC qui permet de fournir au client DNS une identification cryptée. Il peut jouer le rôle de serveur autoritaire mais également de résolveur. 
Le patch GeoDNS permet d'envoyer des réponses DNS différentes selon l'adresse IP à l'origine de la requête.[10]

## Eléments de configuration

### installation de bind9:

- [ ] # yum install –y bind*

- [ ] configuration : https://www.it-connect.fr/chapitres/dns-installer-un-serveur-bind-sous-linux/

# Bibliographie

- [1] https://fr.wikipedia.org/wiki/BIND
- [2] https://dbpedia.org/page/Pdnsd
- [3] https://fr.wikipedia.org/wiki/Djbdns
- [4] https://www.ionos.fr/digitalguide/serveur/know-how/resolution-de-noms-quest-ce-quun-serveur--dns/#:~:text=Serveur%20DNS%20autoritaire%20%3A%20un%20serveur,un%20serveur%20autoritaire%20au%20minimum.
- [5] https://www.cloudflare.com/fr-fr/learning/dns/what-is-recursive-dns/
- [6] https://computingforgeeks.com/bind-vs-dnsmasq-vs-powerdns-vs-unbound/
- [7] http://linuxmafia.com/faq/Network_Other/dns-servers.html
- [8] http://mydns.bboy.net./survey/
- [9] https://books.google.fr/books?id=0yOzQrMYLJQC&pg=PA73&dq=%22slightly+over+79+percent+of+DNS+servers+use+BIND%22#v=onepage&q=%22slightly%20over%2079%20percent%20of%20DNS%20servers%20use%20BIND%22&f=false
- [10] https://fr.wikipedia.org/wiki/BIND#cite_note-Geocasting-18

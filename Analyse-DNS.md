# Besoins fonctionnels

Le client, l’entreprise WoodyToys, a besoin d'un nom de domaine afin que les clients puissent accéder au site web via l'adresse http://www.woodytoys.be/


# Besoins techniques

Le projet nécessite pour cela d'un serveur DNS (Domain Name Server) afin de fournir un nom de domaine accessible par les utilisateurs sur internet: 
- portail web public : www.woodytoys.be
- site de vente en ligne réservé aux revendeurs  : www.b2b.woodytoys.be

Le Domain Name System ou DNS est un serveur qui assure la traduction des adresses saisies par l’internaute en adresse IP compréhensible par les réseaux et ordinateurs. Existant en plusieurs types, il est indispensable dans la recherche de données sur internet.

### Le serveur DNS récursif ou résolveur: 
Le serveur DNS récursif permet de trouver une correspondance entre le nom de domaine saisi par l’internaute et l’adresse IP correspondante. Ce DNS est l’intermédiaire de navigation le plus fréquemment utilisé lors des recherches.

### Le serveur de nom de racine:
Le serveur de nom de racine sert à rediriger vers les serveurs correspondants au domaine de premier niveau du nom de domaine recherché. Pour faire simple, le serveur de nom de racine reçoit la requête du serveur récursif, puis l’envoie au serveur des noms TLD en fonction de l’extension. Il existe 13 serveurs de nom de racine et plusieurs copies. Deux de ces serveurs sont basés en Europe, un au Japon et le reste aux États-Unis. Ils sont gérés par des organisations comme NASA, RIPPE ICC, etc.

### Serveur de nom TLD: 
Le serveur de nom TLD ou serveur intermédiaire est celui qui prend le relais après les deux précédemment cités. Le serveur TLD conserve toutes les adresses IP qui partagent la même extension. Avec la participation des serveurs précédents, il pointe la requête de l’utilisateur vers le serveur faisant autorité.

### Le serveur DNS faisant autorité: 
Le serveur faisant autorité est celui qui donne l’information exacte recherchée par l’utilisateur qui a saisi un nom de domaine. C’est en effet ce serveur DNS qui stocke les données qui sont par la suite récupérées par le protocole DNS. Le serveur DNS faisant autorité constitue la dernière étape du long parcours que suit la requête avant la livraison de l’information à l’internaute ayant formulé ladite requête. [14]





Le projet nécessite un serveur SOA. L'enregistrement DNS « start of authority » (SOA) stocke des informations importantes sur un domaine ou une zone telles que l'adresse e-mail de l'administrateur, la date de la dernière mise à jour du domaine et le temps que le serveur doit attendre entre les rafraîchissements.
Toutes les zones DNS ont besoin d'un enregistrement SOA afin de se conformer aux normes IETF. Les enregistrements SOA sont également importants pour les transferts de zones. [16]




# Solutions

## Description des solutions

- **BIND**: est le serveur DNS le plus utilisé sur Internet (79 % des serveurs en 2008)[9], spécialement sur les systèmes de type UNIX et est devenu de facto un standard. IL est recommandé pour les métiers Direction & Management et est couramment utilisé par des PME et TPE.[1]

- **PDNSD**: est un serveur proxy DNS de mise en cache créé à l'origine par Thomas Moestl et actuellement géré par Paul Rombouts. pdnsd est configurable par un fichier de configuration ou en utilisant le programme pdns-ctl fourni avec le paquet.[2]

- **DJBDNS**: La suite logicielle djbdns est une implémentation du protocole DNS faite par Daniel J. Bernstein à la suite de sa frustration envers les failles de sécurité de BIND. D'après une analyse faite en 2004, tinydns (la partie serveur), est le second servant le plus de domaines, bien que troisième concernant son utilisation.Le 28 décembre 2007, Bernstein verse le code de djbdns dans le domaine public afin de ne pas entrer en conflit avec les licences libres. Cela a ainsi permis l'apparition de forks, dont l'un des plus notable est dbndns, du projet debian.[3]

- **Google Public DNS**: entièrement gratuit et très rapide, il est l'un des serveurs les plus connus car il est géré par Google une des plus grosses entreprises au monde. En revanche les protections de la vie privée ne sont pas aussi bonnes que celles d’autres services.  Il enregistre deux séries de journaux d’informations sur l’utilisateur. Ses journaux permanents ne contiennent aucune information permettant d’identifier personnellement l’utilisateur ou de connaître son adresse IP. Pendant les deux premières semaines, il conserve les données avec les détails de localisation se limitant à la ville. Après deux semaines, il enregistre de façon permanente un petit échantillon aléatoire de ces données et supprime le reste. Google Public DNS s’adresse plutôt aux utilisateurs avancés qu’au grand public. [11]
- **OpenDNS**: OpenDNS est l’un des services DNS les plus anciens, ayant été mis en ligne à partir de 2005 et appartient à présent à Cisco. Ce service est rapide et inclut le blocage des sites de phishing, ainsi que le filtrage optionnel du contenu pour adulte. Il propose des offres gratuites et payantes. Tout comme avec Google Public DNS, ses protections de la vie privée sont amoindries par le fait qu’il enregistre vos requêtes DNS et les adresses IP des appareils que vous utilisez.[12]

- **Cloudflare DNS**: Il est un des services DNS les plus récents mais qui est rapidement devenu l’un des plus populaires. L’accent est mis ici sur les éléments de base les plus importants : la vitesse et la confidentialité. Il ne vous protège pas des sites de phishing ou autres. Vous devrez vous procurer votre propre logiciel anti-malwares pour cela.[11]

- **DNSWatch**: DNSWatch est un plus petit fournisseur de DNS se concentrant sur la protection de la vie privée. Contrairement à la plupart des fournisseurs de DNS, il n’enregistre pas vos requêtes DNS. Cela signifie que le rapport de vos activités n’est pas utilisé à des fins commerciales, vendu à d’autres entreprises ou transmis à des agences d’espionnage. DNS.Watch enregistre cependant quelques données anonymes qui ne sont pas associées à des utilisateurs en particulier. Il utilise ces données pour les « statistiques et la recherche sur la sécurité. » De plus, DNS.Watch prend en charge le protocole DNSSEC. Au-delà de son accent sur la confidentialité, DNS.Watch est rapide et croit en la neutralité du DNS. Cela veut dire qu’il ne ralentit pas vos activités Internet et ne censurera pas vos requêtes DNS pour bloquer les sites qu’il n’aime pas. [11]



## Comparatif [6][7]

|   DNS   | mode autoritaire | récursivité | cache | DNSSEC | IPV6 | software gratuit | interface |
|---------|------------------|-------------|-------|--------|------|------------------|-----------|
| BIND    |    oui           |     oui     |  oui  |  oui   |oui   |oui               |Ligne de commande sur internet|
| PDNSD   | capacité limitée |     oui     |  oui  |  non   |oui   |oui               |Ligne de commande et pdnsd-ctl programme|
| DJBDNS  |    oui           |     oui     |  oui  |prise en charge incomplète|prise en charge incomplète| oui |Ligne de commande et internet|

#### lexique
**mode autoritaire**: un serveur est appelé autoritaire car il sauvegarde des informations sécurisées qui concernent une zone particulière de l’espace de noms de domaine dans sa base de données DNS. [4]

**récursivité**: Une recherche DNS récursive est l'endroit où un serveur DNS communique avec plusieurs autres serveurs DNS pour rechercher une adresse IP et la renvoyer au client. Cette recherche est différente d'une requête DNS itérative, où le client communique directement avec chaque serveur DNS impliqué dans la recherche. [5]

**DNSSEC**: Domain Name System Security Extensions

## Choix et justification

Nous avons opté pour **BIND** car contrairement à ses principaux concurrents, il peut jouer le rôle de serveur autoritaire mais également de résolveur. 

Il est sécurisé grâce à sa prise en charge complète du DNSSEC qui permet de fournir au client DNS une identification cryptée. Il propose des APIs afin de s’intégrer à d’autres applications informatiques. Ces intégrations permettent par exemple de se connecter à une base de données ce qui est essentiel car le site www.b2b.woodytoys.be dispose d'une base de données.

##BIND9## est donc compatible avec la plupart des systèmes d’informations d’entreprises ainsi qu’avec la plupart des systèmes d’exploitation (OS) comme Windows, Mac OS, et Linux car il est accessible depuis un navigateur web [13] 
Le patch GeoDNS permet d'envoyer des réponses DNS différentes selon l'adresse IP à l'origine de la requête.[10]

Voici la liste des principaux avantages:  [13]

– 1&1 Certificat SSL 

– Protection DDoS 

– Optimisation pour les moteurs de recherche 

– Réseaux sociaux 

– 1&1 WebStat 

– Gestion des réseaux sociaux 

– Moteur de recherche 

– Recherche avancée  

Il est open source donc gratuit, c'est le plus répandu (70% environ des dns sur le web en 2005 [8] et 79% en 2008 [9]). L'entreprise cliente ayant besoin d'un serveur SOA et d'une prise en charge DNSSEC (voir besoins techniques), des serveurs DNS comme ##PDNSD## ou ##DJDBNS## ne pourront donc pas répondre à ces exigences techniques. Toutes les caractéristiques de ##BIND## réunies, à savoir le mode autoritaire et la prise en charge DNSSEC, en font le choix le plus adapté et évident pour répondre aux besoins du client.

## Eléments de configuration

### installation de bind9:

- [ ] # yum install –y bind*

On dispose désormais d’un ensemble de fichiers de configuration que l’on va modifier au fur et à mesure :
- /etc/named.conf
- Répertoire /var/named
- Fichier de zones /etc/named.rfc1912.zones
- Fichier de clé /etc/named.root.key

### ajuster les options dans /etc/named.conf

Le fichier /etc/named.conf contient principalement les options de notre serveur DNS maître. 

On peut ensuite préciser que l’on souhaite utiliser le mode récursif lorsque des requêtes sont émises et autoriser les réseaux ou zones sur lesquelles on peut envoyer ces requêtes en cas de réponse vide

### Créer le fichiers de zones (/var/named)

On va maintenant créer les deux fichiers de zones : l’un pour la résolution standard et l’autre pour la résolution inverse


### Déclaration des zones:

Pour finir, on peut déclarer les zones à utiliser directement dans le fichier /etc/named.rfc1912.zones en l’éditant 



[15]

# Bibliographie

#

- [1] livre: The DECLINE and Fall of BIND 10

    date de publication: 2014 Mai 14
      
    auteur: Shane Kerr
      
    lien: https://ripe68.ripe.net/presentations/208-The_Decline_and_Fall_of_BIND_10.pdf

    consulté le 18 avril 2022

#

- [2] article de "DBpedia.com"

    date: 17 August 2020, à 17:06 (UTC)
      
    lien: https://dbpedia.org/page/Pdnsd

    consulté le 18 avril 2022

#

- [3] publication internet
      
    auteur: D. J. Bernstein

    date: 2005
      
    lien: http://cr.yp.to/djbdns/guarantee.html

    consulté le 18 avril 2022


#

- [4] article internet
      
    auteur: "ionos.fr"
      
    date: 18 Novembre 2016
      
    lien: https://www.ionos.fr/digitalguide/serveur/know-how/resolution-de-noms-quest-ce-quun-serveur--dns/#:~:text=Serveur%20DNS%20autoritaire%20%3A%20un%20serveur,un%20serveur%20autoritaire%20au%20minimum.

    consulté le 20 avril 2022

#

- [5] "Qu'est-ce que le DNS récursif ?"
      
    auteur: "cloudfare.com"
      
    date: 2022
     
    lien: https://www.cloudflare.com/fr-fr/learning/dns/what-is-recursive-dns/

    consulté le 20 avril 2022

#

- [6] "Bind vs dnsmasq vs PowerDNS vs Unbound"
      
    auteur: Kibet John
      
    date: 22 Septembre 2021
      
    lien: https://computingforgeeks.com/bind-vs-dnsmasq-vs-powerdns-vs-unbound/

    consulté le 25 avril 2022

#

- [7] livre: "DNS Server (and Related) Software for Unix"
      
    auteur: Rick Moen

    Date: Sat, 23 Nov 2002 14:51:17 
      
    lien: http://linuxmafia.com/faq/Network_Other/dns-servers.html

    consulté le 25 avril 2022

#

- [8] rapport: DNS server survey
      
    auteur: Don Moore
      
    date: 2004
      
    lien: http://mydns.bboy.net./survey/

    consulté le 26 avril 2022

#

- [9] livre: "Building a Server with FreeBSD 7: A Modular Approach" 
      
    auteur: Bryan J. Hong
      
    année: 2008
      
    lien : https://books.google.fr/books?id=0yOzQrMYLJQC&pg=PA73&dq=%22slightly+over+79+percent+of+DNS+servers+use+BIND%22#v=onepage&q=%22slightly%20over%2079%20percent%20of%20DNS%20servers%20use%20BIND%22&f=false

     consulté le 26 avril 2022

#

- [10] livre: Geocasting in Mobile Ad Hoc Networks: Location-Based Multicast Algorithms �
      
     auteur: Young-Bae Ko and Nitin H. Vaidya

     date: Mars 1998
      
     lien: http://courses.csail.mit.edu/6.885/spring06/papers/KoVaidya.pdf

     consulté le 26 avril 2022

#

- [11]  "Les Meilleurs Serveurs DNS en Termes de Vitesse et de Confidentialité en 2021"
      
     auteur: "ENZO"

     date: 12 JANVIER 2021
      
     lien: https://gtemps.com/meilleurs-serveurs-dns/

     consulté le 26 avril 2022

#

- [12] "Best DNS servers of 2022: Boost your internet speed with these free, public services"
       
     auteur: Mike Williams

     date: du 21 AVRIL 2022
       
     lien: https://www.techradar.com/news/best-dns-server

     consulté le 26 avril 2022

#

- [13] "BIND9 : Avis, Prix, Présentation et Alternatives"
      
     auteur: www.logiciels.pro
      
     lien: https://www.logiciels.pro/logiciel-saas/bind9/

     consulté le 26 avril 2022

#

- [14] "Quels Sont Les Différents Types De DNS ?"
      
     auteur: www.geekeries.fr

     date: JANVIER 31, 2022
      
     https://www.geekeries.fr/quels-sont-les-differents-types-de-dns/

     consulté le 26 avril 2022

#

- [15] "DNS : découverte du protocole et mise en oeuvre sous Linux"

     auteur: Philippe PIERRE

     date: 2022
      
     lien: https://www.it-connect.fr/chapitres/dns-installer-un-serveur-bind-sous-linux/

     consulté le 27 avril 2022

#

- [16] "Qu'est-ce qu'un enregistrement DNS SOA ?"

     auteur: Cloudflare, Inc

     date: 2022
      
     lien: https://www.cloudflare.com/fr-fr/learning/dns/dns-records/dns-soa-record/

     consulté le 02 MAI 2022
       
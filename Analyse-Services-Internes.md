# Besoins fonctionnels

- L'entreprise souhaite être autonome concernant sa résolution de noms
- L'entreprise souhaite que les postes des employés puissent accéder à internet ainsi qu'aux différents services interne et externe de manière sécurisé.
- L'entreprise souhaite que les employés puissent accéder de manière simple et sécurisée aux répertoires personnels et partagés de celle-ci.

# Besoins techniques

Pour répondre aux besoins fonctionnels cités au dessus, l'entreprise à besoin de : 

- Un serveur SOA INTERNE
- Un serveur Résolveur
- Une Gestion des postes Employers
- Un cloud interne

Afin de maintenir un bon niveau de sécurité ces services doivent être placés en Trusted Zone.

# Solutions

## SOA + Résolveur

### Description des solutions

1.  BIND9 : serveur DNS le plus utilisé sur Internet, spécialement conçu pour les systèmes de type UNIX ( Debian, ubuntu,... )
2.  Dnsmasq : serveur léger conçu pour fournir les services DNS, DHCP, Bootstrap Protocol et TFTP pour un petit réseau,
3.  CoreDNS : serveur DNS écrit en Go (Go est un langage de programmation open source qui facilite la création de logiciels simples , fiables et efficaces). Il peut être utilisé dans une multitude d'environnements en raison de sa flexibilité.
4.  OpenDNS : est un service gratuit de redirection DNS. Il se consulte via deux serveurs DNS récursifs accessibles sous des IP anycast ( technique de routage, qui dirige les données vers le serveur le plus proche )
5.  PowerDNS : serveur DNS permettant de gérer des noms de domaines dans une base de données PostgreSQL ou MySQL


### comparaison
| Solution    | Documentation | SOA                 | Résolveur DNS      | 
| ----------- |:-------------:| :------------------:|-------------------:|
| BIND9       |   ⭐️⭐️⭐️⭐️⭐️    |         ✅          |         ✅         |
| Dnsmasq     |   ⭐️⭐️⭐️       |         🅾️          |         ✅         |
| CoreDNS     |   ⭐️⭐️⭐️       |         🅾️          |         ✅         |
| OpenDNS     |   ⭐️⭐️⭐️       |         🅾️          |         ✅         |
| PowerDNS    |   ⭐️⭐️⭐️       |         🅾️          |         🅾️         |

### Choix, descriptif précis et justification de la solution

Le choix à été d'utiliser BIND9 comme serveur DNS car même si c'est le plus ancien il est le plus utilisé au monde, spécialement sur les systèmes de type UNIX et il possède une documentation et communauté importante, ce qui est utile pour une recherche d'informations rapide.

En plus d'est très flexible et stable, il peut être utilisé à la fois comme serveur faisant autorité et comme résolveur DNS.

Malgré ces points positif, il possède un point négatif : obligation de le redémarrer après une modification.

### Schéma d'implantation de la solution

[Schéma du protype](https://github.com/Swithan/Projet_admin-II_2022/wiki/Sch%C3%A9ma-r%C3%A9seau)



## Cloud interne
L'entreprise à besoin d'un serveur FTP, nous allons utiliser vsftpd.

## Comparatif
1. ### SOA + Résolveur
Une description et une comparaisons des autres solutions est disponible dans la section [Analyse du DNS ](https://github.com/Swithan/Projet_admin-II_2022/wiki/Analyse-DNS).

3. ### Base de Données
* MYSQL
rapide, simple d'utilisation, gratuit (bien que certaines licences soit payantes) et qui fait partie des logiciels de gestion de base de données les plus utilisés au monde.

* PostegreSQL
Système de gestion de base de données relationnelle et objet (SGBDRO), disponible selon les termes d'une licence de type BSD. Postgres inclut des fonctionnalités telles que l'héritage de table et la surcharge de fonctions.

* MariaDB
Fork open source communautaire de MySQL, conçu comme un remplacement de MySQL avec plus de fonctionnalités, de nouveaux moteurs de stockage de bonnes performances et open source.

4. ### Cloud interne
* VSFTPD
Il s'agit du serveur FTP le plus sécurisé et le plus rapide pour les systèmes de type UNIX. Il supporte IPv6 , TLS et FTPS.

## Schéma réseau
[L'implantation des différents services internes est représentée dans le schéma suivant](https://github.com/Swithan/Projet_admin-II_2022/wiki/Sch%C3%A9ma-r%C3%A9seau)

## Eléments de configuration
### SOA interne
 - Créer le fichier de configuration Docker
 - Configurer le fichier de config de Bind ( named.conf )
 - Configurer le fichier de zone ( intranet.l2-6.ephec-ti.be )
### Resolveur
 - Créer le fichier de configuration Docker
 - Configurer le fichier de config de Bind ( named.conf )

### DB

### Postes Employés

### Cloud
 - Mettre en place le serveur FTP
### Tester les services
 - Tester les services

## Sources 




[1] : vsftpd , Probably the most secure and fastest FTP server for UNIX-like systems , https://security.appspot.com/vsftpd.html#about, Consulté le 30 avril 2022
[2] : vsftpd , https://en.wikipedia.org/wiki/Vsftpd,Consulté le 30 avril 2022
[3] : Ubuntu FTP server: How the setup functions
 , https://www.ionos.com/digitalguide/server/configuration/ubuntu-ftp-server-installation-and-configuration/, 05/08/2019, Consulté le 30 avril 2022
[4] : vsftpd , https://en.wikipedia.org/wiki/Vsftpd,Consulté le 30 avril 2022
[5] : vsftpd , https://en.wikipedia.org/wiki/Vsftpd,Consulté le 30 avril 2022

* [https://www.fivetran.com/blog/postgresql-vs-mysql#:~:text=PostgreSQL%20is%20an%20object%2Drelational,%2C%20ACID%2Dcompliant%20storage%20engine.](https://www.fivetran.com/blog/postgresql-vs-mysql#:~:text=PostgreSQL%20is%20an%20object%2Drelational,%2C%20ACID%2Dcompliant%20storage%20engine.)
* [https://mariadb.org/](https://mariadb.org/)
* [https://www.openlogic.com/blog/postgresql-vs-mariadb#:~:text=PostgreSQL%20outperforms%20MariaDB%20in%20regard,something%20not%20offered%20by%20PostgreSQL.](https://www.openlogic.com/blog/postgresql-vs-mariadb#:~:text=PostgreSQL%20outperforms%20MariaDB%20in%20regard,something%20not%20offered%20by%20PostgreSQL.)
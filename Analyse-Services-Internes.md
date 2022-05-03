# Besoins techniques

Afin d'assurer toutes les fonctionnalités permettant le bon fonctionnement interne de l'entreprise, celle-ci à besoin :

1.  Un serveur SOA INTERNE en Trusted zone
2.  Un serveur Résolveur en Trusted zone
3.  Un serveur Base de Données en Trusted zone
4.  Une Gestion des postes Employers
5.  Un cloud interne en Trusted zone

# Solutions

## Description des solutions

1. ### SOA + Résolveur
L'entreprise à besoin d'un serveur SOA INTERNE ainsi que d'un résolveur, pour mettre en place ces deux serveurs nous allons utiliser BIND9.

3. ### Base de Données
L'entreprise à besoin d'un serveur DB, nous allons utiliser le SGBDR "MySQL"

4. ### Cloud interne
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
TODO : faire la même chose pour chaque service interne

# Besoins techniques

Afin d'assurer toutes les fonctionnalités permettant le bon fonctionnement interne de l'entreprise, celle-ci à besoin :

1.  Un serveur SOA INTERNE en zone INTRANET
2.  Un serveur Résolveur en zone INTRANET
3.  Un serveur Web pour l'ERP
4.  Un serveur Base de Données
5.  Une Gestion des postes Employers
6.  Un cloud interne 

# Solutions

## Description des solutions

1. ### DNS
L'entreprise à besoin d'un serveur SOA INTERNE ainsi que d'un résolveur, pour mettre en place ces deux serveurs nous allons utiliser BIND9.

2. ### Web
L'entreprise à besoin d'un serveur WEB pour héberger son ERP, pour mettre en place ce serveur nous allons utiliser Apache.

3. ### Base de Données
L'entreprise à besoin d'un serveur DB, nous allons utiliser le SGBDR "MySQL"

4. ### Cloud interne
L'entreprise à besoin d'un serveur FTP, nous allons utiliser vsftpd.

## Comparatif
1. ### DNS
Une description et une comparaisons des autres solutions est disponible dans la section [Analyse du DNS ](https://github.com/Swithan/Projet_admin-II_2022/wiki/Analyse-DNS).

2. ### Web
Une description et une comparaisons des autres solutions est disponible dans la section [Analyse du Web](https://github.com/Swithan/Projet_admin-II_2022/wiki/Analyse-Web)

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


## Eléments de configuration
 - [ ] : Installer et Configurer Apache ( DockerFile )
 - [ ] : Fichier de zone ( SOA INTERNE )
 - [ ] : Resolveur
 - [ ] : DB
 - [ ] : WEB ERP
 - [ ] : Créer les postes Employers
 - [ ] : Serveur FTP
 - [ ] : Tester les services

## Sources 
* [https://security.appspot.com/vsftpd.html](https://security.appspot.com/vsftpd.html)
* [https://en.wikipedia.org/wiki/Vsftpd](https://en.wikipedia.org/wiki/Vsftpd)
* [https://www.ionos.com/digitalguide/server/configuration/ubuntu-ftp-server-installation-and-configuration/](https://www.ionos.com/digitalguide/server/configuration/ubuntu-ftp-server-installation-and-configuration/)
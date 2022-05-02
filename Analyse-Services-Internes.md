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
Le réseau de l'entreprise WoodyToys est divisé en plusieurs Zones protégées par un Pare-feu, dans chacunes des zones on retrouve des éléments physiques/Lieux de l'entreprise ( [voir plan d'adressage](https://github.com/Swithan/Projet_admin-II_2022/wiki/Analyse-Services-Internes#plan-dadressage) ) : 

* DMZ
  * Contient tous les services accessibles via l'extérieur ( SOA_ext, WEB_ext(www & b2b), MAIL, VOIP )
* Trusted zone
  * Contient tous les services accessibles via l'intérieur ( SOA_int, CLOUD_int, DB, RESOLVEUR )
* ATELIER
  * Contient l'atelier de production
* Hangar
  * Contient l'hangar
* Bureaux
  * Comprend la comptabilité et les commerciaux
* DIRECTION
  * Comprend la direction et le secrétariat

Le détail du réseau de l'entreprise se trouve sur le schéma ci dessous.

![schéma réseau Woodytoys](https://github.com/Swithan/Projet_admin-II_2022/blob/SERVICES-INTERNES/Images%20wiki/Woodytoys%20sch%C3%A9ma%20r%C3%A9seau.png)

### Plan D'adressage

| Physique                            | Zone                | IP                                   |
|-------------------------------------|---------------------|--------------------------------------|
| - Direction<br>- Secrétariat        | Direction           | 172.17.1.0 /24                      |
| - Atelier de production             | Atelier             | 172.17.2.0 /24                      |
| - Hangar                            | Hangar              | 172.17.3.0 /24                      |
| - Comptabilité<br>- Commerciaux     | Bureaux             | 172.17.4.0 /24                      |
| - Serveurs                          | - Zone trusted<br>- DMZ | - 172.17.0.0/28<br>- 172.17.0.16 /28 |

## Eléments de configuration
 - [ ] : Installer et Configurer le DockerFile 
 - [X] : Fichier de zone ( SOA INTERNE )
 - [X] : Resolveur
 - [ ] : DB
 - [ ] : Créer les postes Employés
 - [ ] : Serveur FTP
 - [ ] : Tester les services

## Sources 
* [https://security.appspot.com/vsftpd.html](https://security.appspot.com/vsftpd.html)
* [https://en.wikipedia.org/wiki/Vsftpd](https://en.wikipedia.org/wiki/Vsftpd)
* [https://www.ionos.com/digitalguide/server/configuration/ubuntu-ftp-server-installation-and-configuration/](https://www.ionos.com/digitalguide/server/configuration/ubuntu-ftp-server-installation-and-configuration/)
* [https://www.fivetran.com/blog/postgresql-vs-mysql#:~:text=PostgreSQL%20is%20an%20object%2Drelational,%2C%20ACID%2Dcompliant%20storage%20engine.](https://www.fivetran.com/blog/postgresql-vs-mysql#:~:text=PostgreSQL%20is%20an%20object%2Drelational,%2C%20ACID%2Dcompliant%20storage%20engine.)
* [https://mariadb.org/](https://mariadb.org/)
* [https://www.openlogic.com/blog/postgresql-vs-mariadb#:~:text=PostgreSQL%20outperforms%20MariaDB%20in%20regard,something%20not%20offered%20by%20PostgreSQL.](https://www.openlogic.com/blog/postgresql-vs-mariadb#:~:text=PostgreSQL%20outperforms%20MariaDB%20in%20regard,something%20not%20offered%20by%20PostgreSQL.)
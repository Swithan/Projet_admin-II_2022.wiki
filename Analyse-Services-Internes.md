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
4.  PowerDNS : serveur DNS permettant de gérer des noms de domaines dans une base de données PostgreSQL ou MySQL


### comparaison
| Solution    | Documentation | SOA                 | Résolveur DNS      | 
| ----------- |:-------------:| :------------------:|-------------------:|
| BIND9       |   ⭐️⭐️⭐️⭐️⭐️    |         ✅          |         ✅         |
| Dnsmasq     |   ⭐️⭐️⭐️       |         🅾️          |         ✅         |
| CoreDNS     |   ⭐️⭐️⭐️       |         🅾️          |         ✅         |
| PowerDNS    |   ⭐️⭐️⭐️       |         🅾️          |         🅾️         |

### Choix, descriptif précis et justification de la solution

Le choix à été d'utiliser BIND9 comme serveur DNS car même si c'est le plus ancien il est le plus utilisé au monde, spécialement sur les systèmes de type UNIX.

En plus d'être très flexible et stable, il peut être utilisé à la fois comme serveur faisant autorité et comme résolveur DNS.

Malgré ces points positif, il possède un point négatif : obligation de le redémarrer après une modification.

### Schéma d'implantation de la solution

[Schéma du protype](https://github.com/Swithan/Projet_admin-II_2022/wiki/Sch%C3%A9ma-r%C3%A9seau)



## Cloud interne

### Description des solutions

### comparaison

### Choix, descriptif précis et justification de la solution
* VSFTPD
Il s'agit du serveur FTP le plus sécurisé et le plus rapide pour les systèmes de type UNIX. Il supporte IPv6 , TLS et FTPS.

### Schéma d'implantation de la solution

[Schéma du protype](https://github.com/Swithan/Projet_admin-II_2022/wiki/Sch%C3%A9ma-r%C3%A9seau)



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

### SOA + Résolveur 

[1] : Comparison of DNS server software 
* date article : 30 avril 2022, 09:09 ( UTC )
* lien :[https://en.wikipedia.org/wiki/Comparison_of_DNS_s erver_software#:~:text=and%20application%20acceleration.-,BIND,most%20widely%20deployed%20DNS%20server.](https://en.wikipedia.org/wiki/Comparison_of_DNS_server_software#:~:text=and%20application%20acceleration.-,BIND,most%20widely%20deployed%20DNS%20server.)

[2] : Documentation ubuntu
* date article: 08 mai 2022, 02:53
* lien : [https://doc.ubuntu-fr.org/bind9](https://doc.ubuntu-fr.org/bind9)

[3] : How to use the Linux BIND command to install and configure DNS
* date article : 30 aout 2021
* lien : [https://www.redhat.com/sysadmin/dns-configuration-introduction](https://www.redhat.com/sysadmin/dns-configuration-introduction)


### Cloud interne 
[1] : vsftpd , Probably the most secure and fastest FTP server for UNIX-like systems , https://security.appspot.com/vsftpd.html#about, Consulté le 30 avril 2022
[2] : vsftpd , https://en.wikipedia.org/wiki/Vsftpd,Consulté le 30 avril 2022
[3] : Ubuntu FTP server: How the setup functions
 , https://www.ionos.com/digitalguide/server/configuration/ubuntu-ftp-server-installation-and-configuration/, 05/08/2019, Consulté le 30 avril 2022
[4] : vsftpd , https://en.wikipedia.org/wiki/Vsftpd,Consulté le 30 avril 2022
[5] : vsftpd , https://en.wikipedia.org/wiki/Vsftpd,Consulté le 30 avril 2022


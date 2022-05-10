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

Cette liste est non exhaustive, mais reprends les solutions les plus utilisées et documentées.

### Comparaison
| Solution    | Documentation | SOA                 | Résolveur DNS      | 
| ----------- |:-------------:| :------------------:|-------------------:|
| BIND9       |   ⭐️⭐️⭐️⭐️⭐️    |         ✅          |         ✅         |
| Dnsmasq     |   ⭐️⭐️⭐️       |         🅾️          |         ✅         |
| CoreDNS     |   ⭐️⭐️⭐️       |         🅾️          |         ✅         |
| PowerDNS    |   ⭐️⭐️⭐️       |         🅾️          |         🅾️         |

### Choix de la solution

Nous avons choisi d'utiliser BIND9 comme serveur DNS car même si c'est le plus ancien il est le plus utilisé au monde, spécialement sur les systèmes de type UNIX.

En plus d'être très flexible et stable, il peut être utilisé à la fois comme serveur faisant autorité et comme résolveur DNS.

Malgré ces points positif, il possède un point négatif : obligation de le redémarrer après une modification.

### Schéma d'implantation de la solution

[Schéma du protype](https://github.com/Swithan/Projet_admin-II_2022/wiki/Sch%C3%A9ma-r%C3%A9seau)



## Cloud interne

### Description des solutions
Pour de partager des répertoires/fichiers dans l'entreprise nous avon le choix entre les protocoles suivant :

1.   FTP ( File Transfer Protocol ): C'est l'un des moyens les plus rapides et les plus fluides de transférer des fichiers d'un ordinateur à un autre au sein du réseau.

2.   SMB (Server Message Block ): C'est un protocole de communication client-serveur qui vous permet de transférer plusieurs messages entre le client et le serveur sur demande. De plus il permet de mettre en réseau des répertoires entre des machines Unix, Windows et MacOS ( via le logiciel SAMBA ) mais aussi de partager des ressources tel que des imprimantes sur le réseau.

### comparaison

| Solution    |     N° de port  |  Vitesse de transfert  | Sécurité  | 
| ----------- | :--------------:|-----------------------:|-------------:|
| VSFTPD         |     20 & 21  |     ⭐️⭐️⭐️⭐️⭐️           | ⭐️⭐️⭐️⭐️⭐️     |
| SAMBA       |     139 ou 445  |      ⭐️⭐️⭐️            |    ⭐️⭐️⭐️     |


### Choix de la solution

Nous avons choisi d'utiliser VSFTPD comme serveur de fichier car celui-ci est plus sécurisé et rapide.

### Schéma d'implantation de la solution

[Schéma du protype](https://github.com/Swithan/Projet_admin-II_2022/wiki/Sch%C3%A9ma-r%C3%A9seau)



## Eléments de configuration

### SOA interne
 - Créer le fichier de configuration Docker
 - Installer Bind9
 - Configurer le fichier de config de Bind ( named.conf )
 - Configurer le fichier de zone avec les RR adéquats ( intranet.l2-6.ephec-ti.be )

### Résolveur
 - Créer le fichier de configuration Docker
 - Configurer le fichier de config de Bind ( named.conf )
 - Redémarrer Bind pour activer les nouveaux paramètres

### Postes Employés
- Créer des containers docker basé sur une image ubuntu ( 1/sous réseau )
- Installer les logiciels adéquats :
    - mutt, 
    - dig
    - lynx

### Cloud
 - Créer le fichier de configuration Docker
 - Installer vsftpd
 - Ouvrir les ports 20 & 21 dans le friewall
 - Créer les différents répertoires partagés et privés
 - Configurer l'acces FTP ( /etc/vsftpd.conf )
 - Sécuriser les transferts en activant TLS/SSL
 - Redémarrer vsftpd pour activer les nouveaux paramètres

## Sources 

### SOA + Résolveur 

1. Comparison of DNS server software
* auteur : /
* Affiliation : Wikipedia
* date de publication : 30 avril 2022, 09:09 ( UTC )
* date consultation : 09 mai 2022
* lien :[https://en.wikipedia.org/wiki/Comparison_of_DNS_s erver_software#:~:text=and%20application%20acceleration.-,BIND,most%20widely%20deployed%20DNS%20server.](https://en.wikipedia.org/wiki/Comparison_of_DNS_server_software#:~:text=and%20application%20acceleration.-,BIND,most%20widely%20deployed%20DNS%20server.)

2. Documentation ubuntu
* auteurs : Contributeurs principaux, lmrv
* Affiliation : ubuntu-fr
* date de publication: 08 mai 2022, 02:53
* date consultation : 09 mai 2022
* lien : [https://doc.ubuntu-fr.org/bind9](https://doc.ubuntu-fr.org/bind9)

3. How to use the Linux BIND command to install and configure DNS
* auteur :  Ashish Bharadwaj Madabhushana
* Affiliation : redhatc
* date de publication : 30 aout 2021
* date consultation : 09 mai 2022
* lien : [https://www.redhat.com/sysadmin/dns-configuration-introduction](https://www.redhat.com/sysadmin/dns-configuration-introduction)


### Cloud interne 
1. Difference Between FTP and SMB
* auteur : admin site web
* Affiliation : webhostingprime
* date de publication : 16 mai 2021
* date consultation : 09 mai 2022
* lien : [https://webhostingprime.com/difference-between-ftp-and-smb/#:~:text=FTP%20allows%20you%20to%20transfer,serial%20ports%2C%20and%20other%20resources.](https://webhostingprime.com/difference-between-ftp-and-smb/#:~:text=FTP%20allows%20you%20to%20transfer,serial%20ports%2C%20and%20other%20resources.)

2. FTP vs SMB – What’s the Difference – (Performance/Speed/Security)
* auteur : Hitesh Jethva
* Affiliation : cloudinfrastructureservices
* date de publication : 15 avril 2022
* date consultation : 09 mai 2022
* lien : [https://cloudinfrastructureservices.co.uk/ftp-vs-smb-whats-the-difference-performance-speed-security/](https://cloudinfrastructureservices.co.uk/ftp-vs-smb-whats-the-difference-performance-speed-security/)

3. vsftpd
* auteur : Chris Evans
* Affiliation : appspot
* date de publication : /
* date consultation : 09 mai 2022
* lien : [https://security.appspot.com/vsftpd.html](https://security.appspot.com/vsftpd.html)

4. How To Set Up vsftpd for a User's Directory on Ubuntu 20.04
* auteurs : Melissa AndersonKathleen Juell & Jeanelle Horcasitas
* Affiliation : digitalocean
* date de publication : 01 octobre 2021
* date consultation : 09 mai 2022
* lien : [https://www.digitalocean.com/community/tutorials/how-to-set-up-vsftpd-for-a-user-s-directory-on-ubuntu-20-04](https://www.digitalocean.com/community/tutorials/how-to-set-up-vsftpd-for-a-user-s-directory-on-ubuntu-20-04)


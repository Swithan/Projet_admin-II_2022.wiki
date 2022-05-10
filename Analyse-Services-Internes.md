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

1.  BIND9 : serveur DNS le plus utilisé sur Internet, spécialement conçu pour les systèmes de type UNIX ( Debian, ubuntu,... ) [1]
2.  Dnsmasq : serveur léger conçu pour fournir les services DNS, DHCP et TFTP pour un petit réseau [1]
3.  CoreDNS : serveur DNS écrit en Go (Go est un langage de programmation open source qui facilite la création de logiciels simples , fiables et efficaces). Il peut être utilisé dans une multitude d'environnements en raison de sa flexibilité. [2]
4.  PowerDNS : serveur DNS permettant de gérer des noms de domaines dans une base de données PostgreSQL ou MySQL [4]

Cette liste est non exhaustive, mais reprends les solutions les plus utilisées et documentées.

### Comparaison [1]

| Solution    | SOA                 | Résolveur DNS      | 
| ----------- | :------------------:|-------------------:|
| BIND9       |         ✅          |         ✅         |
| Dnsmasq     |         🅾️          |         ✅         |
| CoreDNS     |         🅾️          |         ✅         |
| PowerDNS    |         🅾️          |         🅾️         |

### Choix de la solution

Nous avons choisi d'utiliser BIND9 comme serveur DNS car même si c'est le plus ancien il est le plus utilisé au monde, spécialement sur les systèmes de type UNIX.

En plus d'être très flexible et stable, il peut être utilisé à la fois comme serveur faisant autorité et comme résolveur DNS.

Malgré ces points positif, il possède un point négatif : obligation de le redémarrer après une modification.

### Schéma d'implantation de la solution

[Schéma du protype](https://github.com/Swithan/Projet_admin-II_2022/wiki/Sch%C3%A9ma-r%C3%A9seau)



## Cloud interne

### Description des solutions
Pour de partager des répertoires/fichiers dans l'entreprise nous avon le choix entre les solutions suivantes :

1.   FTP ( File Transfer Protocol ): C'est l'un des moyens les plus rapides et les plus fluides de transférer des fichiers d'un ordinateur à un autre au sein du réseau. [6]

2.   SMB (Server Message Block ): C'est un protocole de communication client-serveur qui vous permet de transférer plusieurs messages entre le client et le serveur sur demande. De plus il permet de mettre en réseau des répertoires entre des machines Unix, Windows et MacOS ( via le logiciel SAMBA ) mais aussi de partager des ressources tel que des imprimantes sur le réseau. [6]

3.   NFS : c'est est un protocole historique de partage de fichiers entre machines UNIX ( Linux, MacOS ). Les répertoires partagés sont généralement créés sur un serveur de fichiers, exécutant le composant serveur NFS. Les utilisateurs y ajoutent des fichiers, qui sont ensuite partagés avec d'autres utilisateurs ayant accès au dossier.Un partage de fichiers NFS est monté sur une machine cliente, ce qui le rend disponible comme les dossiers que l'utilisateur a créés localement. NFS est particulièrement utile lorsque l'espace disque est limité et que vous devez échanger des données publiques entre les ordinateurs clients. [8 & 9]

### comparaison [6 & 7 & 9]

| Solution    |     N° de port  |  Vitesse de transfert  | Sécurité     | 
| ----------- | :--------------:|-----------------------:|-------------:|
| VSFTPD      |     20 & 21     |     ⭐️⭐️⭐️⭐️⭐️           | ⭐️⭐️⭐️⭐️⭐️    |
| SAMBA       |     139 ou 445  |      ⭐️⭐️⭐️             |    ⭐️⭐️⭐️     |
| NFS         |       2049      |                        |              |


### Choix de la solution

Nous avons choisi d'utiliser SAMBA comme serveur de fichier car celui-ci permet à des client Windows/MacOS et Linux de se connecter aux serveur directement via l'explorateur de fichier. [8]

### Schéma d'implantation de la solution

[Schéma du protype](https://github.com/Swithan/Projet_admin-II_2022/wiki/Sch%C3%A9ma-r%C3%A9seau)



## Eléments de configuration

### SOA interne [3]
 - Installer Bind9
 - Configurer le fichier de config de Bind ( named.conf )
 - Configurer le fichier de zone avec les RR adéquats ( intranet.l2-6.ephec-ti.be )

### Résolveur [3]
 - Configurer le fichier de config de Bind ( named.conf )
 - Redémarrer Bind pour activer les nouveaux paramètres

### Postes Employés
- Créer les machines basées sur une image ubuntu ( 1/sous réseau )
- Installer les logiciels adéquats :
    - mutt, 
    - dig
    - lynx

### Cloud
- Serveur [8]
  - Installer SAMBA
  - Ouvrir les ports 2049 dans le firewall
  - Configurer Samba ( /etc/samba/smb.conf )
  - Créer les différents répertoires partagés et privés
  - Redémarrer SAMBA pour activer les nouveaux paramètres
- Client 
  - Installer les paquets : 
        smbclient & cifs-utils
  - Monter les répertoires partagés

## Sources 

### SOA + Résolveur 

1. Comparison of DNS server software
* auteur : /
* Affiliation : Wikipedia
* date de publication : 30 avril 2022, 09:09 ( UTC )
* date consultation : 09 mai 2022
* lien :[https://en.wikipedia.org/wiki/Comparison_of_DNS_server_software](https://en.wikipedia.org/wiki/Comparison_of_DNS_server_software)

2. CoreDNS: DNS and Service Discovery
* auteur : /
* Affiliation : coredns
* date de publication : 07 fevrier 2022 ( UTC )
* date consultation : 09 mai 2022
* lien :[https://coredns.io/](https://coredns.io/)

3. Documentation ubuntu
* auteurs : Contributeurs principaux, lmrv
* Affiliation : ubuntu-fr
* date de publication: 08 mai 2022, 02:53
* date consultation : 09 mai 2022
* lien : [https://doc.ubuntu-fr.org/bind9](https://doc.ubuntu-fr.org/bind9)

4. Serveur DNS : PowerDNS
* auteur :  stephane arobase
* Affiliation : ubuntu-fr
* date de publication : 20 décembre 2021 21:27
* date consultation : 09 mai 2022
* lien :[https://doc.ubuntu-fr.org/pdns](https://doc.ubuntu-fr.org/pdns)

5. How to use the Linux BIND command to install and configure DNS
* auteur :  Ashish Bharadwaj Madabhushana
* Affiliation : redhatc
* date de publication : 30 aout 2021
* date consultation : 09 mai 2022
* lien : [https://www.redhat.com/sysadmin/dns-configuration-introduction](https://www.redhat.com/sysadmin/dns-configuration-introduction)


### Cloud interne 

6. Difference Between FTP and SMB
* auteur : admin site web
* Affiliation : webhostingprime
* date de publication : 16 mai 2021
* date consultation : 09 mai 2022
* lien : [https://webhostingprime.com/difference-between-ftp-and-smb/#:~:text=FTP%20allows%20you%20to%20transfer,serial%20ports%2C%20and%20other%20resources.](https://webhostingprime.com/difference-between-ftp-and-smb/#:~:text=FTP%20allows%20you%20to%20transfer,serial%20ports%2C%20and%20other%20resources.)

7. FTP vs SMB – What’s the Difference – (Performance/Speed/Security)
* auteur : Hitesh Jethva
* Affiliation : cloudinfrastructureservices
* date de publication : 15 avril 2022
* date consultation : 09 mai 2022
* lien : [https://cloudinfrastructureservices.co.uk/ftp-vs-smb-whats-the-difference-performance-speed-security/](https://cloudinfrastructureservices.co.uk/ftp-vs-smb-whats-the-difference-performance-speed-security/)

8. Montez un serveur de fichiers sous Linux
* auteurs : Stiven Guillaume & Etienne Lavanant
* Affiliation : openclassrooms
* date de publication : 14 mars 2022
* date consultation : 10 mai 2022
* lien : [https://openclassrooms.com/fr/courses/2356316-montez-un-serveur-de-fichiers-sous-linux/5173631-partagez-vos-fichiers-sur-un-reseau-linux-avec-nfs](https://openclassrooms.com/fr/courses/2356316-montez-un-serveur-de-fichiers-sous-linux/5173631-partagez-vos-fichiers-sur-un-reseau-linux-avec-nfs)

9. Serveur NFS Linux : comment configurer le serveur et le client
* auteurs : Jeff Whitaker
* Affiliation : netapp
* date de publication : 10 decembre 2020
* date consultation : 10 mai 2022
* lien : [https://cloud.netapp.com/blog/azure-anf-blg-linux-nfs-server-how-to-set-up-server-and-client](https://cloud.netapp.com/blog/azure-anf-blg-linux-nfs-server-how-to-set-up-server-and-client)

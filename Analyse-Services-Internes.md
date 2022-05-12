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
4.  PowerDNS : serveur DNS permettant de gérer des noms de domaines dans une base de données PostgreSQL ou MySQL [2]

Cette liste est non exhaustive, mais reprends les solutions les plus utilisées et documentées.

### Comparaison [1 & 2]

| Solution    | SOA                 | Résolveur DNS     |  DNSSEC |  IPV6  | Documentation  | 
| ----------- | :------------------:|------------------:|--------:| -------:| -------------:|
| BIND9       |         ✅          |         ✅         |     ✅  |      ✅ |  Bien fournie | 
| Dnsmasq     |         🅾️          |         ✅         |     ✅  |      ✅ |  Bien fournie | 
| PowerDNS    |         ✅         |          ✅        |     ✅  |      ✅ |  Bien fournie | 

### Choix de la solution

Nous avons choisi d'utiliser BIND9 comme serveur DNS car même si c'est le plus ancien il est le plus utilisé au monde, spécialement sur les systèmes de type UNIX.

En plus d'être très flexible et stable, il peut être utilisé à la fois comme serveur faisant autorité et comme résolveur DNS.
Il est aussi sécurisé grâce à sa prise en charge complète du DNSSEC qui permet de fournir au client DNS une identification cryptée.

Malgré ces points positif, il possède un point négatif : obligation de le redémarrer après une modification.

### Schéma d'implantation de la solution

[Schéma du protype](https://github.com/Swithan/Projet_admin-II_2022/wiki/Sch%C3%A9ma-r%C3%A9seau)



## Cloud interne

### Description des solutions
Pour de partager des répertoires/fichiers dans l'entreprise nous avon le choix entre les solutions suivantes :

1.   FTP ( File Transfer Protocol ): C'est l'un des moyens les plus rapides et les plus fluides de transférer des fichiers d'un ordinateur à un autre au sein du réseau. [5]

2.   SMB (Server Message Block ): C'est un protocole de communication client-serveur qui vous permet de transférer plusieurs messages entre le client et le serveur sur demande. De plus il permet de mettre en réseau des répertoires entre des machines Unix, Windows et MacOS ( via le logiciel SAMBA ) mais aussi de partager des ressources tel que des imprimantes sur le réseau. [6]

3.   NFS : c'est est un protocole historique de partage de fichiers entre machines UNIX ( Linux, MacOS ). Les répertoires partagés sont généralement créés sur un serveur de fichiers, exécutant le composant serveur NFS. Les utilisateurs y ajoutent des fichiers, qui sont ensuite partagés avec d'autres utilisateurs ayant accès au dossier.Un partage de fichiers NFS est monté sur une machine cliente, ce qui le rend disponible comme les dossiers que l'utilisateur a créés localement. NFS est particulièrement utile lorsque l'espace disque est limité et que vous devez échanger des données publiques entre les ordinateurs clients. [7-9]

### comparaison [5 & 6 & 7]

| Solution    |     N° de port  |  Accès via Navigateur fichiers | PLateforme   | 
| ----------- | :--------------:|-----------------------------:|-------------:|
| VSFTPD      |     20 & 21     |    Non                       |     Multi    |
| SAMBA       |     139 ou 445  |        Oui                   |       Windows,Unix    |
| NFS         |       2049      |          Oui                 |      Unix        |


### Choix de la solution

Nous avons choisi d'utiliser SAMBA comme serveur de fichier car celui-ci permet à des client Windows/MacOS et Linux de se connecter aux serveur directement via l'explorateur de fichier. [7]
Un inconvénient de Samba qui peut être aussi considéré comme un plus pour la sécurité est qu'il s'agit d'une solution interne à l'entreprise, par conséquent si un employé en déplacement désire se connecter au serveur de fichier de l'entreprise celui-ci devra passer par un VPN.

### Schéma d'implantation de la solution

[Schéma du protype](https://github.com/Swithan/Projet_admin-II_2022/wiki/Sch%C3%A9ma-r%C3%A9seau)



## Eléments de configuration

### SOA interne [3 & 4]
- Installer Bind9
- Dans le dossier : /etc/bind
    - Configurer le fichier de config de Bind ( named.conf )
    - Configurer le fichier de zone avec les RR adéquats ( intranet.l2-6.ephec-ti.be )
- Redémarrer Bind pour activer les nouveaux paramètres

### Résolveur [3 & 4]
- Dans le dossier : /etc/bind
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

2. Bind vs dnsmasq vs PowerDNS vs Unbound
* auteur : Kibet John
* Affiliation : computingforgeeks
* date de publication : 22 Septembre 2021 ( UTC )
* date consultation : 09 mai 2022
* lien : [https://computingforgeeks.com/bind-vs-dnsmasq-vs-powerdns-vs-unbound/](https://computingforgeeks.com/bind-vs-dnsmasq-vs-powerdns-vs-unbound/)

3. Documentation ubuntu
* auteurs : Contributeurs principaux, lmrv
* Affiliation : ubuntu-fr
* date de publication: 08 mai 2022, 02:53
* date consultation : 09 mai 2022
* lien : [https://doc.ubuntu-fr.org/bind9](https://doc.ubuntu-fr.org/bind9)

4. How to use the Linux BIND command to install and configure DNS
* auteur :  Ashish Bharadwaj Madabhushana
* Affiliation : redhatc
* date de publication : 30 aout 2021
* date consultation : 09 mai 2022
* lien : [https://www.redhat.com/sysadmin/dns-configuration-introduction](https://www.redhat.com/sysadmin/dns-configuration-introduction)


### Cloud interne 

5. Difference Between FTP and SMB
* auteur : admin site web
* Affiliation : webhostingprime
* date de publication : 16 mai 2021
* date consultation : 09 mai 2022
* lien : [https://webhostingprime.com/difference-between-ftp-and-smb/#:~:text=FTP%20allows%20you%20to%20transfer,serial%20ports%2C%20and%20other%20resources.](https://webhostingprime.com/difference-between-ftp-and-smb/#:~:text=FTP%20allows%20you%20to%20transfer,serial%20ports%2C%20and%20other%20resources.)

6. FTP vs SMB – What’s the Difference – (Performance/Speed/Security)
* auteur : Hitesh Jethva
* Affiliation : cloudinfrastructureservices
* date de publication : 15 avril 
* date consultation : 09 mai 2022
* lien : [https://cloudinfrastructureservices.co.uk/ftp-vs-smb-whats-the-difference-performance-speed-security/](https://cloudinfrastructureservices.co.uk/ftp-vs-smb-whats-the-difference-performance-speed-security/)

7. NFS vs SMB – What’s the Difference (Pros and Cons)
* auteur : Hitesh Jethva
* Affiliation : cloudinfrastructureservices
* date de publication : 13 decembre
* date consultation : 12 mai 2022
* lien :[https://cloudinfrastructureservices.co.uk/nfs-vs-smb/](https://cloudinfrastructureservices.co.uk/nfs-vs-smb/)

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

10. The difference between Ftp server, Samba server and NFS server
* auteurs : /
* Affiliation : DayDayNews
* date de publication : 04 decembre 2019
* date consultation : 12 mai 2022
* lien :[https://daydaynews.cc/en/technology/250615.html](https://daydaynews.cc/en/technology/250615.html)

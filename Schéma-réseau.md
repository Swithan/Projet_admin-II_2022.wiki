Le réseau de l'entreprise WoodyToys est divisé en plusieurs Zones protégées par un Pare-feu, dans chacunes des zones on retrouve des éléments physiques/Lieux de l'entreprise ( [voir plan d'adressage](https://github.com/Swithan/Projet_admin-II_2022/wiki/Sch%C3%A9ma-r%C3%A9seau#plan-dadressage) ) : 

![Woodytoys (1)](https://user-images.githubusercontent.com/43784062/168311447-03b4ac81-67b0-42c1-b724-231aea67a36a.png)



# Plan D'adressage

| Physique                            | Zone                | IP                                   |
|-------------------------------------|---------------------|--------------------------------------|
| - Direction<br>- Secrétariat        | Direction           | 172.17.1.0 /24                      |
| - Atelier de production             | Atelier             | 172.17.2.0 /24                      |
| - Hangar                            | Hangar              | 172.17.3.0 /24                      |
| - Comptabilité<br>- Commerciaux     | Bureaux             | 172.17.4.0 /24                      |
| - Serveurs                          | - Zone trusted<br>- DMZ | - 172.17.0.0/28<br>- 172.17.0.16 /28 |

# Justifications 

## Sous réseaux

- Interne

La zone interne comportera 4 services uniques. Il faut donc au minimum 4 adresses disponibles dans le sous réseau en plus des adresses de préfix du sous-réseau et de broadcast. Pour optimiser le réseau, il est préférable d'utiliser un sous-réseau le plus petit possible. C'est la raison pour laquelle nous avons choisi un masque de /28. Ce masque offre 14 adresses disponibles, ce qui laisse également de la marge en cas de nécessité d'ajout d'un ou plusieurs service(s).

- DMZ

La DMZ comporte 5 services différents. Il faut donc un total de 7 adresses dans le sous réseau, adresse de broadcast et du préfix du sous réseau compris. Tout comme pour le réseau interne, une marge est prévue en cas de modification de l'infrastructure du réseau, mais l'objectif reste de limiter le nombre d'adresses disponibles pour des raisons de performances.

- LAN

Etant donné que nous savons pas combien de personnes doivent pouvoir accéder au réseau, un pool de 254 adresses est disponible pour chaque zone de l'entreprise.

## Web public

Les sites web public doivent être disponibles aux employés de l'entreprise mais aussi aux personnes externes. Pour la sécurité, les sites doivent donc être dans la zone DMZ pour être accessible pour les externes sans compromettre les services internes de l'entreprise. 

Pour le site B2B, une base de données est nécessaire. Pour en assurer la sécurité, celle-ci devra être placée dans la zone interne/trusted. Seules les requêtes autorisées depuis le site web pourront y accéder. 

## Mail

Le service mail comporte un serveur SMTP ainsi qu'un serveur POP/IMAP. Le serveur SMTP (Postfix) doit être accessible depuis l'extérieur afin de recevoir des mails de personnes externes et le serveur POP/IMAP (Dovecot) pour garantir l'accès aux mails pour les employés, même lorsqu'ils ne sont pas présent à l'entreprise (MAA).

## Serveurs DNS

le réseau nécessite deux serveurs DNS, un serveur interne et un serveur externe.
le serveur SOA externe est dans la zone DMZ car il doit être accessible de l'extérieur de plus il doit être protégé pour éviter le DNS spoofing et ne peux donc pas être placé à l'extérieur.

Pour ajouter de la sécurité le serveur SOA interne ainsi que le résolveur sont placés dans la Trusted zone.

## Cloud 

Le serveur de fichiers doit être accessible uniquement pour les employés c'est pourquoi il se trouve en Trusted Zone, ceci permet d'apporter de la sécurité.


## VOIP 

Le service VOIP doit être disponible tant aux employés de l'entreprise en interne, depuis l'extérieur mque aux personnes externes. Pour la sécurité, le serveur Asterix a donc été placé dans la zone DMZ pour être accessible pour depuis l'extérieur sans compromettre les services internes de l'entreprise. 

![Woodytoys](https://user-images.githubusercontent.com/56077782/164729544-c81d5170-c49d-4859-9b29-67407f45e3a1.png)

# Justifications 

## _Sous réseaux_

- _Interne_

_La zone interne comportera 4 services uniques. Il faut donc au minimum 4 adresses disponibles dans le sous réseau en plus des adresses de préfix du sous-réseau et de broadcast. Pour optimiser le réseau, il est préférable d'utiliser un sous-réseau le plus petit possible. C'est la raison pour laquelle nous avons choisi un masque de /28. Ce masque offre 14 adresses disponibles, ce qui laisse également de la marge en cas de nécessité d'ajout d'un ou plusieurs service(s)._

- _DMZ_

_La DMZ comporte 5 services différents. Il faut donc un total de 7 adresses dans le sous réseau, adresse de broadcast et du préfix du sous réseau compris. Tout comme pour le réseau interne, une marge est prévue en cas de modification de l'infrastructure du réseau, mais l'objectif reste de limiter le nombre d'adresses disponibles pour des raisons de performances._

- _LAN_

_Etant donné que nous savons pas combien de personnes doivent pouvoir accéder au réseau, un pool de 254 adresses est disponible pour chaque zone de l'entreprise._

## Web public

Les sites web public doivent être disponibles aux employés de l'entreprise mais aussi aux personnes externes. Pour la sécurité, les sites doivent donc être dans la zone DMZ pour être accessible pour les externes sans compromettre les services internes de l'entreprise. 

Pour le site B2B, une base de données est nécessaire. Pour en assurer la sécurité, celle-ci devra être placée dans la zone interne/trusted. Seules les requêtes autorisées depuis le site web pourront y accéder. 

## Mail

Le service mail comporte un serveur SMTP ainsi qu'un serveur POP/IMAP. _Le serveur SMTP (Postfix) doit être accessible depuis l'extérieur afin de recevoir des mails de personnes externes et le serveur POP/IMAP (Dovecot) pour garantir l'accès aux mails pour les employés, même lorsqu'ils ne sont pas présent à l'entreprise (MAA)._
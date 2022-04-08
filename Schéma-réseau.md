![Woodytoys](https://user-images.githubusercontent.com/56077782/162213430-45f7e16a-5436-4246-8c99-26d9c6f9df16.png)

# Justifications 

## Web public

Les sites web public doivent être disponibles aux employés de l'entreprise mais aussi aux personnes externes. Pour la sécurité, les sites doivent donc être dans la zone DMZ pour être accessible pour les externes sans compromettre les services internes de l'entreprise. 

Pour le site B2B, une base de données est nécessaire. Pour en assurer la sécurité, celle-ci devra être placée dans la zone interne/trusted. Seules les requêtes autorisées depuis le site web pourront y accéder. 

## Mail

Le service mail comporte un serveur SMTP ainsi qu'un serveur POP/IMAP. Ces deux serveurs doivent être accessibles depuis l'extérieur afin de recevoir des mails de personnes externes. 
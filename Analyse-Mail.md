# Besoins techniques

- Une adresse mail pour chaque membre de l'entreprise (nom.prenom@woodytoys.be)
- Une adresse mail pour le/la secrétaire : contact@woodytoys.be
- Une adresse mail pour les commerciaux : b2b@woodytoys.be
- Un client mail classique pour les employés.
- Un moyen de voir les mails pour les employés. (sur place et à domicile)

# Solutions

## Description des solutions

- Postfix : comprenant une grande quantité d'options liées à la sécurité
- Sendmail : Sendmail pourrait être utilisé comme MTA, mais son utilisation et sa configuration sont pas évidentes
- Exim : La configuration d'Exim est elle aussi compliquée. De plus, les performances de gestion de queues sont limitées.
- Procmail : filtrage des messages entrants, semble abandonné (dernière version date de 2001)
- Dovecot : Serveur POP/IMAP incluant un MDA avec filtrage


## Comparatif

TODO : Résumé comparatif (idéalement un tableau)

## Choix et justification

TODO : Donner la solution choisie et ses raisons

## Eléments de configuration

TODO : Liste d'étapes pour l'installation de la solution choisie

## Sources 

- https://cloudzy.com/5-best-mail-servers-for-linux/
- Slides du cours
https://github.com/edouardmais1/ProjetAdminII/wiki/Analyse-Mail, https://github.com/SebastianHac/Projet_Admin_II_2022/wiki/Analyse-mail, https://github.com/simonNolf/Admin2/wiki/Analyse-mail
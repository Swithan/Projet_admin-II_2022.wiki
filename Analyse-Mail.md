# Besoins 

## Besoins fonctionnels

- Une adresse mail pour chaque membre de l'entreprise (nom.prenom@woodytoys.be)
- Une adresse mail pour le/la secrétaire : contact@woodytoys.be
- Une adresse mail pour les commerciaux : b2b@woodytoys.be
- Un client mail classique pour les employés.
- Un moyen de voir les mails pour les employés. (sur place et à domicile)

## Besoins techniques

Pour répondre aux besoins, un service mail doit être mit en place. Ce service mail regroupe plusieurs fonctionnalités. Premièrement, un serveur SMTP, qui s'occupe du transfert des mails et un serveur POP/IMAP pour accéder aux mails. En plus de cela un record MX doit être configuré dans le DNS pour assurer la résolution de nom. 

# Solutions

## Description des solutions

### MTA et MSA

- Postfix : Postfix gère les communications SMTP comprenant une grande quantité d'options liées à la sécurité comme des filtres de mail et des outils antispam. Postfix est basé sur un modèle modulaire ce qui permet d'optimiser les ressources au stricte nécessaire. [1] [3] [5] 

- Sendmail : Sendmail est le serveur de messagerie par défaut sur linux, mais son utilisation et sa configuration sont pas évidentes. Il est également peu efficace et de moins en moins utilisé. Au niveau sécurité, il n'est pas recommandé non plus. [1] [5]

- Exim : La configuration d'Exim est elle aussi compliquée. De plus, les performances de gestion de queues sont limitées. Il est par contre très utilisé et comporte donc beaucoup de ressources et de documentation. [1] [3] [5] 

### MAA et MDA

- Dovecot : Le serveur POP/IMAP Dovecot est conçu pour Unix et est très utilisé. Dovecot gère l'indexation des mails et est compatible avec plusieurs mailboxes nativement (maildir, mbox et dbox). [2] [4]
- Procmail : Procmail est un serveur POP/IMAP moins répandu. Il n'est plus maintenu depuis 2001 mais propose un filtrage des mails entrant. [2] [4]

## Comparatif

| | SMTP | POP/IMAP | Avantages | Inconvénients|
| --- |:---:|:---:|:---:|:---:|
| Postfix | ✅ | ➖ | Orienté sécurité, bien documenté, configuration facile |  |
| Sendmail| ✅ | ➖ | Flexible, léger | Sécurité légère, pas évident a configurer |
|   Exim  | ✅ | ➖ | Flexible, bien documenté | Gestion de mail-queue peut-être compliqué |
| Procmail| ➖ | ✅ | Très répandu, utilisation facile | Pas maintenu |
| Dovecot | ➖ | ✅ | Documentation, indexation des mails |  |

## Choix et justification

Nous avons décidé d'opter pour Postfix pour le MSA et MTA associé à Dovecot en tant que MDA et MAA. Le principal point fort de Postfix est qu'il est très orienté sécurité. Postfix a aussi l'avantage d'être modulaire et très populaire.
Pour Dovecot, le choix semble facile. Tout d'abord pour sa compatibilité avec Postfix et la possibilité d'indexer les mails. En plus de cela, Procmail n'est plus maintenu depuis 2001.

Schéma et justification : [Schéma réseau](https://github.com/Swithan/Projet_admin-II_2022/wiki/Sch%C3%A9ma-r%C3%A9seau#mail)

## Eléments de configuration [6]

- [X] S'assurer de la configuration DNS
- [X] Installer de Postfix et Dovecot
- [X] Configurer Postfix
- [X] Créer un certificat SSL
- [X] Configurer Dovecot

## Sources 

// Nom auteur, nom site/entreprise, nom de l'article, date de rédaction, URL, date de consultation
1. Mary H, Cloudzy, 10 Best Mail Servers for Linux OS, 18 janvier 2021, https://cloudzy.com/5-best-mail-servers-for-linux/, 29 mars 2022
2. V.Van den Schrieck, EPHEC, Slides du cours, Consulté dernièrement le 29 mars 2022
3. https://www.slant.co/versus/4995/4996/~exim_vs_postfix, 29 mars 2022
4. https://www.slant.co/versus/5007/5008/~dovecot-lda_vs_procmail, 29 mars 2022
5. Elvis Plesky, Plesk, Postfix vs Sendmail vs Exim, 25 juin 2021, https://www.plesk.com/blog/various/postfix-vs-sendmail-vs-exim/, 29 mars 2022
6. Technical Matters, IONOS, Set up a Postfix mail server with Dovecot and Squirrelmail on Ubuntu 16.04, 05 juillet 2021, https://www.ionos.com/digitalguide/e-mail/technical-matters/set-up-a-postfix-mail-server-with-dovecot-and-squirrelmail-on-ubuntu/, 29 mars 2022
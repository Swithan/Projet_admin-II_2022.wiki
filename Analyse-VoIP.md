# Besoins fonctionnels

1. L'entreprise doit pouvoir être joignable depuis internet en VoIP : 
   
   - via l'adresse contact@woodytoys.be 
   - tous les appels doivent arriver sur le poste de la secrétaire

2. Les employés doivent pouvoir communiquer entre depuis l'entreprise mais aussi depuis l'extérieur via un softphone, poste fixe : 
   
   - Postes ip dans le hangar et dans l'atelier pour que les ouvriers puissent joindre les autres département
   - Softphone sur un PC pour la secrétaire
   - Le service comptabilité a besoin de 3 lignes, 1 pour chaque bureau ainsi que 1 commune aux deux bureaux. De plus il peut passer des appels en interne mais aussi vers l'extérieur, la seul restriction est qu'il ne peut pas joindre le directeur
   - Les commerciaux peuvent passer des appels internes/externes soit via un poste fixe ou via un smartphone lors des déplacements. Ils ne peuvent pas joindre le directeur
   - Le directeur a besoin de 1 numéro, il peut passer tant des appels en interne que vers l'extérieur. Tous les appels lui étant destinés doivent obligatoirement transiter par la secrétaire

3. Les employés doivent pouvoir disposer d'une boîte vocale

4. Au vu du rachat d'une entreprise concurrente, les deux sites doivent pouvoir communiquer entre eux.
   

# Besoins techniques

- Un serveur VoIP ( IPBX ) 
- Plan d'adressage pouvant évoluer facilement
- Boîte vocales
- Postes fixes & Softphones
- Resource Record adéquat dans les services DNS Interne & Externe

# Solutions [1]

- Asterisk 
- FreeSWITCH

Cette liste est non exhaustive, mais reprends les solutions les plus utilisées et documentées.

## Description des solutions 

### Asterisk [3 & 4]

Asterisk est un framework gratuit et open source pour la création d'applications de communication et est sponsorisé par Sangoma.
Il utilise les protocoles : H.230, H.323, SIP ( Session Initiation Protocol ) et IAX ( Inter-Asterix eXchange ).
Ce dernier permet la communication entre deux serveurs Asterisk par exemple.

De plus Asterisk peut jouer le rôle de registrar mais aussi de passerelle vers d'autres réseaux publiques tels que RTC ( réseau téléphonique commuté ), GSM (Global System for Mobile Communications), etc.

Il possèdent également des fonctionnalités de routage d'appel, menu vocal, boîtes vocales,... 

### FreeSWITCH [5]

FreeSWITCH est un serveur d'applications gratuit et open-source pour la communication WebRTC, vidéo, VoIP.
Il est multiplateforme, en effet il peut tourner tant sur Linux que Windows ou MacOS ou encore FreeBSD.
Il peut servir de passerelle entre PSTN ( Public switched telephone network ), SIP , WebRTC et de nombreux autres protocoles de communication.
Il fournir des solutions de PBX, IVR, vidéoconférences avec chat et partage d'écran.

## Comparatif [6]
 
| Solution                |   Asterisk   |  FreeSWITCH  |   
| ----------------------- | :----------: | :-----------: |
| Open Source             |       ✅     |       ✅      |
| Gratuit                 |       ✅      |      ✅     |
| SIP                     |       ✅      |      ✅      |
| OS                      |    LINUX      |   Multiplateforme  |
| Soft-phone              |       ✅      |      ✅      |
| redirection d'appels    |       ✅      |      ✅      |
| boîtes vocales          |       ✅      |      ✅      |
| Documentation           |   Importante   |  Faible    |




## Choix et justification

Les deux solutions sont fortement identiques du point du vu des fonctionnalitées mais nous avons choisi d'utiliser **Asterisk**.

Ce dernier répond parfaitement aux besoins de l'entreprise tant du point de vue fonctionnalité que du point de vue évolutivité, ceci permettra à l'entreprise d'évoluer facilement.

De plus vu qu'il est plus ancien, il possède une plus grande documentation, ce qui est non négligeable.


## Plan de numérotation

Pour le plan de numérotation nous avons utilisé la logique suivante :
 
[Numéro du site][numéro du département][numéro de l'utilisateur 0 à 99]

Ceci permettra à l'entreprise de pouvoir facilement évoluer dans le temps.


| Departement      |   Utilisateur   |  Matériel  | Numéro | 
| ---------------- | :----------: | :-----------: | :--:    |
| Direction        |              |               | 11**   |
| Direction        |  Secrétaire  |  Softphone    |  1101   |
| Direction        |  Directeur   |  Poste Fixe   | 1102    |
| Comptabilité     |              |               | 12**    |
| Comptabilité     |   Général    |               | 1200    |
| Comptabilité     | Comptable 1  |  Poste Fixe   | 1201    |
| Comptabilité     | Comptable 2  |  Poste Fixe   | 1202    |
| Commerciaux      |              |               | 13**    |
| Commerciaux      | comerciale 1 |Poste Fixe & Softphone | 1301    |
| Ouvriers         |              |               | 14**    |
| Ouvriers         |    Atelier   |  Poste Fixe   | 1401    |
| Ouvriers         |     Hangar   |  Poste Fixe   | 1402    |


## Eléments de configuration [2]

- Télécharger et installer Asterisk
- configurer le fichier sip.conf ( Configuration globale d'Asterisk )
- configurer le fichier  user.conf ( Configuration des utilisateurs )
- configurer le fichier  extension.conf (Configuration des extensions )
- configurer le fichier  voicemail.conf ( Configuration des messageries )
- lancer Asterisk
- ouvrir les ports suivants dans le firewall : 5060,5061,5004,5005

## Sources

1. Aperçu des logiciels de téléphonie Open Source
* auteur : François Goffinet
* Affiliation : goffinet
* date de publication : 25 septembre 2020 ( UTC )
* date consultation : 10 mai 2022 ( UTC )
* lien : [https://sip.goffinet.org/voip/telephonie-logiciels-open-source/](https://sip.goffinet.org/voip/telephonie-logiciels-open-source/)

2. Asterisk (For VoIP)
* auteur : /
* Affiliation : ubuntu-fr
* date de publication : 03 fevrier 2022 ( UTC )
* lien : [https://doc.ubuntu-fr.org/asterisk](https://doc.ubuntu-fr.org/asterisk)

3. Asterisk web site
* auteur : Sangoma Technologies
* Affiliation : asterisk
* date de publication : 2021 ( UTC )
* date consultation : 10 mai 2022 ( UTC )
* lien :[https://www.asterisk.org/get-started/](https://www.asterisk.org/get-started/)

4. Astérisque (logiciel)
* auteur : /
* Affiliation : wikipedia
* date de publication : 5 mai 2021 13:44 ( UTC )
* date consultation : 10 mai 2022 ( UTC )
* lien :[https://fr.wikipedia.org/wiki/Asterisk_(logiciel)](https://fr.wikipedia.org/wiki/Asterisk_(logiciel))

5. FreeSWITCH
* auteur : /
* Affiliation : wikipedia
* date de publication : 20 janvier 2022 01:48 ( UTC )
* date consultation : 10 mai 2022 ( UTC )
* lien :[https://en.wikipedia.org/wiki/FreeSWITCH](https://en.wikipedia.org/wiki/FreeSWITCH)

6. FreeSWITCH Versus Asterisk Comparison
* auteur : /
* Affiliation : whichvoip
* date de publication : /
* date consultation : 10 mai 2022 ( UTC )
* lien :[https://www.whichvoip.com/articles/freeswitch-vs-asterisk.htm](https://www.whichvoip.com/articles/freeswitch-vs-asterisk.htm)
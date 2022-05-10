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

# Solutions

- Asterisk 
- FreeSWITCH

Cette liste est non exhaustive, mais reprends les solutions les plus utilisées et documentées.

## Description des solutions

### Asterisk 



### FreeSWITCH


## Comparatif



## Choix et justification

## Plan de numérotation

## Sources
* [https://doc.ubuntu-fr.org/asterisk](https://doc.ubuntu-fr.org/asterisk)

TODO : Donner la solution choisie et ses raisons

## Eléments de configuration

TODO : Liste d'étapes pour l'installation de la solution choisie

## Sources

1. Aperçu des logiciels de téléphonie Open Source 
* date de publication : 25 septembre 2020 ( UTC )
* auteur : François Giffinet
* lien : [https://sip.goffinet.org/voip/telephonie-logiciels-open-source/](https://sip.goffinet.org/voip/telephonie-logiciels-open-source/)

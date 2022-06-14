# Volumes Docker

Etant donnée que les données dans un container sont éphémères, l'utilisation de volumes permet de les stocker sur la machine hôte.

Il existe 3 types de volumes Docker : 
- hôte
   - Un volume hôte est accessible depuis un container Docker et est stocké sur l'hôte via un chemin défini.
- anonyme
   - L'emplacement des volumes anonymes est géré par Docker
- nommé
   - Similaire à un volume anonyme ( Docker gére l'emplacement ), mais le volume peut être référencé par un nom défini.

Nous avons utilisé des volumes hôtes pour notre container SOA-EXT pour les fichiers de configuration `named.conf` & `l2-6.ephec-ti.be`

<img width="485" alt="Screenshot 2022-06-14 at 14 23 50" src="https://user-images.githubusercontent.com/43784062/173576285-2e5f1dea-9e66-4d82-9aa4-1dd45569d12a.png">
 
De cette mainière, toute modification dans le fichier situé sur le VPS et également d'application dans le container et vice versa.

# Réseaux Docker

Le système réseau de Docker utilise des drivers : 

- driver Bridge
   - type de réseau le plus couramment utilisé, limité aux containers d'un même hôte.
   ![image](https://user-images.githubusercontent.com/43784062/173581596-e1a075a1-8caa-47ac-94ed-bd191ac657bd.png)

- driver none
   - supprime l'interface réseaux
  
- driver host
   - permet aux conteneurs d'utiliser la même interface que l'hôte. Il supprime donc l'isolation réseau entre les conteneurs et seront par défaut accessibles de l'extérieur

 ![image](https://user-images.githubusercontent.com/43784062/173581683-b99ac1c0-0e59-4d43-b53a-6c2ddd2682bd.png)

- driver overlay
   - permet d'utiliser les même réseaux docker sur plusieurs hôtes

  ![image](https://user-images.githubusercontent.com/43784062/173581758-37a528f4-035d-4cf4-b402-ab269aa1fc1d.png)

- driver macvlan
   - Associe une adresse mac à chaque container docker.

   ![image](https://user-images.githubusercontent.com/43784062/173581857-56df48f4-d822-474d-90e7-03777ad0e1b5.png)

Voici un exemple de l'utilisation des réseaux Docker sur un de nos VPS.

Utilisation du réseau : `admin2_dmz_network` en mode bridge où sont connectés deux containers situé en DMZ
 
<img width="463" alt="Screenshot 2022-06-14 at 14 44 01" src="https://user-images.githubusercontent.com/43784062/173579964-5fcb4caa-231b-4f10-88fb-1e1b0195813c.png">
<img width="751" alt="Screenshot 2022-06-14 at 14 47 53" src="https://user-images.githubusercontent.com/43784062/173580684-d36a6f83-8faa-4cde-adb3-d4ab0564e7ab.png">

# Sources :
- https://docs.docker.com/network/ 
- https://devopssec.fr/article/fonctionnement-manipulation-reseau-docker
- https://docs.docker.com/storage/volumes/
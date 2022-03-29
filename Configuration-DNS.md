# Etat de fonctionnement
Toutes les fonctionnalités ont été configurées mais le serveur DNS ne répond pas.. 

- [X] : Les sites publiques (www et b2b) sont accessibles
- [X] : Le service mail est accessible
- [ ] : Le service de VoIP est accessible

## Date 22/03/2021

Fonctionne : 

Les différents fichiers de configuration sont configurés : 
- [x] : named.conf ( contient la confuguartion de Bind )
- [x] : 2t-6.ephec-ti.be ( contient la configuration du fichier de zone )
- [x] : dockerfile (  contient la configuration de l'image Docker )

## Vérification via DIG & MXTOOLBOX

* ### SOA
![]( https://github.com/Swithan/Projet_admin-II_2022/blob/DNS/IMAGES%20WIKI/DIG-SOA.png)
* ### Sites web wwww & b2b
![]( https://github.com/Swithan/Projet_admin-II_2022/blob/DNS/IMAGES%20WIKI/dig-ww.png)
![]( https://github.com/Swithan/Projet_admin-II_2022/blob/DNS/IMAGES%20WIKI/dig-b2b.png)
* ### mail
![](https://github.com/Swithan/Projet_admin-II_2022/blob/DNS/IMAGES%20WIKI/mxtoolbox.com-MX.png )

Ne Fonctionne pas : 

Actuellement le service VOIP ne fonctionne pas

Bugs/erreurs connu(e)s

Le port 53 était occupé sur le VPS, nous avons du le libérer. Nous avons trouvé la procédure [ici](https://www.linuxuprising.com/2020/07/ubuntu-how-to-free-up-port-53-used-by.html)
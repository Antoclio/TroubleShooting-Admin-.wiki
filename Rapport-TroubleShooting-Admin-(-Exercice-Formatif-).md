# TroubleShooting Exercice 1 : 

* Auteur: Antonin Fonteyn
* Date: 10 novembre 2026
* Usage de l’IAG : Aucun

## 1. Bug Report :

Depuis peu, les employés et la direction de WoodyToys n’arrivent plus à consulter Internet, sachant qu’un consultant extérieur est venu travailler sur le serveur DHCP.
 
*Nous démarrer tous les appareils 
*Nous lançons le serveur DHCP avec dhcp -d dans le répertoire /etc/dhcp/
*Nous lançons également le serveur DNS avec named -d  dans le répertoire /etc/bind/ 

## 2. Mise en place de test :

_**COUCHE RESEAUX**_

Nous allons regarder la couche réseau : 
Afin de vérifier la connectivité à Internet , on effectue un ping a partir d'un pc se trouvant dans le réseaux. 


<img width="900" height="600" alt="Capture d’écran 2026-11-10 à 16 51 32" src="https://github.com/user-attachments/assets/f3921d15-fdb7-4b08-8350-aa3b0d3692da" />

Nous attendions d'avoir une réponse icmp, ce qui confirme une connectivité IP. 
Le résultat obtenu, comme le montre l’image, montre que la machine  IP 8.8.8.8 a bien répondu au ping. Ce qui confirme que les pc du magasin disposent d’une connectivité IP correcte 

_**COUCHE TRANSPORT**_

Nous allons regarder une trace Wireshark , afin de voir si la connexion se fait bien entre le client et le serveur DHCP. Nous devrions voir les 4 échanges : Discover, Offer, Request,Ack (surnommé DORA).

<img width="900" height="600" alt="Capture d’écran 2026-11-10 à 17 01 09" src="https://github.com/user-attachments/assets/47bb7f74-c5cd-4ed0-90b3-54a3d65236ad" />


Le processus Dhcp a bien démarré et fonctionne a priori correctement : Vérifions. 
Nous pouvons voir que le serveur est accessible via le port 67, ce qui est correct. 
L’échange DORA comme je l’ai dit est présent donc la couche transport n’a pas de problème 
Essayons netstat -nltpu, cette commande elle ne retourne pas que le serveur DHCP fonctionne alors qu’il est visible dans la trace Wireshark 
Maintenant si nous regardons attentivement chaque option dans les étapes d’attribution du DHCP (DORA)

_**COUCHE APPLICATIVE**_

Si j’essaye d’utiliser dig 192.168.0.2 [www.google.com](http://www.google.com/), je rencontre une erreur de résolveur DNS. 
Nous savons donc maintenant que le problème vient potentiellement du résolveur DNS. 
Si nous regardons la configuration du dns dans Wireshark nous pouvons voir que l’adresse du serveur DNS et l’adresse du serveur DHCP

## 3. Identification du problème :

Pour donner suite à nos tests, nous avons vu que la couche réseau était fonctionnelle grâce à un ping. Cela veut dire que nous disposons d’une adresse ip. 
Ensuite dans la couche transport nous avons vu que le protocole DHCP fonctionnait normalement (DORA) 
Une fois arrivés à la couche applicative, nous avons essayé de joindre [www.google.com](http://www.google.com/) mais ce test-là ne fonctionnait pas. C’est donc du côté du résolveur DNS qu’il faut se pencher. Lorsque nous avons regardé dans Wireshark, le nom était bon, mais on peut s’apercevoir que l’adresse configurée est celle du serveur DHCP et non du DNS. Le DNS ne sait donc pas renvoyer en retour des réponses lorsqu’on le sollicite comme nous l’avons fait. Afin d’être sûr, j’ai aussi regardé et la configuration n’est pas correcte sur le pc.

## 4. Solution :
Le problème se résout normalement si nous changeons la configuration du dhcp (/etc/dhcp/dhcpd.conf), en plaçant la bonne adresse 192.168.0.2, a l'emplacement 'option domain-name-servers'. Et ensuite redémarrer celui afin que les pc ou autres machines soient mis au courant du changement 


Orthographe corrigée sur Grammarly.com

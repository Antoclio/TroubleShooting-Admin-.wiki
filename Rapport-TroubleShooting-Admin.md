# TroubleShooting Exercice 1 : 

* Auteur: Antonin Fonteyn
* Date: 10 novembre 2026
* Usage de l’IAG : Aucun

## **1. Bug Report :**

Depuis peu, les employés et la direction de WoodyToys n’arrivent plus à consulter Internet, sachant qu’un consultant extérieur est venu travailler sur le serveur DHCP.
 
-Nous démarrer tous les appareils 
-Nous lançons le serveur DHCP avec dhcp -d dans le répertoire /etc/dhcp/
-Nous lançons également le serveur DNS avec named -d  dans le répertoire /etc/bind/ 

## **2. Mise en place de test :**

_**COUCHE RESEAUX**_

Nous allons regarder la couche réseau : 
Afin de vérifier la connectivité à Internet , on effectue un ping a partir d'un pc se trouvant dans le réseaux. 

![alt](url)
<img width="1470" height="956" alt="Capture d’écran 2026-11-10 à 16 51 32" src="https://github.com/user-attachments/assets/f3921d15-fdb7-4b08-8350-aa3b0d3692da" />

Nous attendions d'avoir une réponse icmp, ce qui confirme une connectivité IP. 
Le résultat obtenu, comme le montre l’image, montre que la machine  IP 8.8.8.8 a bien répondu au ping. Ce qui confirme que les pc du magasin disposent d’une connectivité IP correcte 


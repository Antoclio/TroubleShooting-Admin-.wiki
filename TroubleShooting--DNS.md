# TroubleShooting  DNS -  Exercices 3 : 

* Auteur :  Antonin Fonteyn 
* Date :  25 Novembre 2026
* AI : 

# 1. Bug Report : 

* Retour utilisateur : le directeur de l'entreprise woodytoys se plaint de problèmes de connexion Internet et d'accès au services de l'entreprise ( environnement : woodytoys.lab). 

* LA reproduction du bug peut se faire sur le logiciel GNS 3 afin de realiser celui ci il faut : 
    1. Démarrer les différents appareils du réseau. 
    2. Démarrer le serveur DHCP grâce à la commande ```dhcpd -g``` dans le repertoire /etc/dhcp . 
    3. Démarrer le serveur DNS grâce à la commande ```named -g```dans le repertoire /etc/bind . 

L'ensemble du réseaux se trouve dans le réseaux 192.168.0.0/24

Voici le schéma de celui-ci : 

<img width="949" height="629" alt="Capture d’écran 2026-11-25 à 19 04 15" src="https://github.com/user-attachments/assets/2fd680e8-0ed7-4efe-9976-82d0c8348213" />

* Afin de visualiser le problème, si l'on essaye de joindre www.google.com grâce un ping, nous n'y arrivons pas. 

# 2. Collecte des symptômes : 

## Couche Réseaux : 

Afin de verifier la connectivité vers Internet un ping depuis un poste de travail ( direction ou atelier )  vers un hôtes hors du domaine. 

_commande utiliser :_ ```ping 8.8.8.8```

* Resultat attendu : réponse de message ICMP Echo Reply sans erreur : 
* Resultat obtenu : Réponse sans erreur, ce qui l'hôte distant répond . 

Nous savons donc que nous possédons une connectivité vers Internet.

```root@direction:/# ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=127 time=19.2 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=127 time=32.0 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=127 time=77.0 ms
64 bytes from 8.8.8.8: icmp_seq=4 ttl=127 time=16.8 ms
^C
--- 8.8.8.8 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3004ms
```
 




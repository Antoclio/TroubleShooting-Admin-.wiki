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

Voici le shema de celui-ci : 
<img width="949" height="629" alt="Capture d’écran 2026-11-25 à 19 04 15" src="https://github.com/user-attachments/assets/2fd680e8-0ed7-4efe-9976-82d0c8348213" />

 




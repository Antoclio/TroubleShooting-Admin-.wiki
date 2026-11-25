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

* Afin de visualiser le problème, si l'on essaye de joindre woodytoys.lab grâce un ping, nous n'y arrivons pas. 

# 2. Collecte des symptômes : 

## Couche Réseaux : 

Afin de verifier la connectivité vers Internet un ping depuis un poste de travail ( direction ou atelier )  vers un hôtes hors du domaine. 

_commande utiliser :_ ```ping 8.8.8.8```

* Resultat attendu : réponse de message ICMP Echo Reply sans erreur : 
* Resultat obtenu : Réponse sans erreur, ce qui l'hôte distant répond . 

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
**Conclusion** : Nous savons donc que nous possédons une connectivité IP. 

## Couche Transport : 

**Analyse d'une trace WireShark afin de voir si le DNS écoute sur le bon port** : 

_commande utiliser : ping google.com (couche applicative) & WireShark 

* Résultat attendu : ping google.com réussi et numero de port du dns sur écoute est 53.
* Resultat obtenu : ping réussi et trace Wireshark.  

```root@direction:/# ping www.google.com 
PING www.google.com (142.251.154.119) 56(84) bytes of data.
64 bytes from 142.251.154.119: icmp_seq=1 ttl=127 time=16.7 ms
64 bytes from 142.251.154.119: icmp_seq=2 ttl=127 time=21.9 ms
64 bytes from 142.251.154.119: icmp_seq=3 ttl=127 time=18.0 ms
64 bytes from 142.251.154.119: icmp_seq=4 ttl=127 time=18.3 ms
^C
--- www.google.com ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3001ms
```

<img width="1391" height="710" alt="Capture d’écran 2026-11-25 à 19 30 39" src="https://github.com/user-attachments/assets/f9c238b4-fe51-4fc5-b3d8-06e5732efded" />

Conclusion : 

1. Couche Applicative : Mon revolver DNS fonctionne correctement car mon pc direction arrive a joindre www.google.com 
2. Le port d'écoute de mon DNS est bien le 53, analyse grace a la trace Wireshark. 

**Analyse avec ```netstat -nltpu```** : 

Afin d'être sur du port d'écoute nous pouvons utiliser la commande ```netstat -nltpu``` : 

```root@resolver:~# netstat -nltpu
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name    
tcp        0      0 192.168.0.2:53          0.0.0.0:*               LISTEN      847/named           
tcp        0      0 192.168.0.2:53          0.0.0.0:*               LISTEN      847/named           
tcp        0      0 127.0.0.1:953           0.0.0.0:*               LISTEN      847/named           
tcp        0      0 127.0.0.1:953           0.0.0.0:*               LISTEN      847/named           
tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN      847/named           
tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN      847/named           
tcp6       0      0 ::1:953                 :::*                    LISTEN      847/named           
tcp6       0      0 ::1:953                 :::*                    LISTEN      847/named           
udp        0      0 192.168.0.2:53          0.0.0.0:*                           847/named           
udp        0      0 192.168.0.2:53          0.0.0.0:*                           847/named           
udp        0      0 127.0.0.1:53            0.0.0.0:*                           847/named           
udp        0      0 127.0.0.1:53            0.0.0.0:*                           847/named           
```

_conclusion_  : le port d'écoute de notre resolveur est bien le 53 . 







# TroubleShooting  DNS -  Exercices 3 : 

* Auteur :  Antonin Fonteyn 
* Date :  25 Novembre 2026
* AI : 

# 1. Bug Report : 

* Retour utilisateur : le directeur de l'entreprise woodytoys se plaint de problèmes de connexion Internet et d'accès au services de l'entreprise ( environnement : woodytoys.lab). 

* La reproduction du bug peut se faire sur le logiciel GNS 3 afin de realiser celui ci il faut : 
    1. Démarrer les différents appareils du réseau. 
    2. Démarrer le serveur DHCP grâce à la commande ```dhcpd -d``` dans le repertoire /etc/dhcp . 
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
_Conclusion_ : Nous savons donc que nous possédons une connectivité IP. 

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

_Conclusion_ : 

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

_Conclusion_  : le port d'écoute de notre resolveur est bien le 53 . 


## Couche Applicative : 

Nous avons vu juste avant avec mon test sur le port en écoute que la résolveur fonctionne correctement lorsque je veux joindre www.google.com. 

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

Jusqu’à présent, nous sommes sur que nous avons une connectivité IP, que notre revolver écoute sur le bon port : 53 , et que nous arrivons a faire une simple requête vers www.google.com. Dirigeons-nous vers le domaine de woodytoys.lab alors.  

Faisons un ping afin de voir si le domaine est joignable : 

_commande utiliser :_ ```ping woodytoys.lab```

* Réponse attendue : Nous devons obtenir des ICMP Echo Reply, ce qui montre qu'il n'y a pas d'erreur. 
* réponse obtenue : Nous obtenons un Name or Service not know

```root@direction:/# ping www.woodytoys.lab
ping: woodytoys.lab: Name or service not known
```

Analysons avec un trace Wireshark en plus. 

<img width="1407" height="693" alt="Capture d’écran 2026-11-25 à 20 34 21" src="https://github.com/user-attachments/assets/ecbc7dbd-782d-4c15-bd56-d8c1899028bb" />

Conclusion : Nous pouvons ici, dans les trames, que le lors du ping ou nous demandons le www.woodytoys.lab, le resolveur a effectuer une requête mais cela nous retourne No such Name .   

Nous voyons donc ici qu'il y a un problème, alors approfondissons du côté du SOA. Cela nous permettre de savoir ce qui se passe au niveau de la resolution du nom.  

Utilisation de ```dig @192.168.0.3 woodytoys.lab``` 

* Réponse attendue : il doit retourner que www.woodtoys.lab se résout au serveur www a l'adresse 192.168.0.4 
* Réponse obtenue : Nous obtenons bien ```www.woodytoys.lab.	86400	IN	A	192.168.0.4 ```. Ce qui dit que www.woodytoys.lab se résout bien dans le serveur www. 

```dig @192.168.0.3 www.woodytoys.lab

; <<>> DiG 9.18.30-0ubuntu0.20.04.2-Ubuntu <<>> @192.168.0.3 www.woodytoys.lab
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 31411
;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
;; WARNING: recursion requested but not available

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: d3b3d314ded8b090010000006b073bd4feaa7593ee2f8fb7 (good)
;; QUESTION SECTION:
;www.woodytoys.lab.		IN	A

;; ANSWER SECTION:
www.woodytoys.lab.	86400	IN	A	192.168.0.4

;; Query time: 1 msec
;; SERVER: 192.168.0.3#53(192.168.0.3) (UDP)
;; WHEN: Wed Nov 25 19:49:40 UTC 2026
;; MSG SIZE  rcvd: 90
```
Conclusion : le SOA peut donc être écarté de la cause car il renvoie bien au bon endroit pour la resolution de www.woodytoys.lab. 

Nous pouvons utiliser ```nslookup```afin de voir aussi ce qu'il se passe lors de la resolution. 

_commande utiliser_ : ```nslookup www.woodytoys.lab```

* Réponse attendue : la requête doit me renvoyer l'adresse ip du domaine www.woodytoys.lab. 
* Réponse obtenue : Nous obtenons une réponse comme quoi, le serveur ne trouve pas www.woodytoys.lab. 

```root@direction:/# nslookup www.woodytoys.lab
Server:		192.168.0.2
Address:	192.168.0.2#53

** server can't find www.woodytoys.lab: NXDOMAIN
```
 
Conclusion : Il doit y avoir un problème au niveau du domaine de www.woodytoys.lab car le serveur ne le trouve pas. 


Dernière Vérification dans le ```logs``` : 

_Commande utiliser_ : ```ping www.xoodytoys.lab``` et alors regarder dans les logs du resolver DNS ce qu'il se passe  

```26-Nov-2026 13:49:47.027 running
26-Nov-2026 13:53:06.290 network unreachable resolving './NS/IN': 2001:7fd::1#53
26-Nov-2026 13:53:06.290 network unreachable resolving 'lab/NS/IN': 2001:7fd::1#53
26-Nov-2026 13:53:06.290 network unreachable resolving './NS/IN': 2801:1b8:10::b#53
26-Nov-2026 13:53:06.290 network unreachable resolving 'lab/NS/IN': 2801:1b8:10::b#53
26-Nov-2026 13:53:06.290 network unreachable resolving './NS/IN': 2001:500:12::d0d#53
26-Nov-2026 13:53:06.290 network unreachable resolving 'lab/NS/IN': 2001:500:12::d0d#53
26-Nov-2026 13:53:06.290 network unreachable resolving './NS/IN': 2001:500:9f::42#53
26-Nov-2026 13:53:06.290 network unreachable resolving 'lab/NS/IN': 2001:500:9f::42#53
26-Nov-2026 13:53:06.290 network unreachable resolving './NS/IN': 2001:500:2f::f#53
26-Nov-2026 13:53:06.290 network unreachable resolving 'lab/NS/IN': 2001:500:2f::f#53
26-Nov-2026 13:53:06.291 network unreachable resolving './NS/IN': 2001:503:c27::2:30#53
26-Nov-2026 13:53:06.291 network unreachable resolving 'lab/NS/IN': 2001:503:c27::2:30#53
26-Nov-2026 13:53:06.291 network unreachable resolving './NS/IN': 2001:500:2::c#53
26-Nov-2026 13:53:06.291 network unreachable resolving 'lab/NS/IN': 2001:500:2::c#53
26-Nov-2026 13:53:06.291 network unreachable resolving './NS/IN': 2001:500:a8::e#53
26-Nov-2026 13:53:06.291 network unreachable resolving 'lab/NS/IN': 2001:500:a8::e#53
26-Nov-2026 13:53:06.291 network unreachable resolving './NS/IN': 2001:dc3::35#53
26-Nov-2026 13:53:06.291 network unreachable resolving 'lab/NS/IN': 2001:dc3::35#53
26-Nov-2026 13:53:06.291 network unreachable resolving './NS/IN': 2001:500:2d::d#53
26-Nov-2026 13:53:06.291 network unreachable resolving 'lab/NS/IN': 2001:500:2d::d#53
26-Nov-2026 13:53:06.291 network unreachable resolving './NS/IN': 2001:7fe::53#53
26-Nov-2026 13:53:06.291 network unreachable resolving 'lab/NS/IN': 2001:7fe::53#53
26-Nov-2026 13:53:06.291 network unreachable resolving './NS/IN': 2001:500:1::53#53
26-Nov-2026 13:53:06.291 network unreachable resolving 'lab/NS/IN': 2001:500:1::53#53
26-Nov-2026 13:53:06.291 network unreachable resolving './NS/IN': 2001:503:ba3e::2:30#53
26-Nov-2026 13:53:06.291 network unreachable resolving 'lab/NS/IN': 2001:503:ba3e::2:30#53
26-Nov-2026 13:53:06.328 network unreachable resolving 'www.woodytoys.lab/A/IN': 2001:7fe::53#53
26-Nov-2026 13:53:06.328 network unreachable resolving 'www.woodytoys.lab/AAAA/IN': 2001:7fe::53#53
26-Nov-2026 13:53:06.328 network unreachable resolving 'www.woodytoys.lab/A/IN': 2001:500:1::53#53
26-Nov-2026 13:53:06.329 network unreachable resolving 'www.woodytoys.lab/AAAA/IN': 2001:500:1::53#53
26-Nov-2026 13:53:06.329 network unreachable resolving 'www.woodytoys.lab/A/IN': 2001:503:ba3e::2:30#53
26-Nov-2026 13:53:06.329 network unreachable resolving 'www.woodytoys.lab/AAAA/IN': 2001:503:ba3e::2:30#53
```

Conclusion : Nous pouvons encore une fois faire un problème de resolution et que le serveur ne trouve pas le nom woodytoys.lab . 


# 3. Identification et description du problème : 

Rappelons nous de tous nos test : 

* La couche reseaux fonctionne correctement au niveau de la connectivité IP. 
* La couche transport ne possède pas de problème, que ce soir au niveau  du port sur écoute du DNS, de la communication vers un hôte distant
* Nous avons vu avec ```ping www.google.com``` que le resolveur fonctionne au niveau de requête DNS. 
* Cependant lorsque nous essayons d'atteindre le domaine ```www.woodytoys.lab``` , nous n'y arrivons pas car le serveur n'arrive pas a atteindre le domaine woodytoys.lab 

Allons culture le fichier de configuration de DNS : ```/etc/bind/named``` 

```                              
options {
        directory "/var/cache/bind";
        allow-recursion {
                        192.168.0.0/24;
                        127.0.0.1/32;
        };
        // Configure the IPs to listen on here.
        listen-on { any; };
        listen-on-v6 { none; };
        pid-file "/var/run/named/named.pid";
        allow-transfer { none; };
        dnssec-validation no;
};

zone "." IN {
    type hint;
    file "/usr/share/dns/root.hints";
};
```

Nous pouvons voir ici que la zone woodytoys.lab n'a pas été configurée sur le resolver.  

# 4. Proposition de solution : 

Le problème peut etre régler en ajoutant la zone du woodytoys.lab : 

``` 
zone "woodytoys.lab" IN {  
    type forward;  
    forwarders { 192.168.0.3; };  
	forward only;  
};
``` 

Ce qui nous donne un fichier de configuration : 

``` 
options {
        directory "/var/cache/bind";
        allow-recursion {
                        192.168.0.0/24;
                        127.0.0.1/32;
        };
        // Configure the IPs to listen on here.
        listen-on { any; };
        listen-on-v6 { none; };
        pid-file "/var/run/named/named.pid";
        allow-transfer { none; };
        dnssec-validation no;
};

zone "." IN {
    type hint;
    file "/usr/share/dns/root.hints";
};

zone "woodytoys.lab" IN {  
    type forward;  
    forwarders { 192.168.0.3; };  
	forward only;  
};
```

Maintenant si j'essaye de joindre www.woodytoys.lab, cela fonctionne : 

```root@direction:/# ping www.woodytoys.lab
PING www.woodytoys.lab (192.168.0.4) 56(84) bytes of data.
64 bytes from 192.168.0.4 (192.168.0.4): icmp_seq=1 ttl=64 time=4.37 ms
64 bytes from 192.168.0.4 (192.168.0.4): icmp_seq=2 ttl=64 time=0.822 ms
64 bytes from 192.168.0.4 (192.168.0.4): icmp_seq=3 ttl=64 time=0.901 ms
64 bytes from 192.168.0.4 (192.168.0.4): icmp_seq=4 ttl=64 time=0.542 ms
64 bytes from 192.168.0.4 (192.168.0.4): icmp_seq=5 ttl=64 time=0.893 ms
```

Les utilisateurs ont maintenant accès aa domaine woodytoys.lab






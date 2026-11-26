# Troubleshooting DNS Situation 1

* Auteur(s) : Yu Hongkun
* Date : 26 novembre 2026
* Usage des IAGs : Traduction, Correction orthographique + formulation du rapport (Gemini 4 Hydrogen)

## 1. Bug Report

* **Retour utilisateurs** : La direction signale des dysfonctionnements empêchant l'accès à Internet et/ou aux services internes de l'entreprise.

* **Le bug est reproductible en utilisant la simulation GNS3 fournie. Pour cela :**
  * Démarrer GNS3 et la VM associée avec une connectivité Internet active.
  * Démarrer les deux postes clients et les cinq serveurs.
  * Sur le serveur DHCP : lancer la commande "dhcpd -d" dans le répertoire /etc/dhcp/.
  * Sur le résolveur DNS et le autoritaire DNS : lancer la commande "named -g" dans le répertoire /etc/bind/.

Voici le schéma de l'infrastructure analysée avec son adressage IP :

<img width="616" height="512" alt="Capture d&#39;écran 2026-11-26 161911" src="https://github.com/user-attachments/assets/0332967d-343f-4a36-8c73-c9772e95ba59" />


* **Bug observé** : Pour mettre en évidence le bug, ouvrir une console sur le poste "direction" et simuler une navigation Web via : 
    * un "ping [www.google.com](http://www.google.com/)" : Le ping échoue.
    * un "ping [www.woodytoys.lab](http://www.woodytoys.lab/)" : Le ping échoue.

## 2. Collecte des symptômes

Nous procédons couche par couche : couche réseau, couche transport, puis couche applicative.

### Couche réseau

Pour vérifier la connectivité IP interne et externe, nous effectuons des `ping` depuis le poste client `direction` vers `8.8.8.8`, le résolveur (`192.168.0.2`) et le serveur DNS autoritaire(`192.168.0.3`).


=> **Output attendu** : Réception de messages ICMP Echo Reply sans perte de paquets.


=> **Output obtenu** :
```text
root@direction:/# ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=127 time=17.7 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=127 time=17.5 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=127 time=17.3 ms
64 bytes from 8.8.8.8: icmp_seq=4 ttl=127 time=17.5 ms
^C
--- 8.8.8.8 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3006ms
rtt min/avg/max/mdev = 17.291/17.499/17.728/0.156 ms


root@direction:/# ping 192.168.0.2
PING 192.168.0.2 (192.168.0.2) 56(84) bytes of data.
64 bytes from 192.168.0.2: icmp_seq=1 ttl=64 time=0.794 ms
64 bytes from 192.168.0.2: icmp_seq=2 ttl=64 time=0.174 ms
64 bytes from 192.168.0.2: icmp_seq=3 ttl=64 time=0.176 ms
64 bytes from 192.168.0.2: icmp_seq=4 ttl=64 time=0.210 ms
^C
--- 192.168.0.2 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3112ms
rtt min/avg/max/mdev = 0.174/0.338/0.794/0.263 ms


root@direction:/# ping 192.168.0.3
PING 192.168.0.3 (192.168.0.3) 56(84) bytes of data.
64 bytes from 192.168.0.3: icmp_seq=1 ttl=64 time=3.10 ms
64 bytes from 192.168.0.3: icmp_seq=2 ttl=64 time=0.308 ms
64 bytes from 192.168.0.3: icmp_seq=3 ttl=64 time=0.302 ms
64 bytes from 192.168.0.3: icmp_seq=4 ttl=64 time=0.240 ms
^C
--- 192.168.0.3 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3051ms
rtt min/avg/max/mdev = 0.240/0.987/3.099/1.219 ms
```

**Conclusion** : Le poste client direction dispose donc bien d'une connectivité IP fonctionnelle vers Internet et vers les deux serveurs DNS (resolver et soa). Le problème ne se situe pas au niveau de la couche réseau.



### Couche transport 

Nous vérifions si le service DNS (`named`) est bien à l'écoute sur le port 53 (UDP/TCP) sur les serveurs `resolver` et `soa` à l'aide de `netstat`.

=> **Output attendu** : Le processus `named` apparaît en écoute sur le port 53 (UDP et TCP) sur l'interface du serveur.


=>  **Output obtenu** :
```text
root@resolver:/etc/bind# netstat -nltpu
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name    
tcp        0      0 192.168.0.2:53          0.0.0.0:*               LISTEN      566/named           
tcp        0      0 192.168.0.2:53          0.0.0.0:*               LISTEN      566/named           
tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN      566/named           
tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN      566/named           
udp        0      0 192.168.0.2:53          0.0.0.0:*                           566/named           
udp        0      0 192.168.0.2:53          0.0.0.0:*                           566/named           
udp        0      0 127.0.0.1:53            0.0.0.0:*                           566/named           
udp        0      0 127.0.0.0:53            0.0.0.0:*                           566/named 

root@soa:/etc/bind# netstat -nltpu
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name    
tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN      569/named           
tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN      569/named                   
tcp        0      0 192.168.0.3:53          0.0.0.0:*               LISTEN      569/named           
tcp        0      0 192.168.0.3:53          0.0.0.0:*               LISTEN      569/named           
udp        0      0 192.168.0.3:53          0.0.0.0:*                           569/named           
udp        0      0 192.168.0.3:53          0.0.0.0:*                           569/named           
udp        0      0 127.0.0.1:53            0.0.0.0:*                           569/named           
udp        0      0 127.0.0.1:53            0.0.0.0:*                           569/named
```

Sur resolver (192.168.0.2, PID 566) comme sur soa (192.168.0.3, PID 569), named écoute bien sur les ports TCP 53 et UDP 53 sur les adresses locales et réseau. La couche transport est donc opérationnelle sur les deux serveurs DNS.

* On peut également vérifier avec une capture Wireshark (filtre `dns`) sur le lien entre `direction` et le switch qu'un échange UDP vers le port 53 part bien et revient sans blocage transport :

<img width="1137" height="122" alt="Capture d&#39;écran 2026-11-26 174147" src="https://github.com/user-attachments/assets/807090a8-1e33-48e3-8597-b9203c9d5699" />
<img width="515" height="386" alt="Capture d&#39;écran 2026-11-26 180515" src="https://github.com/user-attachments/assets/89dca616-36c1-4c69-908e-ac577d8198e6" />


Sur la capture, on voit la requête partir de `192.168.0.10` (port source 37409) vers `192.168.0.2` (port destination 53) en UDP, et la réponse revenir en moins d'une milliseconde (`0.000586 s`), sans message `ICMP Port Unreachable`.

**Conclusion** : La communication transport fonctionne donc bien.




### Couche applicative

Puisque les couches réseau et transport fonctionnent correctement, le problème se situe au niveau applicatif.

#### Vérification de la configuration du client

Avant d'incriminer les serveurs DNS, on vérifie vers quel résolveur pointe le poste `direction` :

```text
root@direction:/# cat /etc/resolv.conf
search woodytoys.lab
nameserver 192.168.0.2
```

Le client est bien configuré pour interroger le résolveur (`192.168.0.2`). Le problème ne vient donc pas de la configuration du poste client.

#### Test du résolveur DNS et du serveur autoritaire

On teste ensuite la résolution de noms avec `dig` depuis `direction`, d'abord vers le résolveur (`192.168.0.2`) pour un domaine interne et un domaine externe :

```text
root@direction:/# dig @192.168.0.2 www.woodytoys.lab

; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> @192.168.0.2 www.woodytoys.lab
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: REFUSED, id: 20866
;; flags: qr rd; QUERY: 1, ANSWER: 0, AUTHORITY: 0, ADDITIONAL: 1
;; WARNING: recursion requested but not available

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 2cf9dbdb2e082d8a010000006b086103b45c885ef1362fa3 (good)
; EDE: 18 (Prohibited)
;; QUESTION SECTION:
;www.woodytoys.lab.		IN	A

;; Query time: 1 msec
;; SERVER: 192.168.0.2#53(192.168.0.2) (UDP)
;; WHEN: Thu Nov 26 16:40:35 UTC 2026
;; MSG SIZE  rcvd: 80
```

```text
root@direction:/# dig @192.168.0.2 www.google.com

; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> @192.168.0.2 www.google.com
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: REFUSED, id: 29674
;; flags: qr rd; QUERY: 1, ANSWER: 0, AUTHORITY: 0, ADDITIONAL: 1
;; WARNING: recursion requested but not available

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: b6f9592e20e60e26010000006b08683862fc7ea338467a80 (good)
; EDE: 18 (Prohibited)
;; QUESTION SECTION:
;www.google.com.			IN	A

;; Query time: 1 msec
;; SERVER: 192.168.0.2#53(192.168.0.2) (UDP)
;; WHEN: Thu Nov 26 17:11:20 UTC 2026
;; MSG SIZE  rcvd: 77
```

Dans les deux cas, le résolveur répond avec un statut `REFUSED` (ce qui correspond au paquet `Refused` déjà observé dans la capture Wireshark) et indique `recursion requested but not available`. Il rejette donc toutes les requêtes venant de `direction`.

Pour vérifier que le serveur autoritaire `soa` (`192.168.0.3`) n'est pas en cause, on l'interroge directement pour `www.woodytoys.lab` :

```text
root@direction:/# dig @192.168.0.3 www.woodytoys.lab

; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> @192.168.0.3 www.woodytoys.lab
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 4674
;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
;; WARNING: recursion requested but not available

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 92426159546741bd010000006b08685108f96902a777d0b8 (good)
;; QUESTION SECTION:
;www.woodytoys.lab.		IN	A

;; ANSWER SECTION:
www.woodytoys.lab.	86400	IN	A	192.168.0.4

;; Query time: 4 msec
;; SERVER: 192.168.0.3#53(192.168.0.3) (UDP)
;; WHEN: Thu Nov 26 17:11:45 UTC 2026
;; MSG SIZE  rcvd: 90
```

Le serveur `soa` répond correctement (`NOERROR`) et renvoie bien `192.168.0.4`. Le problème est donc bien isolé au niveau du résolveur.

#### Analyse des logs du résolveur

En consultant les logs affichés par `named -g` sur `resolver` au moment des requêtes, on obtient les lignes suivantes :

```text
26-Nov-2026 17:16:34.097 client @0x7415581b3788 192.168.0.10#41406 (www.google.com): query (cache) 'www.google.com/A/IN' denied (allow-query-cache did not match)
26-Nov-2026 17:17:30.692 client @0x7415581b3788 192.168.0.10#46708 (www.woodytoys.lab): query (cache) 'www.woodytoys.lab/A/IN' denied (allow-query-cache did not match)
```

Les logs confirment exactement pourquoi `resolver` renvoie `REFUSED` : l'adresse IP du client (`192.168.0.10`) ne correspond pas à la règle `allow-query-cache`.

**Conclusion** : Le résolveur DNS (`192.168.0.2`) refuse les requêtes des clients du réseau local à cause d'une restriction d'accès sur le cache/la récursion.

## 3. Identification et description du problème

Faisons une synthèse des étapes de l'analyse :

* La connectivité IP (couche 3) et la communication UDP sur le port 53 (couche 4) fonctionnent normalement.
* Le poste client `direction` pointe bien vers `192.168.0.2` et le serveur autoritaire `soa` répond correctement.
* Le résolveur `192.168.0.2` renvoie `REFUSED` (`recursion requested but not available`) pour toute requête, et ses logs indiquent `denied (allow-query-cache did not match)` pour l'IP `192.168.0.10`.

**Hypothèse** : Dans la configuration de BIND sur le serveur `resolver`, le réseau local `192.168.0.0/24` n'est pas autorisé à effectuer des requêtes récursives ou à interroger le cache.

En consultant le fichier de configuration `/etc/bind/named.conf` sur `resolver`, on trouve ceci :

```text
options {
	directory "/var/cache/bind";
	allow-recursion {
			192.168.1.0/24;
			127.0.0.1/32;
	};
	// Configure the IPs to listen on here.
	listen-on { any; };
	listen-on-v6 { none; };
	pid-file "/var/run/named/named.pid";
	allow-transfer { none; };
	dnssec-validation no;
};
```

**MAUVAIS SOUS-RÉSEAU** dans la directive `allow-recursion`!!! 

La directive `allow-recursion` autorise le sous-réseau `192.168.1.0/24` au lieu du réseau local réel `192.168.0.0/24` (ce qui restreint également `allow-query-cache` par défaut dans BIND). L'origine du bug est confirmée.

## 4. Proposition de solution

Pour corriger le problème, il suffit de modifier le fichier `/etc/bind/named.conf` sur le serveur `resolver` en remplaçant `192.168.1.0/24;` par `192.168.0.0/24;` dans le bloc `allow-recursion` :

```text
	allow-recursion {
			192.168.0.0/24;
			127.0.0.1/32;
	};
```

Ensuite, on redémarre le service DNS sur `resolver` en relançant `named -g` dans `/etc/bind/`.

Pour valider que le bug est bien résolu, on reproduit depuis le poste `direction` les tests `ping` initiaux :

```text
root@direction:/# ping -c 2 www.woodytoys.lab
PING www.woodytoys.lab (192.168.0.4) 56(84) bytes of data.
64 bytes from 192.168.0.4 (192.168.0.4): icmp_seq=1 ttl=64 time=1.26 ms
64 bytes from 192.168.0.4 (192.168.0.4): icmp_seq=2 ttl=64 time=0.287 ms

--- www.woodytoys.lab ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1002ms
rtt min/avg/max/mdev = 0.287/0.774/1.261/0.487 ms

root@direction:/# ping -c 2 www.google.com
PING www.google.com (142.251.151.119) 56(84) bytes of data.
64 bytes from 142.251.151.119 (142.251.151.119): icmp_seq=1 ttl=127 time=17.6 ms
64 bytes from 142.251.151.119 (142.251.151.119): icmp_seq=2 ttl=127 time=15.4 ms

--- www.google.com ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1000ms
rtt min/avg/max/mdev = 15.376/16.492/17.608/1.116 ms
```

Les deux noms (`www.woodytoys.lab` et `www.google.com`) sont désormais correctement résolus et joignables. Les utilisateurs peuvent à nouveau accéder à Internet ainsi qu'aux services internes.
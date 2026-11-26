# Troubleshooting DNS Situation 1

* Auteur(s) : Yu Hongkun
* Date : 26 nomvembre 2026
* Usage des IAGs : Traduction, Correction orthographe + formulation du rapport (Gemini 4 Hydrogen)

## 1. Bug Report

* **Retour utilisateurs** : La direction signale des dysfonctionnements empêchant l'accès à Internet et/ou aux services internes de l'entreprise.

* **Le bug est reproductible en utilisant la simulation GNS3 fournie. Pour cela :** :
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

Pour vérifier la connectivité IP interne et externe, nous effectuons des `ping` depuis le poste client `direction` vers `8.8.8.8`, le résolveur (`192.168.0.2`) et le serveur autoritaire (`192.168.0.3`).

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

**Conclusion : Le poste client direction dispose donc bien d'une connectivité IP fonctionnelle vers Internet et vers les deux serveurs DNS (resolver et soa). Le problème ne se situe pas au niveau de la couche réseau.**



### Couche Transport : 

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

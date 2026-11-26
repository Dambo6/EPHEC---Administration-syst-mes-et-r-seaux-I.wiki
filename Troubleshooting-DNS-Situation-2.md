# Troubleshooting DNS Situation 2

* Auteur(s) : Yu Hongkun
* Date : 26 novembre 2026
* Usage des IAGs : Traduction, Correction orthographique + formulation du rapport (Gemini 4 Hydrogen)

## 1. Bug Report

* **Retour utilisateurs** : La direction signale des dysfonctionnements empêchant l'accès à Internet et/ou aux services internes de l'entreprise.

* **Le bug est reproductible en utilisant la simulation GNS3 fournie. Pour cela :**
  * Démarrer GNS3 et la VM associée avec une connectivité Internet active.
  * Démarrer les deux postes clients et les cinq serveurs.
  * Sur le serveur DHCP : lancer la commande `dhcpd -d` dans le répertoire `/etc/dhcp/`.
  * Sur le résolveur DNS et le serveur autoritaire DNS : lancer la commande `named -g` dans le répertoire `/etc/bind/`.

Voici le schéma de l'infrastructure analysée avec son adressage IP :

<img width="646" height="595" alt="Capture d&#39;écran 2026-11-26 193903" src="https://github.com/user-attachments/assets/a7b68169-21a8-4ab4-b685-e85a37c76712" />

* **Bug observé** : Pour mettre en évidence le bug, ouvrir une console sur le poste `direction` et simuler une navigation Web via :
  * un `ping www.google.com` : le ping réussit (`142.251.153.119`), l'accès à Internet et la résolution DNS externe fonctionnent.
  * un `ping www.woodytoys.lab` : le ping échoue avec l'erreur `Name or service not known`.



## 2. Collecte des symptômes

Nous procédons couche par couche : couche réseau, couche transport, puis couche applicative.

### Couche réseau

Le test initial vers `www.google.com` ayant déjà confirmé la connectivité vers Internet, nous vérifions la connectivité IP interne depuis le poste client `direction` vers le résolveur (`192.168.0.2`), le serveur autoritaire (`192.168.0.3`) et le serveur web (`192.168.0.4`).

=> **Output attendu** : Réception de messages ICMP Echo Reply sans perte de paquets.

=> **Output obtenu** :

```text
root@direction:/# ping -c 3 192.168.0.2
PING 192.168.0.2 (192.168.0.2) 56(84) bytes of data.
64 bytes from 192.168.0.2: icmp_seq=1 ttl=64 time=0.887 ms
64 bytes from 192.168.0.2: icmp_seq=2 ttl=64 time=0.316 ms
64 bytes from 192.168.0.2: icmp_seq=3 ttl=64 time=0.366 ms

--- 192.168.0.2 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2086ms
rtt min/avg/max/mdev = 0.316/0.523/0.887/0.258 ms

root@direction:/# ping -c 3 192.168.0.3
PING 192.168.0.3 (192.168.0.3) 56(84) bytes of data.
64 bytes from 192.168.0.3: icmp_seq=1 ttl=64 time=0.978 ms
64 bytes from 192.168.0.3: icmp_seq=2 ttl=64 time=0.261 ms
64 bytes from 192.168.0.3: icmp_seq=3 ttl=64 time=0.260 ms

--- 192.168.0.3 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2062ms
rtt min/avg/max/mdev = 0.260/0.499/0.978/0.338 ms

root@direction:/# ping -c 3 192.168.0.4
PING 192.168.0.4 (192.168.0.4) 56(84) bytes of data.
64 bytes from 192.168.0.4: icmp_seq=1 ttl=64 time=1.98 ms
64 bytes from 192.168.0.4: icmp_seq=2 ttl=64 time=0.420 ms
64 bytes from 192.168.0.4: icmp_seq=3 ttl=64 time=0.246 ms

--- 192.168.0.4 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2032ms
rtt min/avg/max/mdev = 0.246/0.882/1.980/0.779 ms
```



## 2. Collecte des symptômes

Nous procédons couche par couche : couche réseau, couche transport, puis couche applicative.

### Couche réseau

Le test initial vers `www.google.com` ayant déjà confirmé la connectivité vers Internet, nous vérifions la connectivité IP interne depuis le poste client `direction` vers le résolveur (`192.168.0.2`), le serveur autoritaire (`192.168.0.3`) et le serveur web (`192.168.0.4`).

=> **Output attendu** : Réception de messages ICMP Echo Reply sans perte de paquets.

=> **Output obtenu** :

```text
root@direction:/# ping -c 3 192.168.0.2
PING 192.168.0.2 (192.168.0.2) 56(84) bytes of data.
64 bytes from 192.168.0.2: icmp_seq=1 ttl=64 time=0.887 ms
64 bytes from 192.168.0.2: icmp_seq=2 ttl=64 time=0.316 ms
64 bytes from 192.168.0.2: icmp_seq=3 ttl=64 time=0.366 ms

--- 192.168.0.2 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2086ms
rtt min/avg/max/mdev = 0.316/0.523/0.887/0.258 ms

root@direction:/# ping -c 3 192.168.0.3
PING 192.168.0.3 (192.168.0.3) 56(84) bytes of data.
64 bytes from 192.168.0.3: icmp_seq=1 ttl=64 time=0.978 ms
64 bytes from 192.168.0.3: icmp_seq=2 ttl=64 time=0.261 ms
64 bytes from 192.168.0.3: icmp_seq=3 ttl=64 time=0.260 ms

--- 192.168.0.3 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2062ms
rtt min/avg/max/mdev = 0.260/0.499/0.978/0.338 ms

root@direction:/# ping -c 3 192.168.0.4
PING 192.168.0.4 (192.168.0.4) 56(84) bytes of data.
64 bytes from 192.168.0.4: icmp_seq=1 ttl=64 time=1.98 ms
64 bytes from 192.168.0.4: icmp_seq=2 ttl=64 time=0.420 ms
64 bytes from 192.168.0.4: icmp_seq=3 ttl=64 time=0.246 ms

--- 192.168.0.4 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2032ms
rtt min/avg/max/mdev = 0.246/0.882/1.980/0.779 ms
```

* Conclusion : Le poste client direction dispose d'une connectivité IP fonctionnelle vers Internet ainsi que vers les serveurs internes (resolver, soa et www). Le problème ne se situe pas au niveau de la couche réseau.
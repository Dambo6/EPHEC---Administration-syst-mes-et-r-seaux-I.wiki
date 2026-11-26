# Troubleshooting DNS Situation 2

* Auteur(s) : Yu Hongkun
* Date : 26 novembre 2026
* Usage des IAGs : Configuration d'un skill personnalisé à partir du modèle de rapport et de mon propre exemple de la Situation 1. J'ai ensuite fourni mes commandes, captures et étapes de résolution à l'IA pour m'aider à structurer, rédiger et corriger le rapport en français (Gemini 4 Hydrogen). Voir le compte-rendu détaillé en fin de document.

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

* **Conclusion**: Le poste client direction dispose d'une connectivité IP fonctionnelle vers Internet ainsi que vers les serveurs internes (resolver, soa et www). Le problème ne se situe pas au niveau de la couche réseau.


### Couche transport

Nous vérifions si le service DNS (`named`) est bien à l'écoute sur le port 53 (UDP/TCP) sur les serveurs `resolver` et `soa` à l'aide de `netstat`.

=> **Output attendu** : Le processus `named` apparaît en écoute sur le port 53 (UDP et TCP) sur l'interface réseau de chaque serveur (`192.168.0.2` et `192.168.0.3`).

=> **Output obtenu** :

```text
root@resolver:/etc/bind# netstat -ntlpu
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name    
tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN      567/named           
tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN      567/named                  
tcp        0      0 192.168.0.2:53          0.0.0.0:*               LISTEN      567/named           
tcp        0      0 192.168.0.2:53          0.0.0.0:*               LISTEN      567/named              
udp        0      0 192.168.0.2:53          0.0.0.0:*                           567/named           
udp        0      0 192.168.0.2:53          0.0.0.0:*                           567/named           
udp        0      0 127.0.0.1:53            0.0.0.0:*                           567/named           
udp        0      0 127.0.0.1:53            0.0.0.0:*                           567/named  

root@soa:/etc/bind# netstat -nltpu
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name          
tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN      569/named           
tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN      569/named                   
udp        0      0 127.0.0.1:53            0.0.0.0:*                           569/named           
udp        0      0 127.0.0.1:53            0.0.0.0:*                           569/named
```

* Sur `resolver` (`192.168.0.2`), `named` écoute bien sur les ports TCP 53 et UDP 53 de son interface réseau. En revanche, sur `soa` (`192.168.0.3`), named n'écoute que sur l'adresse de boucle locale (`127.0.0.1:53`) et pas sur `192.168.0.3:53`. Le serveur autoritaire ne peut donc pas recevoir de requêtes DNS provenant du réseau local.

Pour confirmer ce comportement au niveau du réseau, nous lançons une capture Wireshark (filtre `dns || icmp`) sur le lien entre `soa` et le switch, puis nous interrogeons directement `soa` depuis `direction` :

```text
root@direction:/# dig @192.168.0.3 www.woodytoys.lab
;; communications error to 192.168.0.3#53: connection refused
;; communications error to 192.168.0.3#53: connection refused
;; communications error to 192.168.0.3#53: connection refused

; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> @192.168.0.3 www.woodytoys.lab
; (1 server found)
;; global options: +cmd
;; no servers could be reached
```
<img width="1055" height="178" alt="Capture d&#39;écran 2026-11-26 200817" src="https://github.com/user-attachments/assets/5d561cc1-7c90-4d64-8cf2-d9fa401a2237" />
<img width="661" height="357" alt="Capture d&#39;écran 2026-11-26 200921" src="https://github.com/user-attachments/assets/e0b9b95b-e032-46e4-bc56-b75c133ab730" />

La capture Wireshark montre que chaque requête DNS envoyée par `192.168.0.10` vers `192.168.0.3` (UDP port destination 53) reçoit immédiatement un message `ICMP Destination unreachable` (`Port unreachable`)

**Conclusion** : Le serveur autoritaire `soa` rejette les requêtes DNS provenant du réseau au niveau de la couche transport, car le démon `named` n'écoute pas sur son interface réseau `192.168.0.3:53` (uniquement sur `127.0.0.1:53`). Le problème étant clairement identifié à la couche transport, il n'est pas nécessaire de poursuivre la collecte au niveau applicatif.



## 3. Identification et description du problème

Faisons une synthèse des étapes de l'analyse :

* La résolution DNS externe (`www.google.com`) et la connectivité IP (couche 3) vers tous les serveurs internes (`192.168.0.2`, `192.168.0.3`, `192.168.0.4`) fonctionnent normalement.
* Sur `resolver` (`192.168.0.2`), `named` écoute correctement sur le port 53 de son interface réseau.
* Sur `soa` (`192.168.0.3`), `netstat` montre que `named` écoute uniquement sur `127.0.0.1:53`, et Wireshark confirme que les requêtes DNS vers `192.168.0.3:53` reçoivent un `ICMP Port unreachable` (`connection refused`).

**Hypothèse** : Dans la configuration de BIND sur le serveur autoritaire `soa`, la directive d'écoute (`listen-on`) est restreinte à l'interface locale (`127.0.0.1`) au lieu d'inclure l'adresse réseau `192.168.0.3` (ou `any`).

En consultant le fichier de configuration `/etc/bind/named.conf` sur le serveur `soa`, on trouve ceci :

```text
options {
        directory "/var/cache/bind";
        allow-recursion {
	none;
        };
	recursion no;
        // Configure the IPs to listen on here.
        listen-on { 127.0.0.1; }; // ÉCOUTE LIMITÉE À LOCALHOST
        listen-on-v6 { none; };
        pid-file "/var/run/named/named.pid";
        allow-transfer { none; };
	allow-query {127.0.0.1; 192.168.0.0/24;};
};
```

Bien que la directive `allow-query` autorise le réseau local `192.168.0.0/24`, la directive `listen-on` limite l'écoute de `named` à `127.0.0.1`. Le serveur autoritaire n'écoute donc pas sur son interface réseau `192.168.0.3`, ce qui empêche le résolveur (`192.168.0.2`) d'obtenir les réponses pour la zone interne `woodytoys.lab`. L'origine du bug est confirmée.



## 4. Proposition de solution

Pour corriger le problème, il suffit de modifier le fichier `/etc/bind/named.conf` sur le serveur `soa` en remplaçant `listen-on { 127.0.0.1; };` par `listen-on { any; };` :

```text
        listen-on { any; };
```

Ensuite, on redémarre le service DNS sur `soa` (`pkill named` puis `named -g`). On redémarre également `named` sur `resolver` (ou on vide son cache avec `rndc flush`) afin de supprimer l'éventuelle entrée `NXDOMAIN` mise en cache négatif avant la correction.

Pour valider que le bug est bien résolu, on reproduit depuis le poste `direction` les tests `ping` initiaux ainsi qu'une requête `dig` :

```text
root@direction:/# ping -c 2 www.woodytoys.lab
PING www.woodytoys.lab (192.168.0.4) 56(84) bytes of data.
64 bytes from 192.168.0.4 (192.168.0.4): icmp_seq=1 ttl=64 time=0.265 ms
64 bytes from 192.168.0.4 (192.168.0.4): icmp_seq=2 ttl=64 time=0.189 ms

--- www.woodytoys.lab ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1002ms
rtt min/avg/max/mdev = 0.189/0.227/0.265/0.038 ms

root@direction:/# ping -c 2 www.google.com
PING www.google.com (142.251.154.119) 56(84) bytes of data.
64 bytes from 142.251.154.119 (142.251.154.119): icmp_seq=1 ttl=127 time=18.6 ms
64 bytes from 142.251.154.119 (142.251.154.119): icmp_seq=2 ttl=127 time=14.7 ms

--- www.google.com ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1002ms
rtt min/avg/max/mdev = 14.717/16.643/18.569/1.926 ms

root@direction:/# dig www.woodytoys.lab

; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> www.woodytoys.lab
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 25632
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: b450e07bb8c944d7010000006b088aec9df36cd957576ab1 (good)
;; QUESTION SECTION:
;www.woodytoys.lab.		IN	A

;; ANSWER SECTION:
www.woodytoys.lab.	86367	IN	A	192.168.0.4

;; Query time: 1 msec
;; SERVER: 192.168.0.2#53(192.168.0.2) (UDP)
;; WHEN: Thu Nov 26 19:39:24 UTC 2026
;; MSG SIZE  rcvd: 90
```

Les deux noms (`www.woodytoys.lab` et `www.google.com`) sont désormais correctement résolus et joignables, et la requête `dig` vers `192.168.0.2` renvoie bien le statut `NOERROR` avec l'adresse IP `192.168.0.4`. Les utilisateurs peuvent à nouveau accéder aux services internes ainsi qu'à Internet.



## Compte-rendu d'utilisation de l'IAG

* **Outil utilisé** : Gemini 4 Hydrogen, configuré avec un skill personnalisé mémorisant le modèle de rapport du cours ainsi que mon propre rapport rédigé pour la Situation 1.
* **Rôle de l'IAG** : Structuration et rédaction du rapport en français, traduction, correction orthographique et suggestions d'étapes de vérification à partir de mes propres tests, commandes et captures.
* **Note sur la langue** : Les prompts ci-dessous ont été initialement rédigés en chinois lors de mes échanges avec l'IAG, puis traduits en français pour ce compte-rendu.

### Des échanges (prompts traduits du chinois vers le français et réponses)

   * **Prompt + fichier .md de situation 1, ainsi que le template de rapport de troubleshooting home.md** : « Voici mon rapport de la Situation 1 et home.md comme référence de format. Pour la Situation 2, j'ai exécuté les tests initiaux sur `direction` : `ping -c 3 www.google.com` réussit (`142.251.153.119`), mais `ping -c 3 www.woodytoys.lab` échoue (`Name or service not known`). J'ai ensuite vérifié la couche réseau avec `ping` vers `192.168.0.2`, `192.168.0.3` et `192.168.0.4`, qui réussissent tous. Peux-tu rédiger le début du rapport en français et me dire quelle vérification faire ensuite ? »
   * **Réponse de l'IAG** : Rédaction des sections *1. Bug Report* et *Couche réseau* selon le format de la Situation 1, et suggestion de contrôler les ports DNS en écoute sur `resolver` et `soa` avec `netstat -nltpu`.

   * **Prompt** : « Voici les sorties de `netstat -nltpu` sur `resolver` et `soa` : sur `soa`, `named` n'écoute que sur `127.0.0.1:53` et pas sur `192.168.0.3:53`. J'ai aussi fait `dig @192.168.0.3 www.woodytoys.lab` (`connection refused`) et capturé le trafic avec Wireshark montrant des réponses `ICMP Destination unreachable (Port unreachable)`. Comme le problème est confirmé à la couche transport, peut-on passer directement à la vérification de la configuration sans faire de section *Couche applicative* ? »
   * **Réponse de l'IAG** : Confirmation qu'il est logique de s'arrêter à la couche transport puisque les requêtes n'atteignent pas la couche applicative, rédaction de la section *Couche transport* avec mes résultats, et proposition de vérifier `/etc/bind/named.conf` sur `soa`.

   * **Prompt** : « J'ai inspecté `/etc/bind/named.conf` sur `soa` et trouvé `listen-on { 127.0.0.1; };`. Voici le contenu du fichier, peux-tu rédiger la section d'identification du problème et les étapes de correction ? »
   * **Réponse de l'IAG** : Rédaction de la section *3. Identification et description du problème* et recommandation de remplacer la directive par `listen-on { any; };`, puis de redémarrer `named` sur `soa` et de retester depuis `direction`.

   * **Prompt** : « Après modification et redémarrage de `soa`, `dig @192.168.0.3 www.woodytoys.lab` répond bien `192.168.0.4`, mais `dig www.woodytoys.lab` via `resolver` renvoie toujours `NXDOMAIN` avec `a.root-servers.net.`. J'ai vérifié `/etc/bind/named.conf` sur `resolver` et la zone `forward` vers `192.168.0.3` est pourtant correcte. Pourquoi ? »
   * **Réponse de l'IAG** : Explication du mécanisme de cache négatif DNS sur `resolver` (qui avait mis en cache le `NXDOMAIN` lors des tests précédents) et suggestion de redémarrer `named` sur `resolver` (ou d'utiliser `rndc flush`).

   * **Prompt** : « Après avoir redémarré `named` sur `resolver`, `ping www.woodytoys.lab`, `ping www.google.com` et `dig www.woodytoys.lab` fonctionnent tous (`NOERROR`, `192.168.0.4`). Voici les sorties finales, peux-tu finaliser et exporter le rapport complet en Markdown ? »
   * **Réponse de l'IAG** : Rédaction de la section *4. Proposition de solution*, relecture orthographique et assemblage du fichier Markdown complet `troubleshooting_dns_situation_2.md`.
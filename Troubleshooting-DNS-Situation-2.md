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


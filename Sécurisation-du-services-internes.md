# Sécurisation du réseau interne

## Analyse des risques:

Pour le service interne, il existe divers risques pouvant mettre en péril les postes utilisateurs ou les services comme le partage de fichiers ou le DNS.

Voici une liste des risques les plus importants pour les employés:

-   Phishing: Les employés peuvent être exposés à des sites frauduleux essayant de voler leurs informations personnelles.

-   Les failles XSS: Le Cross Site Scripting permet aux pirates d'injecter des scripts dans des pages webs et ainsi d'exécuter des actions sur le pc de la victime.

Voici une liste des risques auxquels notre résolveur et notre SOA sont exposés:

-   Attaque DDOS: On pourrais être exposé à des attaques DOS ou DDOS sur le résolveur (pas le SOA car il ne sera pas exposé à internet).

-   Cache poisoning (ou DNS Spoofing): Cette méthode consiste à insérer des données erronées dans le SOA ou le résolveur d'un réseau et plus précisément dans sa cache. Ces informations pourraient mener à des sites frauduleux.

Pour le service de partage de fichiers, vu qu'il n'est pas accessible depuis l'extérieur, il n'y a pas vraiment de soucis de sécurité important à mettre en avant avec ce dernier.

-   Cependant on pourrait imaginer qu'un hackeur arrive à prendre le contrôle d'un poste employé et essaye d'accéder à divers fichiers partagés.

## Contres-mesures et bonnes pratiques:

### 1. Fail2Ban:

Les attaques DoS et DDoS peuvent être simplement contrées avec l'outil `Fail2Ban`.Voici comment l'installer:

1. Effectuer la commande `apt-get update` pour mettre à jour les paquets du service.
2. Ensuite effectuer la commande `apt-get install fail2ban`, ce qui va installer fail2ban.
3. Il y a également la possibilité de changer les paramètres de ce dernier dans le fichier `/etc/fail2ban/jail.local`. De base fail2ban s'occupe du ssh, et dans ce cas si cela ne nous intéresse pas. On peut donc le configurer pour d'autre services comme `bind9`.

    Voici comment procéder:

-   On va aller dans le fichier `/etc/fail2ban/jail.local` et trouver la configuration pour `[named-refused-udp]`. Pour cette dernière, on va mettre le paramètre `enabled` à true (il est normalement à false par défaut).
-   On va faire de même avec la configuration nommée `[named-refused-tcp]`.<br> Voici l'état de la configuration après avoir changé les deux paramètres:<br>

```
[named-refused-tcp]

enabled  = true
port     = domain,953
protocol = tcp
filter   = named-refused
logpath  = /var/log/named/security.log

[named-refused-udp]

enabled  = true
port     = domain,953
protocol = udp
filter   = named-refused
logpath  = /var/log/named/security.log
```

-   Pour finir, il existe également une ligne `ignoreip` qui se trouve dans [DEFAULT], qui va nousp ermettre d'indiquer les adresses ip de confiances des quelles on sait qu'il n'y a pas de danger (par exemple les adresses des postes client).

### **2. Samba**:

Pour sécuriser au mieux samba il faut mettre en place une identification avec un username et un password. On va donc modifier le fichier de configuration de samba `smb.conf` et accepter uniquement les connexions avec identification :
Il faut changer la ligne `guest ok = yes` à `no`, et la ligne `guest only = yes` à `no`.
Ainsi tous les utilisateurs devront préciser un identifiant et un mot de passe quand ils souhaoteront accéder à leurs dossiers et fichiers partagés.

On conseille également de garder la version de samba à jour. Pour cela il suffit d'effectuer un `apt-get install samba`. On peut également en vérifier sa version avec la commande `smbstatus` qui retourne diverses informations dont la version de samba.

Voici un exemple de retour:

```
Samba version 4.15.5-Ubuntu
PID     Username     Group        Machine                                   Protocol Version  Encryption           Signing
----------------------------------------------------------------------------------------------------------------------------------------
1028    nobody       nogroup      212.80.217.236 (ipv4:212.80.217.236:52512) SMB3_02           -                    -
1124    nobody       nogroup      5.44.41.226 (ipv4:5.44.41.226:56316)      SMB3_02           -                    -

Service      pid     Machine       Connected at                     Encryption   Signing
---------------------------------------------------------------------------------------------
IPC$         1124    5.44.41.226   Mon Jun  6 12:53:42 2022 UTC     -            -
IPC$         1028    212.80.217.236 Mon Jun  6 10:28:58 2022 UTC     -            -

No locked files

```

### **3. Réduire les accès au SOA interne**:

Pour sécuriser davantage le SOA interne, nous allons uniquement autoriser le résolveur interne à lui faire des requêtes. Pour cela, il suffit de changer la ligne `allow query = {}` on indique uniquement l'adresse du résolveur. Le principe étant que si un utilisateur doit utiliser le SOA, il le fait via une requête au résolveur et c'est ce dernier qui effectue la requête.

### **4. PROXY**:

Le proxy peut améliorer la sécurité des employés. En effet, ce dernier va prendre en charche toutes les requêtes vers internet pour diminuer le risque qu'encourent les postes employés sur internet.

On peut utiliser squid proxy comme serveur proxy. Voici le [lien](https://phoenixnap.com/kb/setup-install-squid-proxy-server-ubuntu) vers le tutoriel de configuration. Et [ici](https://www.serverlab.ca/tutorials/linux/administration-linux/how-to-configure-proxy-on-ubuntu-18-04/) celui pour la configuration des postes client.

### **5. Firewall**:

Il faut également penser à mettre à jour la configuration du firewall mise en place dans la sécurisation du prototype pour ouvrir le port 53 utilisé par le résolveur interne.

## Bibliographie:

### [1.](https://en.wikipedia.org/wiki/DNS_spoofing)

-   Titre: DNS spoofing
-   Auteur: Wikipedia
-   Date de réalisation: 15 mai 2022
-   Date de consultation: 06-06-2022

### [2.](https://ixnfo.com/en/configuring-fail2ban-for-bind9.html)

-   Titre: Configuring Fail2Ban for Bind9
-   Auteur: ?
-   Date de réalisation: 09-06-2018
-   Date de consultation: 06-06-2022

### [3.](https://www.serverlab.ca/tutorials/linux/administration-linux/how-to-configure-proxy-on-ubuntu-18-04/)

-   Titre: How to configure proxy settings on Ubuntu 18.04
-   Auteur: SHANE RAINVILLE
-   Date de réalisation: 26-04-2018
-   Date de consultation: 07-06-2022

### [4.](https://phoenixnap.com/kb/setup-install-squid-proxy-server-ubuntu

)

-   Titre: How to Set Up & Install Squid Proxy Server on Ubuntu 18.04
-   Auteur: Dejan Tucakov
-   Date de réalisation: 15-02-2019
-   Date de consultation: 07-06-2022

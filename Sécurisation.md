# Sécurisation du prototype

## Analyse des risques:

En utilisant des VPS pour simuler notre réseau d'entreprise, il y a quelques risques dont il faut être conscient. Voici une liste des failles ou des techniques pouvant nuire à nos serveurs distants.

1. **Attaque par bruteforce ou par dictionnaire:**<br>L'attaque type bruteforce est très répandue et est assez simple à mettre en oeuvre. Le principe est d'essayer un maximum de possibilités pour le mot de passe du VPS en se connectant pour arriver à avoir accès à ce dernier. Cette technique est longue mais peut s'avérer plutôt efficace avec le temps.<br><br>L'attaque par dictionnaire est plus subtile mais peut s'avérer plus efficace. Le principe est qu'au lieu d'essayer toutes les possibilités, on va utiliser des mots ou des combinaisons de mots qui existent. Cette technique est plus efficace dans le cas ou le mot de passe s'avère être une phrase ou un mot qui existe.<br><br>
2. **Attaque DoS (Attaque par déni de service)**:<br>
   Le principe est assez simple, il sagit d'inonder le vps de demande de connexion à fin de le rendre inaccessible et inutilisable.
3. **Utilisation du Nmap pour ensuite envoyer des données sur des ports sensibles**:<br>Le Nmap permet à l'attaquant de découvrir les ports qui sont ouverts sur notre vps et donc de pouvoir plus facilement cibler un service en particulier. [[10]](https://github.com/Pourbaix/ProjetAdminII/wiki/S%C3%A9curisation/_edit)

## Contres-mesures et bonnes pratiques:

### _Fail-2-Ban:_

Le but principal de fail-2-ban est de limiter fortement l'impact et l'efficacité des attaques bruteforce, par dictionnaire et DDOS. Ce service va bannir les adresses IP qui tentent de se connecter un grand nombre de fois dans un temps restreind.

Pour mettre en place Fail-2-Ban c'est très simple:

-   Faire un `apt-get install fail2ban` pour installer le service sur le vps.
-   Activer fail2ban avec la commande `service fail2ban enable` et lancer le avec celle-ci: `service fail2ban start`.
-   Il y a également possibilité de changer les paramètres de ce service dans `/etc/fail2ban/jail.conf`. Si jamais des changements sont effectués, il faut relancer le service avec la commande `service fail2ban restart`.

Si vous souhaiter évaluer l'efficacité de fail2ban il y a moyen de voire le nombre d'adresses bannies, pour le ssh par exemple, avec la commande `fail2ban-client status sshd` et également d'avoir un rapport détaillé dans le fichier `/var/log/fail2.log`.

Voici un exemple de rapport de fail2ban:

```
Status for the jail: sshd
|- Filter
|  |- Currently failed: 3
|  |- Total failed:     246982
|  `- File list:        /var/log/auth.log
`- Actions
   |- Currently banned: 2
   |- Total banned:     37515
   `- Banned IP list:   177.207.207.172 112.198.27.40`
```

### _SSH:_

Pour SSH plusieurs chôses sont recommandées:

1. **_Changer le port par défaut:_**[1](https://github.com/Pourbaix/ProjetAdminII/wiki/S%C3%A9curisation/_edit#bibliographie) Le port 22 pour ssh est bien connu, il est donc conseillé de le modifier pour rendre le travail des attaquants un peu plus complexe:<br><br>Pour ce la il suffit d'effectuer les manipulations suivantes:<br>- Il faut premièrement allez dans le fichier de configuration de SSH qui se trouve ici: `/etc/ssh/sshd_config`.<br>- Ensuite, il faut changer le port à la ligne `Port` qui devrait normalement être à la valeur 22, il vaut donc mieux le mettre à un autre port non-réservé comme le 47592 par exemple.<br>- Il faut finalement redémarrer le service ssh avec la commande `systemctl restart ssh` (ou si systemctl n'est pas installé: `service ssh restart`).<br><br>
2. **_Utiliser des clés ssh pour se connecter:_** [3](https://github.com/Pourbaix/ProjetAdminII/wiki/S%C3%A9curisation/_edit#bibliographie)Ce système est beaucoup plus sécurisant que celui du mot de passe. Le fonctionnement est plutôt simple mais extrêmement efficace pour sécuriser l'accès au VPS. Pour ce faire, il suffit de générer des paires de clés sur le vps (avec la commande `ssh keygen`) et de copier la clé privée sur votre ordinateur. Ensuite il faudra utiliser cette clé à chaque fois que l'on se connectera en ssh.<br><br>
3. **_Restreindre l'accès root via ssh:_** En effet, si une personne mal intentionnée venait à réussir à entrer dans le VPS il n'aurait pas les droits de Root ce qui limitera l'impact de l'intrusion. Pour cela rendez-vous dans le fichier `/etc/ssh/sshd_config` et il faut modifier la ligne suivante comme indiquée: `PermitRootLogin no`. Ensuite il est préférable de relancer ssh avec la commande `systemctl restart ssh` (ou si systemctl n'est pas installé: `service ssh restart`).<br><br>

### _Firewall:_
[2](https://github.com/Pourbaix/ProjetAdminII/wiki/S%C3%A9curisation/_edit#bibliographie)
Il est nécessaire de n'exposer que les ports utiles aux bons fonctionnements des services et cela est possible grâce au firewall. Il est également possible de restreindre, pour les ports exposés, les adresses IP qui peuvent y accéder.

1. **Vérifier si le firewall est actif:**<br>Pour cela il suffit de taper la commande `sudo ufw status`. Si cette dernière retourne le message suivant: `Status: inactive` , c'est qu'il vous faut activer le firewall avec la commande `sudo ufw enable`.

2. La première bonne pratique avec le firewall est de bloquer tous les ports non utilisés. Pour ce faire il faut d'abord lister les ports exposé avec la commande `netstat -nltp`. Ensuite si on observer des ports correspondant à des processus dont on a pas besion, il est possible de les bloquer avec la commande `ufw deny + n°port`

3. Ensuite, on peut également préciser des adresses Ip qui sont permises pour un certain port. Par exemple, si on sait que le port ssh ne sera accédé que par l'administrateur, on peut appliquer un 'filtre' pour autoriser uniquement son adresse IP sur ce port. Pour effectuer cette manipulation il faut utiliser la commande `ufw allow from + addr que l'on accepte + to port 22`

### **/!\ Gestion des secrets (mots de passe, clés, etc):**

Pour la gestion des données sensibles comme les mots de passes ou les clés, il faut impérativement les garder hors des environement publiques qui sont sur internet comme github par exemple.

Néanmoins, il faut que l'on puisse les utiliser lors de l'initialisation de conteneur docker avec les dockerfiles par exemple, il y a donc moyen de mettre en place un système de fichier d'environnement.

Pour les clés SSH, si un échange doit se faire, il se fait par clé usb afin de maximiser la sécurité lors de la transmition de la clé privée.


## Bibliographie:

### - [1](https://www.transip.eu/knowledgebase/entry/450-vps-security/):

Titre: VPS security

Auteur: transIp

Date de création: ?

Date de consultation: 12/05/2022

### - [2](https://www.digitalocean.com/community/tutorials/ufw-essentials-common-firewall-rules-and-commands):

Titre: UFW Essentials: Common Firewall Rules and Commands

Auteur: Mitchell Anicas et Erika Heidi

Date de création: 20 Août 2015

Date de consultation: 12/05/2022

### - [3](https://www.cyberciti.biz/faq/how-to-set-up-ssh-keys-on-linux-unix/)

Titre: How To Set up SSH Keys on a Linux / Unix System

Auteur: Vivek Gite

Date de création: 22 mars 2022

Sate de consultation: 13/05/2022
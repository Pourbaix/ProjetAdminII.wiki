# Sécurisation du prototype

## Analyse des risques:

En utilisant des VPS pour simuler notre réseau d'entreprise, il y a quelque risques dont il faut être conscient. Voici une liste des failles ou des techniques pouvant nuirent à nos serveurs distants.

1. **Attaque par bruteforce ou par dictionnaire:**<br>L'attaque type bruteforce est très répendue et est assez simple à mettre en oeuvre. Le principe est d'essayer un maximum de possibilités pour le mot de passe du VPS en se connectant pour arriver à avoir accès à ce dernier. Cette technique est longue mais peut s'avérée plutôt efficace avec le temps.<br>L'attaque par dictionnaire est plus subtile mais peut s'avérée plus efficace. Le principe est qu'au lieux d'essayer toutes les possibilités, on va utiliser des mots ou des combinaisons de mots qui existent. Cette technique est plus efficace dans le cas ou le mot de passe s'avère être une phrase ou un mot qui existe.
2. **Attaque DoS (Attaque par déni de service)**:<br>
   Le principe est asser simple, il sagit d'inonder le vps de demande de connection à fin de le rendre innaccessible et inutilisable.
3. **Utilisation du nmap pour envoyer des données sur des ports sensibles**:<br>Le nmap permet à l'attaquant de découvrir les ports qui sont ouverts sur notre vps et donc de pouvoir plus facilement cibler un service en particulier.

## Contres-mesures et bonnes pratiques:

### _Fail-2-Ban:_

Le but principal de fail-2-ban est de limiter fortement l'impact et l'efficacité des attaques bruteforce, par dictionnaire et DDOS. Ce service va bannir les adresses IP qui tentes de se connnecter un grand nombre de fois dans un temps restreind.

Pour mettre en place Fail-2-Ban c'est très simple:

-   Faire un `apt-get install fail2ban` pour installer le service sur le vps.
-   Activer fail2ban avec la commande `service fail2ban enable` et lancer le avec celle-ci: `service fail2ban start`.
-   Il y a également possibilité de changer les paramètres de ce service dans `/etc/fail2ban/jail.conf`. Ci jamais des changements sont effectués, il faut relancer le service avec la commande `service fail2ban restart`.

Si vous souhaiter évaluer l'efficacité de fail2ban il y a moyen de voire le nombre d'adresses bannies pour le ssh par exemple avec la commande `fail2ban-client status sshd` et également d'avoir un rapport détaillé dans le fichier `/var/log/fail2.log`. 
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

1. **_Changer le port par défaut:_** Le port 22 pour ssh est bien connu, il est donc conseillé de le modifier pour rendre le travail des attaquants un peu plus complexe:<br><br>Pour ce la il suffit d'effectuer les manipulations suivantes:<br>- Il faut premièrement allez dans le fichier de configuration de SSH qui se trouve ici: `/etc/ssh/sshd_config`.<br>- Ensuite, il faut changer le port à la ligne `Port` qui devrait normalement être à la valeur 22, il vaut donc mieux le mettre à un autre port non-réservé comme le 47592 par exemple.<br>- Il faut finalement redémarrer le service ssh avec la commande `systemctl restart ssh` (ou si systemctl n'est pas installé: `service ssh restart`).<br><br>
2. **_Utiliser des clés ssh pour se connecter:_** Ce système est beaucoup plus sécurisant que celui du mot de passe. Le fonctionnement est plutôt simple mais extrêmement efficace pour sécuriser l'accès au VPS. Pour ce faire, il suffit de générer des paires de clés sur le vps (avec la commande `ssh keygen`) et de copier la clé privée sur votre ordinateur. En suite il faudra utiliser cette clé à chaque fois que l'on se connectera en ssh.<br><br>
3. **_Restreindre l'accès root via ssh:_** En effet, si une personne mal intentionnée venait à réussir à entrer dans le VPS il n'aura pas les droits de Root ce qui limitera l'impacte de l'intrusion. Pour cela rendez-vous dans le fichier `/etc/ssh/sshd_config` et il faut modifier la ligne suivante comme indiqué: `PermitRootLogin no`. Ensuite il est préférable de relancer ssh avec la commande `systemctl restart ssh` (ou si systemctl n'est pas installé: `service ssh restart`).<br><br>

### _Firewall:_

Il est nécessaire de n'exposé que les ports utiles aux bon fonctionnements des services et cela est possible grâce au firewall. Il est également posssible de restreindre, pour les ports exposés, les adresses IP qui peuvent y accéder.

Par exemple pour le SSH, une fois le port changé, il faut également régler le firewall pour que uniquement l'adresse ip de l'administrateur puisse accéder au port. Comme cela la commande nmap ne détectera plus le port depuis les autres machines.
On peut appliquer cette méthode pour n'importe quel port.
Voici comment procéder:

https://www.transip.eu/knowledgebase/entry/450-vps-security/

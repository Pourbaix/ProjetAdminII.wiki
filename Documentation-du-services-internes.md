
#  Organisation des configurations

L'ensemble des fichiers de configuration se trouve [ici](https://github.com/Pourbaix/ProjetAdminII/tree/main/Services_Internes)

 **SOA_INTERNE**
On y trouve les fichiers suivants
* le fichier ```named.conf``` qui contient la configuration principale du serveur dns interne.
* le fichier ```resolv.conf``` qui contient l'adresse du Name server
* le fichier ```intranet.ephec-ti.be``` qui contient tous les ressources records de la zone interne.
* le fichier ```0.168.192.in-addr.arpa``` qui contient tous les ressources records de la zone reverse.


 **RESOLVEUR_INTERNE**

on y retrouve les fichiers suivants:
* le fichier ```named.conf``` qui contient la configuration principale du serveur.
* le fichier ```resolv.conf``` qui contient l'adresse du Name server



 **SMB**


ce répertoire contient tous les fichiers nécessaire au fonctionnement du système de fichiers partagés. on y retrouve donc:


* le fichier ```smb.conf``` qui contient la configuration principale de samba.

#  Maintenance
## Mise a jour des services
1. DNS INTERNE 

- Tout d'abord, pour savoir la version de bind actuellement installée, il faut entrer la commande
`named -v` (pour "named -version") sur le serveur.

``` 
# $ named -v

BIND 9.11.3-1ubuntu1.17-Ubuntu (Extended Support Version) <id:a375815>
``` 
Normalement on devrait avoir un résultat pareil

Afin d'éviter certains bugs, il est important de toujours avoir la version la plus récente du logiciel. si ce n'est pas le cas, il faudra alors exécuter les commandes suivantes:

-  `$ sudo apt-get update` pour mettre à jour les paquets de ubuntu.
- `$ sudo apt update bind`. pour mettre a jour le logiciel et ainsi obtenir la version la plus recente

Une fois BIND mis à jour, il faut relancer le processus du DNS, car la mise à jour de BIND arrête automatiquement les processus liés.
Pour ce faire, rien de plus simple, il suffit d'effectuer cette commande:

``` 
$ named -g 
``` 

1. SAMBA


Une mise à jour de SAMBA requiere les deux commandes suivantes:

```
$ sudo apt-get update && sudo apt-get upgrade
$ sudo apt-get upgrade samba  

```



## Modification des elements dans un service

1. **DNS**


Pour ajouter un nouveau sous réseau 

Dans le fichier named.conf du résolveurs, on ajoutera l'adresse ip du nouveau sous réseau dans la section suivante:

```
        allow-recursion {
                127.0.0.1/32;
				//Adresses des conteneurs des postes employés 
                192.168.1.0/24;
				192.168.2.0/24;
				192.168.3.0/24;
				192.168.4.0/24;
				192.168.5.0/24;
				192.168.0.0/24;
				176.96.231.186; // addr du vps service interne
        };
```

On oublie pas de redémarrer le serveur avec la commande `named -g`

1. **PARTAGE DE FICHIERS**£

AJOUTER UN NOUVEL UTILISATEUR DANS LA BASE DE DONNEES SAMBA

```sudo smbpasswd -a NOM UTILISATEUR (MOT DE PASSE) ```

A noter qu'on peut synchroniser les mots de passe linux et SMB en installant le paquets `libpam-smbpass`

CREER UN NOUVEAU PARTAGE

Dans le fichier smb.conf. on cree un nouveau partage dans la section suivante:
```
[user1]
    path = /home/share/user1
    read only = no
    browseable = no
    force create mode = 0660
    force directory mode = 2770
    valid users = @user1 @sambashare

[smbadmin]
    path = /home/share/smbadmin
    read only = no
    browseable = yes
    force create mode = 0660
    force directory mode = 2770
    valid users = @sambashare @smbadmin

```

on peut ensuite définir les opérations et les utilisateurs autorisées sur le partage. Et enfin redemarrer le serveur grace a la commande `service restart smbd`


# Troubleshooting

## consultation des logs

En cas de disfonctionnement, n'hésitez pas a consulter les logs dans le répertoire `/ var / log / bind` pour le serveur Dns et `/ var / log / samba` pour le partage de fichier ou encore vérifier la syntaxe des fichiers de configuration et des fichiers de zones grâce aux utilitaires tels que `named-checkconf` et `named-checkzone `

## utilisation de commandes
*  `dig` permet de faire des requêtes DNS sur un SOA. on peut également vérifier le fonctionnement de notre résolveur en lui passant l'adressé ip de ce dernier en paramètre.
*  `nmap` permet de faire un scan de port. on peut donc vérifier si les ports 53 (pour le Dns) et 139 (pour samba) sont ouverts. 
* `ping ` permet de vérifier la disponibilité d'un hôte.


# Erreurs frequentes

Ci dessous une liste non exhaustives de quelques erreurs qui reviennent très souvent:

* connexion interne momentanément interrompue
* Erreur de syntaxe dans les fichiers de configuration
* Mauvaise configuration du pare-feu
* Ne pas redémarrer le service après avoir modifier des éléments


| Description des symptômes | Description des problèmes | solutions | 
|---|---|---|
| serveurs indisponible| connexion internet momentanément interrompue | vérifier le routeur | 
|  serveur Dns indisponible | port 53 indisponible|  vérifier la configuration du pare-feu|
|  serveur partage de fichiers indisponible | port 53 indisponible|  vérifier la configuration du pare-feu|
 | serveur samba indisponible |  adresse IP du serveur incorrecte |  vérifier le fichier `sip.conf`| 
 | adresse sip introuvable| mauvais enregistrement de l'utilisateur| vérifier le fichier de configuration `users.conf`|
 |  appel interrompu |  mauvaise configuration des applications |  vérifier le fichier de configuration `extension.conf`|















# Organisation des configurations
L'ensemble des fichiers de configuration se trouve dans le répertoire voip [ici](https://github.com/Pourbaix/ProjetAdminII)

* Le fichier extensions.conf contenant les directives que devra exécuter le serveur
* Le fichier features.conf contenant des paramètres de fonctions, ici ce fichier permet la redirection.
* Le fichier sip.conf qui est le fichier de configuration général pour les canaux SIP Asterisk ,
* Le fichier users.conf dans lequel on definit les utilisateurs.
* Le fichier voicemail.conf permettant la configuration de la messagerie vocale d'Astérisk.

# Maintenance

## Modification des éléments du service

### Ajout d'un nouvel utilisateur

Dans le fichier `user.conf` on ajoutera un utilisateur en suivant le template ci dessous : 
```
[<numéro>](default_template)
fullname = nom_d'utilisateur_complet
username = nom utilisateur
mailbox = numero boite vocale
secret= <mot de passe>
context = <context> // contexte auquel il est rattaché

```
Pour supprimer un utilisateur du coup il suffit juste d'effacer la partie du fichier dans laquelle il est déclaré

### Creation / Modification d'un contexte

Pour ajouter un nouveau contexte, on ira dans le déclarer dans le fichier `extensions.conf` suivant le template suivant:
```
[<nom du contexte>]
exten => Numéro,Priorité, Applications ()

```

* Le mot clé « Exten => » marque le début d’une extension.
* Le numéro correspond au numéro de téléphone pris en compte par l’extension.
* La priorité définie l’ordre des actions de l’extension.
* L’application définit ce que le serveur va faire. 

     > Answer() : permet de décrocher l’appel


     > HangUp() : permet de raccrocher l’appel


     >  Dial(type/identifier,timeout) : permet de composer un numéro, avec un timeout en cas de non-réponse


     >  VoiceMail(user@context) : permet de joindre la messagerie de l’utilisateur spécifié


     >  VoiceMailMain(user@context) : permet de consulter la messagerie de l’utilisateur spécifié


     > Playback(sound-file) : permet de jouer un son


     > SetMusicOnHold(class) : permet de jouer une musique d’attente


     >  Goto(contexte,extension,priorité): permet de se rendre à un contexte précis, à une certaine extension, à une 
     certaine priorité

Ne pas oublier de taper la commande ` sip reload` pour redémarrer le serveur


## Mise a jour du service

les commandes suivantes permettent de voir la version d'Asterisk installée
```
asterisk -r
core show version

```

Pour une mise a jour d'asterisk, il faut taper les commandes suivantes:
```
$ cd ~/src/asterisk-complete/asterisk/1.8.<your version number>/
$ ./configure
$ make
$ make install

```

# Troubleshooting
### la syntaxe des fichiers

la commande `sip reload ` permet non seulement de recharger les modifications mais aussi elle affiche les erreurs présentes dans les fichiers de configuration

### consultatio des logs
En cas de disfonctionnement, il est tres recommandé de consulter les logs qui se trouvent dans le repertoire `var/log/asterisk`

### utilisation des commandes
* ´dig´ permet de faire une requete dns afin de savoir si le serveur asterisk est joignable.
* ` nmap ` permet de scanner les ports d'une machine et du coup vérifier si le port 5060 est ouvert.
* ` ping ` permet de teste la disponibilité" d'un hôte.
* `sip show users` pour verifier si un utilisateur a bel et bien été ajouté.
* ` show dialpan` permet d'afficher le plan de numérotation.


# Erreurs fréquentes

ci dessous une liste des erreurs les plus courantes:


| Description des symptômes | Description des problèmes | solutions | 
|---|---|---|
| serveur indisponible| connexion internet momentanément interrompue | vérifier le routeur | 
|  serveur indisponible | port 5060 non disponible|  vérifier la configuration du pare-feu|
 | serveur indisponible |  adresse IP du serveur incorrecte |  vérifier le fichier `sip.conf`| 
 | adresse sip introuvable| mauvais enregistrement de l'utilisateur| vérifier le fichier de configuration `users.conf`|
 |  appel interrompu |  mauvaise configuration des applications |  vérifier le fichier de configuration `extension.conf`| 







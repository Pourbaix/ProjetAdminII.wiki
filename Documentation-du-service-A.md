# Organisation des configurations 

Les fichiers de configuration du service DNS se trouvent [ici](https://github.com/Pourbaix/ProjetAdminII/tree/main/SOA%20EXTERNE). 

Ils ont organisés de la manière suivante : 

- Le fichier [l2-5.ephec-ti.be](https://github.com/Pourbaix/ProjetAdminII/blob/main/SOA%20EXTERNE/l2-5.ephec-ti.be) qui représente la zone externe de l'entreprise avec les différents Ressource Records disponibles.
- Le fichier [named.conf](https://github.com/Pourbaix/ProjetAdminII/blob/main/SOA%20EXTERNE/named.conf) qui est le fichier de configuration du SOA et qui lui donne ses directives.

## named.conf

### Configuration principale du SOA dans ```  option {}; ``` 

``` 
	directory "/etc/bind";

	listen-on { any; };
	listen-on-v6 { none; };

	allow-query { any; }; // On autorise n'importe quelle machine à faire une requête vers notre SOA.

	allow-transfer {
		none;
	};

	pid-file "/var/run/named/named.pid"; // Cette ligne précise le fichier dans lequel l'id du processus bind sera stocké.

	allow-recursion { none; }; // On accepte pas les requêtes récursives
	recursion no;
``` 

### Configuration des zones du SOA 

Plus loin dans le fichier vient la configuration des zones. Ces zones sont en fait les différentes parties de l'entreprise, 

c'est à dire:

- Une première zone pour les services internes

``` 
zone "intranet.ephec-ti.be"{
        type master;
        file "/etc/bind/intranet.ephec-ti.be";
};
``` 

- Une deuxième zone pour les services DMZ qui sont dit "externe"

``` 
zone "0.168.192.in-addr.arpa" IN {
        type master;
        file "/etc/bind/0.168.192.in-addr.arpa";
};

``` 

## Fichier de zone "l2-5.ephec-ti.be"

### Ce fichier peut être découpé en deux parties:

### - Configuration de la zone globale à proprement dit (l2-5.ephec-ti.be):

``` 

$TTL  604800
@        IN    SOA     ns.l2-5.ephec-ti.be. kouetcheu.ephec.be (
                                  2021060809         ; Serial
                                  43200      ; Refresh
                                  7100      ; Retry
                                  2419200     ; Expire
                                  86300 )    ; Negative Cache TTL
;
``` 

### - Configuration des autres services atteignables depuis internet:

On remarque que chaque service possède une ligne qui lui est dédié dans la configuration. Ces lignes sont appellés Ressource Records et indique pour chaque type de requête (NS, MX, A, AAA, etc) à quelle serveur correspond chaque adresse.

``` 
@           IN     NS      ns.l2-5.ephec-ti.be.
@           IN     MX      10 mail
;

ns          IN      A       176.96.231.186
b2b         IN      A       176.96.231.186
www         IN      A       176.96.231.186
mail        IN      A       176.96.231.186
sip         IN      A       176.96.231.186
_sip._udp.l2-5.ephec-ti.be. 86400	SRV	0	0	5060	sip
_sip._tcp.l2-5.ephec-ti.be. 86400	SRV     0	0	5060	sip
;

smtp        IN      CNAME    mail
imap        IN      CNAME    mail

;
``` 

# Maintenance

## Procédure pour mettre à jour le(s) logiciel(s) serveur

<Liste des commandes avec explication de chaque étape>

## Procédure en cas d'ajout d'un nouvel utilisateur

<Liste des commandes avec explication de chaque étape>

## Procédure en cas de départ d'un employé

<Liste des commandes avec explication de chaque étape>

## Procédure en cas d'ajout d'une nouvelle page web

<Liste des commandes avec explication de chaque étape>

# Troubleshooting

## Procédures et collecte d'information

Il existe plusieurs façons de trouver et résoudre des problèmes de fonctionnement: 

### Depuis l'extérieur du serveur:

- Utiliser la commande ["dig"](https://phoenixnap.com/kb/linux-dig-command-examples) pour tester des requêtes vers le dns et voir si tout les Ressources Records sont opérationnels.
- Utiliser la commande ["ping"](https://www.wikihow.com/Ping-in-Linux) pour tester l'adressage Ip sur le serveur DNS (couche 1 et 2)


### Depuis l'intérieur du serveur:

- Examiner les logs se trouvant dans "/var/log/bind" pour identifier un problème potentiel 
- Utiliser la commande ["ps -A"](https://www.geeksforgeeks.org/ps-command-in-linux-with-examples/) pour vérifier que le processus nommé "named" tourne bien sur le serveur
- Utiliser la commande ["netstat -nltpu"](https://www.howtogeek.com/513003/how-to-use-netstat-on-linux/) pour vérifier que le processus écoute bien sur le port 45 udp 

## Erreurs fréquentes

- Erreur de syntax dans les fichiers de configuration: il faut veiller à bien indenter le code, à bien fermer chaque accolade et ne pas oublier de ";".
- Erreur sur l'attribution du port pour le service DNS
- 






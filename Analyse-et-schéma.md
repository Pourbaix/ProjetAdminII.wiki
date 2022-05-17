# Modélisation du réseau
# Schéma du réseau :


![Schéma réseaux](https://github.com/Pourbaix/ProjetAdminII/blob/main/images/infrastruture%20reseaux.png)

# Schéma du prototype :

![ProtoSchéma drawio](https://user-images.githubusercontent.com/71372371/168826881-9d645e76-d289-41b7-a954-4f4fc89ba199.png)

# Explication du schéma :

## Nous avons choisi un modèle qui répartit nos services sur les trois VPS de cette manière:

### Zone de **services internes**: 

Géré par le **VPS 1**, cette zone contient tous les services internes et qui ne doivent pas être exposé à internet. On y retrouve: 

- Le **serveur de données** de l’entreprise pour stocker les données des employés, 
- Le serveur **SOA interne** qui sert au employés à résoudre les noms de domaines de l'entreprise,
- Le **résolveur** qui permettra aux employés de naviguer sur internet.

### Zone de services externes (DMZ):

Géré par le **VPS 2**, cette zone contient tous les services externes qui doivent être accessibles depuis internet pour les clients ou les employés.
Elle contient:

- Un **SOA publique** (ou ***NameServer***) permettant à n'importe qui en dehors du réseau interne de résoudre le nom de domaine de l'entreprise,
- Le **service de VoIP** qui autorisera des appels entrant et sortant pour les clients et les employés,
- Un **serveur Web** accessible par les clients et qui hébergera le site de l'entreprise,
- Un **serveur Mail** qui sera accessible de l'intérieur comme de l'extérieur par les employés de l'entreprise.

### Zone pour les pc de l’entreprise:

Géré par le **VPS 3**, cette zone contient:

- les différentes zones (compta, secrétariat, direction, etc) qui contiennent elles-mêmes les machines des employés qui doivent pouvoir accéder aux services internes et à internet.

## Adressage IP:

Nous avons définit un plan d'adressage assez simple pour nos trois subdivision (et donc nos trois VPS).

### Plan d'adressage:

### - VPS 1:

Il contient tous les serveurs de la zone interne et s'est vu attribuer le réseaux 192.168.1.0/24.

On y retrouve:
- Le SOA interne => 192.168.1.1, qui écoute sur le port 53 TCP et UDP.
- Le serveur samba => 192.168.1.4, qui écoute sur le port 139 et 445 en TCP et UDP.
- Le Résolveur => 192.168.1.3, qui écoute également sur le port 53 TCP et UDP.
- Une base de données => 192.168.1.2

### - VPS 3:

Il contient tous les zones internes de l'entreprise et s'est vu attribuer le réseaux 192.168.1.0/20.

"_Pourquoi une division en /20 ?_" => car ce VPS contient des "sous-zones" que l'on peut adresser plus facilement grâce au /20. Cela permet également d'envisager un agrandissement si nécessaire.

On y retrouve:
- La zone de compta => 192.168.2.0/24
- La zone de direction => 192.168.3.0/24
- La zone du secrétaria => 192.168.4.0/24
- La zone des commerciaux => 192.168.5.0/24
- La zone des ateliers et du hangar => 192.168.6.0/24

### - VPS 2:

Il contient tous les serveurs de services accessibles depuis l'extérieur et s'est vu attribuer le réseaux 192.168.0.0/24.

On y retrouve:
- Le SOA externe => 192.168.0.1, qui écoute sur le port 53/UDP.
- Le serveru Web => 192.168.0.4, qui écoute sur le port 443/TCP .
- Le serveur VoIP => 192.168.0.2, qui écoute également sur le port 5060 avec TCP et UDP.
- Le serveur Mail => 192.168.0.3, qui écoute sur le port 25/TCP pour smtp et potentiellement 143/TCP pour IMAP.

/!\ Chaque VPS à son port 22 d'ouvert car on s'y connecte en SSH.

Chaque serveur ou zone listé sera en fait un conteneur docker contenant la config du service ou de la zone.

# Explication des choix par rapport au prototypage :
Suite à une réflexion sur la structure de notre prototype, nous sommes conscients des différentes limites et possibilités qui nous font faces. En effet, l’usage de VPS et de docker présentes des avantages comme des inconvénients.

### Avantages :

- Docker nous offre une portabilité au niveau des configurations, c’est-à-dire qu’il est plutôt simple de déplacer nos configurations d’une machine à une autre grâce aux conteneurs.
- Les VPS  et le système de nom de domaine mis en places, nous permettent un partage des ressources et un réalisme plus poussé au niveau du networking.

### Désavantages :

- Il est bien entendu toujours plus réaliste de travailler sur des serveurs que sur des VPS, et le portage entre ces derniers peut poser quelques soucis. Notamment au niveau de l'adressage IP et de la résolution DNS qui doit être changée lors du portage.
- Un VPS ne pourra pas simuler toute l’entreprise. En effet, ses performances s’en verrai très affectées. Il est donc nécessaire de répartir les tâches entre les 3 VPS fournis à notre groupe.

### Les  configurations produites par notre prototypage seront-elles directement transposables ? 

Nous savons que certaines choses changeront entre notre réseau et celui du client: 

- Dans notre réseau de VPS, tout est « virtuel », stocké sur des conteneurs docker et ce n’est donc pas exactement la même chose que d’avoir des vraies configurations sur un vrai serveur physique. Les adresses IP notemmant changerons car chaque service aura une adresse propre dans le réseau d'entreprise, 
- Un exemple très concret se présente avec le service DNS externe par exemple. En effet, les fichiers de configs doivent êtres modifiés pour que la résolution DNS fonctionne correctement dans l'entreprise.

# Schéma du prototype :


![Schéma réseaux](https://github.com/Pourbaix/ProjetAdminII/blob/main/images/infrastruture%20reseaux.png)


# Explication du schéma :

## Nous avons choisi un modèle qui répartit nos services sur les trois VPS de cette manière:

### Zone de **services internes**: 

Géré par le **VPS 1**, cette zone contient tous les services internes et qui ne doivent pas être exposé à internet. On y retrouve: 

- Le **serveur de données** de l’entreprise pour stocker les données des employés, 
- Le serveur **SOA interne** qui sert au employés à résoudre les noms de domaines de l'entreprise,
- Le **résolveur** qui permettra aux employés de naviguer sur internet.

### Zone de services externes (DMZ):

Géré par le **VPS 3**, cette zone contient tous les services externes qui doivent être accessibles depuis internet pour les clients ou les employés.
Elle contient:

- Un **SOA publique** (ou ***NameServer***) permettant à n'importe qui en dehors du réseau interne de résoudre le nom de domaine de l'entreprise,
- Le **service de VoIP** qui autorisera des appels entrant et sortant pour les clients et les employés,
- Un **serveur Web** accessible par les clients et qui hébergera le site de l'entreprise,
- Un **serveur Mail** qui sera accessible de l'intérieur comme de l'extérieur par les employés de l'entreprise.

### Zone pour les pc de l’entreprise:

Géré par le **VPS 2**, cette zone contient:

- les différentes zones (compta, secrétariat, direction, etc) qui contiennent elles-mêmes les machines des employés qui doivent pouvoir accéder aux services internes et à internet.

## Adressage IP:

Nous avons définit un plan d'adressage assez simple pour nos trois subdivision (et donc nos trois VPS).

### Plan d'adressage:


![DiagramProtoIP drawio](https://user-images.githubusercontent.com/71372371/160097044-95bb306d-6b46-426d-99ea-cc4654e8b7cb.png)


### - VPS 1:

Il contient tous les serveurs de la zone interne et s'est vu attribuer le réseaux 192.168.16.0/24.

On y retrouve:
- Le SOA interne => 192.168.16.1, qui écoute sur le port 53 TCP et UDP.
- Le serveur de stockage de données => 192.168.16.2, qui écoute sur le port ?.
- Le Résolveur => 192.168.16.3, qui écoute également sur le port 53 TCP et UDP.

### - VPS 2:

Il contient tous les zones internes de l'entreprise et s'est vu attribuer le réseaux 192.168.0.0/20.

"_Pourquoi une division en /20 ?_" => car ce VPS contient des "sous-zones" que l'on peut adresser plus facilement grâce au /20. Cela permet également d'envisager un agrandissement si nécessaire.

On y retrouve:
- La zone de compta => 192.168.0.0/24
- La zone de direction => 192.168.1.0/24
- La zone du secrétaria => 192.168.2.0/24
- La zone des commerciaux => 192.168.3.0/24
- La zone des ateliers et du hangar => 192.168.4.0/24

### - VPS 3:

Il contient tous les serveurs de services accessibles depuis l'extérieur et s'est vu attribuer le réseaux 192.168.16.0/24.

On y retrouve:
- Le SOA externe => 192.168.17.1, qui écoute sur le port 53/UDP.
- Le serveru Web => 192.168.17.2, qui écoute sur le port 443/TCP .
- Le serveur VoIP => 192.168.17.3, qui écoute également sur le port 5060 avec TCP et UDP.
- Le serveur Mail => 192.168.17.4, qui écoute sur le port 25/TCP pour smtp et potentiellement 143/TCP pour IMAP.

/!\ Chaque VPS à son port 22 d'ouvert car on s'y connecte en SSH.

Chaque serveur ou zone listé sera en fait un conteneur docker contenant la config du service ou de la zone.



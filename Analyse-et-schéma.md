# Modélisation du réseau

Explication de comment le réseau WoodyToys est mis en place sur le prototype : Quel service sur quel VPS?  Pourquoi ? Comment les subnets sont représentés?  Quelles limitations existent au niveau du prototype? etc. 

# Explication des choix par rapport au prototypage :
Suite à une réflexion sur la structure de notre prototype, nous sommes conscients des différentes limites et possibilités qui nous font faces. En effet, l’usage de VPS et de docker présentes des avantages comme des inconvénients.

### Avantages :

- Docker nous offre une portabilité au niveau des configurations, c’est-à-dire qu’il est plutôt simple de déplacer nos configurations d’une machine à une autre grâce aux conteneurs.
- Les VPS  et le système de nom de domaine mis en places, nous permettent un partage des ressources et un réalisme plus poussé au niveau du networking.

### Désavantages :

- Il est bien entendu toujours plus réaliste de travailler sur des serveurs que sur des VPS, et le portage entre ces derniers peut poser quelques soucis.
- Un VPS ne pourra pas simuler toute l’entreprise. En effet, ses performances s’en verrai très affectées. Il est donc nécessaire de répartir les tâches entre les 3 VPS fournis à notre groupe.

### Les  configurations produites par notre prototypage seront-elles directement transposables ? 

Nous savons que certaines choses changeront entre notre réseau et celui du client: 

> Dans notre réseau de VPS, tout est « virtuel », stocké sur des conteneurs docker et ce n’est donc pas exactement la même chose que d’avoir des vraies configurations sur un vrai serveur physique.
> La transposabilité de notre prototype peut cependant être envisagée car chaque service et ses configurations seront stocké dans un conteneur qu’ils leurs est propre.

# Schéma du prototype :

![DiagramProto drawio](https://user-images.githubusercontent.com/71372371/158600953-76905439-c2bd-4bc9-99ae-a822e729b8f8.png)

# Explication du schéma :

## Nous avons choisi un modèle qui répartit nos services sur les trois VPS de cette manière:

### Zone de **services internes**: 

Géré par le VPS “ ”, cette zone contient tous les services internes et qui ne doivent pas être exposé à internet. On y retrouve: 

- Le **serveur de données** de l’entreprise pour stocker les données des employés, 
- Le serveur **SOA interne** qui sert au employés à résoudre les noms de domaines de l'entreprise,
- Le **résolveur** qui permettra aux employés de naviguer sur internet.

### Zone de services externes (DMZ):

Géré par le VPS “ ”, cette zone contient tous les services externes qui doivent être accessibles depuis internet pour les clients ou les employés.
Elle contient:

- Un **SOA publique** (ou ***NameServer***) permettant à n'importe qui en dehors du réseau interne de résoudre le nom de domaine de l'entreprise,
- Le **service de VoIP** qui autorisera des appels entrant et sortant pour les clients et les employés,
- Un **serveur Web** accessible par les clients et qui hébergera le site de l'entreprise,
- Un **serveur Mail** qui sera accessible de l'intérieur comme de l'extérieur par les employés de l'entreprise,

### Zone pour les pc de l’entreprise:

Géré par le VPS “ ”, cette zone contient:

- les machines des employés qui doivent pouvoir accéder aux services internes et à internet





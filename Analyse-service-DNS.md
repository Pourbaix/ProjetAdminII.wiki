# Besoins techniques

Le client a besoin d’assurer des communications d’une part entre les membres de l’entreprise et d’autre part entre les membres de l’entreprise et l’extérieur. Pour cela, nous mettrons donc sur place un serveur DNS externe qui se chargera de gérer les requêtes venant des utilisateurs externes 
à l'entreprise.
Etant donné que l'entreprise dispose d'un site Web. nous avons besoin qu'il soit accessible depuis l'extérieur; notre SOA EXTERNE contiendra donc des informations sur le serveur web qui hébergera le site web.
De même l'entreprise souhaite assurer les communications par courriel entre les membres de l'entreprise et l'extérieur; pour cela, notre SOA contiendra également les informations sur le serveur mail public de l'entreprise.


# Identification et comparaison des solutions possibles
* BIND
C’est un serveur DNS gratuit disponible, il dispose de toutes les fonctionnalités nécessaires tel que la récursivité (pour les requêtes vers Internet), l’autorité, la mise en cache pour de meilleures performances et une sécurité plus renforcée grace au DNSSEC. c'est également le serveur dns le plus utilisé au monde

* UNBOUND
Cet un serveur DNS gratuit disponible sous windows et linux. il qui agit principalement comme un résolveur récursif et il n'integre que partiellement la fonctionnalité faisant autorité

* Microsoft DNS
qui dispose de toutes les fonctionnalités de bind et bénéficie en plus d'une interface graphique. c'est un logiciel appartenant a Microsoft par conséquent il n'est donc pas gratuit et il est directement intégré a l'active directory

* Dnsmasq
c'est un serveur Dns gratuit qui tourne sur des environnement linux et macOS. il intègre donc l'aspect securit grâce au DNSSEC mais ne possede pas le mode récursif. a noter également qu'il intègre que partiellement la fonctionnalité faisant autorité et n'intègre pas du tout la fonctionnalité TSIG




## Choix, descriptif précis et justification de la solution
Pour notre infrastructure, nous avons besoin d'un SOA externe, nous avons décidé de travailler avec BIND9 car en plus d'être gratuit, il bénéficie d'un grand nombre de fonctionnalités dont l'autorité.  De plus il intègre le protocole DNSSEC qui rajoute une couche de sécurité a notre serveur, et il bénéficie d'une grande popularité, ce qui peut s'avérer très utile pour le monitoring et les bugs

## Eléments de configuration
1. installation de bind
1. modification du fichier de configuration comme serveur autoritaire
1. mise en place du fichier de zone
1. configuration de la délégation au niveau de la zone parent
1. démarrage du serveur bind

## schema reseaux
[schema reseaux](https://github.com/Pourbaix/ProjetAdminII/blob/main/images/infrastruture%20reseaux.png)

## Description du serveur
Le SOA EXTERNE : il écoutera sur le port 53 en udp. Et contiendra donc plusieurs Ressources records dont un de type NS pour le serveur responsable de la zone, un de type MX pour le serveur mail de la zone et bien évidemment des RR de types A pour les adresses ipv4 des serveurs autoritaires, mail, web et la voip .
Son rôle étant de recevoir les requêtes d’un utilisateur externe au réseau, pour des raisons de sécurité nous l’avons placer dans une DMZ afin de limiter les dégâts en cas d’intrusion


## sources utilisées:
* [Point 1 de la biblio](https://github.com/Pourbaix/ProjetAdminII/wiki/Bibliographie)
* [Point 2 de la biblio](https://github.com/Pourbaix/ProjetAdminII/wiki/Bibliographie)
* [Point 3 de la biblio](https://github.com/Pourbaix/ProjetAdminII/wiki/Bibliographie)





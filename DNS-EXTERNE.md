# Analyse DNS
### BESOINS TECHNIQUES
Le client a besoin d’assurer des communications d’une part entre les membre de l’entreprise et d’autres part entre les membres de l’entreprise et l’extérieur. pour cela nous mettrons donc sur place un serveur DNS externe qui se chargera de gérer les requêtes venant des utilisateurs externes a l'entreprise.
étant donné que l'entreprise dispose d'un site Web. nous avons besoin qu'il soit accessible depuis l'extérieur. notre SOA EXTERNE contiendra donc des informations sur le serveur web sur lequel est hébergé le site web
DE même l'entreprise souhaite assurer les communications par courriel entre les membres de l'entreprise et l'extérieur. pour cela, notre SOA contiendra également les informations sur le serveur mail public de l'entreprise.

### IDENTIFICATION ET COMPARAISON DES SOLUTIONS
Pour mettre en place tous ces différents serveurs, nous disposons d’un large éventail de logiciel parmi lesquels les plus connus sont :

* BIND
C’est un serveur DNS gratuit disponible, il dispose de toutes les fonctionnalités nécessaires tel que la récursivité (pour les requêtes vers Internet), l’autorité, la mise en cache pour de meilleures performances et une sécurité plus renforcée grace au DNSSEC. c'est également le serveur dns le plus utilisé au monde

* UNBOUND
Cet un serveur DNS gratuit disponible sous windows et linux. il qui agit principalement comme un résolveur récursif et il n'integre que partiellement la fonctionnalité faisant autorité

* Microsoft DNS
qui dispose de toutes les fonctionnalités de bind et bénéficie en plus d'une interface graphique. c'est un logiciel appartenant a Microsoft par conséquent il n'est donc pas gratuit et il est directement intégré a l'active directory

* Dnsmasq
c'est un serveur Dns gratuit qui tourne sur des environnement linux et macOS. il intègre donc l'aspect securit grâce au DNSSEC mais ne possede pas le mode récursif. a noter également qu'il intègre que partiellement la fonctionnalité faisant autorité et n'intègre pas du tout la fonctionnalité TSIG

### CHOIX ET JUSTIFICATION D’UNE SOLUTION
Au vu de toutes les solutions présentées plus haut, Pour notre projet, nous avons décidé de travailler avec BIND 9 car en plus d'être gratuit, il dispose de toutes les fonctionnalités dont nous avons besoin (mise en cache, récursivité, autorité , DNSSEC) pour mettre en place le DNS. De plus il bénéficie d'une grande popularité, ce qui peut être un avantage en cas d'erreur de configuration et de monitoring

source : https://linuxfr.org/forums/linux-general/posts/tout-sur-bind9#:~:text=Point%20forts%20%3A%20OpenSource%20%2F%2080%25,DNS%20monde%20sont%20en%20BIND)

SCHEMA DU RESEAU WOODYTOYS
schema reseau

### description du serveur .
Le SOA EXTERNE : il écoutera sur le port 53. Et contiendra donc plusieurs Ressources records dont un de type NS pour le serveur responsable de la zone, un de type MX pour le serveur mail de la zone et bien évidemment des RR de types A pour les adresses ipv4 des serveurs autoritaires, mail, web et la voip .
Son rôle étant de recevoir les requêtes d’un utilisateur externe au réseau, pour des raisons de sécurité nous l’avons placer dans une DMZ afin de limiter les dégâts en cas d’intrusion

### ETAPES DE REALISATION
1.installation de bind
2.modification du fichier de configuration comme serveur autoritaire
3.mise en place du fichier de zone
4.demarrage du serveur

### ETAT D'AVANCEMENT :
En cours

construction de l’image docker du SOA externe
déploiement sur le VPS

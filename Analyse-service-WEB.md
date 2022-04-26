# Besoins techniques
La vente des produits s’effectue uniquement en B2B (revendeurs). L’entreprise dispose d’un portail Web public présentant ses produits (www.woodytoys.be),
et d’un site de vente en ligne réservé aux revendeurs (b2b.woodytoys.be). Le
code source de ces trois sites est pré-existant, il s’agit d’un site statique en
HTML/CSS pour le site vitrine, et d’un site dynamique en PHP/MySQL
pour le site de vente en ligne.


### Eléments techniques  
* Mise en place d'une base de données MySQL pour sauvegarder les données
* Mise en place s'un serveur web qui devra hébergé le site web public et le site B2B et d'une application générant les pages web (PHP)
* Mise en place du site b2b.woodytoys.be
* Mise en place du site www.woodytoys.be

# Identification et comparaison des solutions possibles
on distingue plusieurs serveurs web parmi lesquelles les plus connus sont APACHE et NGNIX.

| CARACTERISQUES |APACHE|  NGNIX|
|     ---     |   ---	  |      ---	  |
|Fonction  | serveur web <br />  serveur Proxy	|   serveur web <br />  serveur proxy <br /> Email proxy <br /> load-balancer|  
| systeme d'exploitation | toutes les plateformes unix <br /> windows  	|  toutes les plateforme linux <br /> windows<br /> IBM AIX HP-UX  	|   
| Architecture logicielle |   basé sur processus/thread| basé sur les évènements	|   	
| contenus web statiques| oui	|  oui	|   	
| contenu web dynamique|  oui	|   non|
| HTTPS	| oui	| oui	|
| Virtual hosting	|   oui	| oui	|
| documentation|   tres fournie	|   unpeu moins fournie|
|Configuration |   par repertoire via .htaccess	|    limitée	|


## Choix, descriptif précis et justification de la solution
Au vu de toutes les caractéristiques présentées plus haut, on peut dire que clairement affirmer que ces solutions se valent largement. En effet, ces deux serveurs sont capables de gérer diverses charges de travail et de collaborer avec d’autres logiciels pour fournir un rendu web complet. la documentation et le monitoring etant des aspects incontournable de notre projet, nous avons choisi APACHE non pas parce que c'est le meilleur, mais parce qu'il dispose d'une documentation très fournie ce qui peut être un réel avantage dans la configuration, la rédaction de la documentation et le monitoring. De plus APACHE permet des configurations additionnelles grâce au notamment au .htaccess <br/>

Les sources peuvent être retrouvées entre le point 9 et 11 [ici](https://github.com/Pourbaix/ProjetAdminII/wiki/Sources-WEB) 

# ETAPES DE REALISATION 
les contraintes de réalisation etant l'utilisation d'une base de données mysql + le language php, nous mettrons donc en place une solution LAMP (Linux Apache Mysql Php).<br/>

Pour installer la solution, voici les étapes qu'il faudra suivre : 
- [ ] mettre a jour le système
- [ ] Installer APACHE et ses utilitaires
- [ ] configurer Apache:
1. choisir le profil apache secure pour n'ouvrir que le port 443 et y autorisé le traffic
1. creer les virtuals hosts
- [ ] Installer php:
1. Modifiez le fichier de configuration situé dans /etc/php/7.4/apache2/php.inipour activer davantage d'erreurs descriptives, la journalisation et de meilleures performances.
1. Créez le répertoire de journaux pour PHP
- [ ] installer et configurer le serveur MySQL:
1. supprimer l'acces anonyme
1. enlever l'acces root a distance
1. supprimer la base de donnée test et son acces
1. changer le mot de passe
1. Créez une nouvelle base de données et un utilisateur

- [ ] .installer et configurer PhpMyAdmin <br/>


Les sources peuvent être retrouvées au point 12 et 13 [ici](https://github.com/Pourbaix/ProjetAdminII/wiki/Sources-WEB) 

## Schema reseaux
[schema reseaux](https://github.com/Pourbaix/ProjetAdminII/blob/main/images/infrastruture%20reseaux.png)

## Description du serveur
Le web serveur : il écoutera sur le port 443 en tcp/udp. il hébergera donc le site vitrine www et site b2b . étant donné qu'il recevra les requetés venant de extérieur, nous l'avons placé pour des raisons de sécurité  dans une DMZ afin de limiter les dégâts en cas d’intrusion. 

toutes les sources peuvent être retrouvées [ici](https://github.com/Pourbaix/ProjetAdminII/wiki/Sources-WEB)
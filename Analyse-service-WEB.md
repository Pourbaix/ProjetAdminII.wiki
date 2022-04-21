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
on distingue plusieurs serveurs web parmi lesquelles les plus connus sont APACHE, NGNIX, LIGHTTPD.

| APACHE |LIGHTTPD|  NGNIX|
|     ---     |   ---	  |      ---	  |
|+Très populaire |  +léger 	|   	+léger|   	
|+ open source 	|+polyvalent   	|  +polyvalent 	|   
| +mise à jour régulières	|   +configuration facile	| +configuration facile 	|   	
| +multiplateforme|  +open source 	|  +virtual hosting 	|   	
| +flexible	|   +ssl support	|   +equilibrage de charge	|
| +HTTPS	| +HTTPS  	| +reverse proxy  	|
| +Virtual hosting	|   	| +evolutivité  	|
| +ssl suport	|   	|   	+HTTPS|
| - difficile a mettre en place|   	|   	|


## Choix, descriptif précis et justification de la solution

Suite à l'analyse, nous avons choisir APACHE pour sa grande popularité premièrement, ce qui est un réel avantage en cas de bug et pour finir grâce au Virtual hosting , nous pourrons hébergé ces deux sites sur un seul serveur, ce qui permet d'économiser des ressources.  

Pour installer la solution, voici les étapes qu'il faudra suivre : 

- [ ] Installer APACHE et ses utilitaires
- [ ] configurer Apache:
1. Adresses et ports
1. sécurité
1. virtuals hosts
- [ ] installer et configurer le serveur SFTP pour le transfert de fichiers
- [ ] installer et configurer le serveur MySQL
- [ ] .installer et configurer PhpMyAdmin 


toutes les sources peuvent être retrouvées [ici](https://github.com/Pourbaix/ProjetAdminII/wiki/Sources-WEB)
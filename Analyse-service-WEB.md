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
|---     |---	  |---	  |	|
|Très populaire |  léger 	|   	léger|   	
| open source 	|polyvalent   	|  polyvalent 	|   
| mise à jour régulières	|   configuration facile	|  facilement configurable 	|   	
| flexible	|   	|   	|   	


## Choix, descriptif précis et justification de la solution

Suite à l'analyse, nous préconisons la solution du NAS parce que <argument 1> et <argument 2>.  Le modèle XX avec des disques durs YY paraît particulièrement adapté au client parce que <argument 3> et <argument 4>.  Le NAS possède en plus un serveur web permettant de consulter les photos depuis l'extérieur du réseau domestique du client.  (etc.) 


## Eléments de configuration

Pour installer la solution, voici les étapes qu'il faudra suivre : 

- [x] Installer les disques durs dans les slots prévus. 
- [x] Connecter le NAS au réseau local et le démarrer.  Y accéder depuis le navigateur d'un autre poste via l'adresse xx.xx.xx.xx, et suivre la procédure d'installation. 
- [ ] Sur le PC du client, installer le logiciel ZZZZ pour permettre l'intégration du NAS à l'explorateur de fichiers
- [ ] ... 
- [ ] ... 
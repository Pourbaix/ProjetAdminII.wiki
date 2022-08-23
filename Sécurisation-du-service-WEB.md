# Identification des risques
parmi les types d'attaques auxquelles s'exposent un serveur web, nous pouvons citer:
* les attaques par **credential stuffing**: Ils utilisent les identifiants de connexion pour acceder aux comptes d'utilisateurs. Lorsque la tentative réussit, les assaillants peuvent mettre la main sur toutes sortes de données sensibles : coordonnées bancaires, adresses personnelles, numéros de téléphone, etc. Les données récupérées peuvent ensuite être utilisées pour commettre d'autres cybercrimes ou vendues sur le dark web.[[5]](https://www.globalsign.com/fr/blog/les-plus-grandes-menaces-pour-la-securite-web-surveiller-en-2021)

* **l'injection SQL**: C'est un type d'attaques sur une application web qui permet à un attaquant d'insérer des instructions SQL malveillantes pouvant potentiellement accéder a des données sensibles dans la base de données ou tout simplement supprimer les données déjà présentes.

* **les attaques DDoS**: ce type d'attaques consiste à rendre indisponible un serveur web en le surchargeant, soit par un grand nombre de sessions, ou de requêtes sur ce dernier. les attaquants mettent en place des botnets qui sont de vastes réseaux d'ordinateurs dit "zombie" et chaque zombie est programmé pour envoyer un grand nombre de requêtes au serveur.

* **les attaques XSS** consiste à insérer du code malveillant dans des sites web en apparence fiable. Une attaque XSS se produit quand des cybercriminels injectent un script malveillant dans le contenu du site Web ciblé, qui est ensuite inclus dans le contenu dynamique reçu par le navigateur de la victime. Il est impossible pour le navigateur de différencier les balises valides de celles du hacker et il se contente donc de les exécuter.[[6]](https://www.kaspersky.fr/resource-center/definitions/what-is-a-cross-site-scripting-attack)


* **Defacing** :  est une attaque dans laquelle des parties malveillantes pénètrent dans un site Web et remplacent le contenu du site par leurs propres messages. Les messages peuvent transmettre un message politique ou religieux, un blasphème ou tout autre contenu inapproprié qui embarrasserait les propriétaires de sites Web, ou un avis indiquant que le site Web a été piraté par un groupe de pirates spécifique.[[7]](https://www.imperva.com/learn/application-security/website-defacement-attack/)


# contre-mesures possibles
1. injection SQL
il s'existe plusieurs façon de prévenir ce type d'attaques:
* notamment la mise en place d'un pare feu d'application web
* la création de plusieurs comptes utilisateur pour la base de données afin que seuls les individus spécifiques et de confiance puissent accéder a la base de données.
*l'utilisation des procédures stockées a la place du sql dynamique
* l'utilisation des Framework ORM (object relational mapping)

2. credential stuffing
la principale défense à ce type d'attaque reste l'authentification multi facteur

3. DDoS
* Tout d'abord il est tres important de planifier les attaques DDoS à l'avance. Cela permet de réagir rapidement avant qu'elles commencent réellement a nuire au site web. Un plan de cybersécurité approprié comprend une liste de collègues qui s'occuperont de l'attaque. Il décrit également la manière dont le système priorisera les ressources pour maintenir la plupart des applications et des services en ligne, ce qui pourrait empêcher votre entreprise de planter.[[8]](https://cloudsecurityalliance.org/blog/2021/06/04/7-simple-but-effective-tactics-to-protect-your-website-against-ddos-attacks-in-2021/)
* face a ce type d'attaques la mise en place d'un load balancing peut être un bon moyen de s'en prémunir. Ainsi, en cas d'attaque, la redirection de ressources supplémentaires vers le site permet de le maintenir dans un état fonctionnel
* l'utilisation d'un pare feu pour application web est aussi très recommandé
* Passez au cloud. Bien que cela n'élimine pas les attaques DDoS, le passage au cloud peut atténuer les attaques. Le cloud a plus de bande passante que les ressources sur site

4. Les attaques XSS
pour limiter les failles XSS, les développeurs doivent adopter un certain nombre de bonnes pratiques à a savoir:
* Mettre à jour le logiciel de leur site Web et de leur serveur, pour éviter toute exploitation future des vulnérabilités susceptibles d'être visées par une attaque XSS.
* Rechercher les vulnérabilités des applications Web et appliquer les correctifs nécessaires.
* Veiller à ce que toutes les pages de leur site Web acceptant les entrées utilisateur et filtrent les entrées de code, comme le HTML et le JavaScript.
* De plus, il est crucial que vous désactiviez la prise en charge de HTTP TRACE sur tous les serveurs Web. Un attaquant peut voler des données de cookie via Javascript même lorsque document.cookie est désactivé ou non pris en charge par le client.[[9]](https://owasp.org/www-community/attacks/xss/) 
5. Defacing
*En limitant l'accès privilégié au site web, on réduit considérablement le risque qu'un utilisateur interne malveillant ou un attaquant avec un compte compromis puisse causer des dommages.
*L'utilisation de SSL/TLS qui permettent de crypter les communications avec les utilisateurs du site, empêchant ainsi les attaques de type MAN IN THE MIDDLE qui peuvent être utilisées pour modifier l'apparence du site


# Justification et contre-mesures mises en place pour le service Web

### HTTPS
la sécurisation du service web passe premièrement par la mise en place du https qui permet de chiffrer les communications entre un client et le serveur Grace à l'acquisition et l’installation d’un certificat TLS/SSL auprès d’une Autorité de Certification reconnue.

Pour mettre en place HTTPS nous suivrons les étapes suivantes: 

1. Activation du module ssl grâce a la commande:
```
sudo a2enmod ssl
```
2. Recharger les config:

```
sudo systemctl reload apache2
```

3. Installation de [certbot](https://certbot.eff.org/) qui nous permettra d'obtenir des certificats valides
```
sudo apt install python3-certbot-apache
```

4. Générer les certificats:
```
sudo certbot --apache
```
Cette commande générera également d'autres questions afin vérifier les domaines pour lesquels on fait la demande de certificat et la redirection automatique de http vers https.

### Accès a la DB
Premièrement restreindre l'accès root via ssh sur le serveur de base de données hébergeant la base de données :_** En effet, si une personne mal intentionnée venait à réussir à entrer dans le VPS il n'aurait pas les droits de Root ce qui limitera l'impact de l'intrusion. Pour cela rendez-vous dans le fichier `/etc/ssh/sshd_config` et il faut modifier la ligne suivante comme indiquée: `PermitRootLogin no`. Ensuite il est préférable de relancer ssh avec la commande `systemctl restart ssh` (ou si systemctl n'est pas installé: `service ssh restart`).<br><br>  [[10]](https://github.com/Pourbaix/ProjetAdminII/wiki/S%C3%A9curisation/_edit)

Controller l'accès a la base de données en elle même grâce a l'instructions suivante

1. Changez le nom d'utilisateur et le mot de passe root, gardez-les forts.
Le nom d'utilisateur par défaut de l'administrateur sur le serveur MySQL est "root".  un attaquant peut tenter d'accéder a ses autorisations . Pour rendre cette tâche plus difficile, il est important de renommer "root" en quelque chose d'autre et lui  fournir un mot de passe alphanumérique long et complexe.

Pour renommer le nom d'utilisateur de l'administrateur, utilisez la commande rename dans la console MySQL :

```
 RENAME USER root TO new\_user;
```
Pour modifier le mot de passe d'un utilisateur, utilisez la commande de ligne de commande suivante :

```
 SET PASSWORD FOR 'username'@'%hostname' = PASSWORD('newpass');
```
2. Accorder les permissions minimales aux différents utilisateurs

```
GRANT SELECT ON db_wt.* TO 'username'@'%hostname';
```

## Injection SQL

le site b2b.ephec-ti.be possédant des formulaires, Il est important de protéger la base de données des injections SQL pendant une insertions de données. Il existe de nombreuses fonctions en PHP permettant de se prémunir de ce type d'attaques telles que **mysqli_real_escape_string** ou **htmlSpecialChars** [[11]](https://codingstatus.com/how-to-prevent-sql-injection-in-php/#Way_to_Prevent_SQL_Injection_in_PHP). Ceci dit il est de la responsabilité du développeur de mettre en place ces pratiques 



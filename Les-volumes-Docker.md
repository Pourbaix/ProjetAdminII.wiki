# Les volumes docker

## Utilisation des volumes 

Le principal but des volumes Docker est d'amener de la persistance pour nos conteneurs. En effet, ils permettent de garder des données qui seraient normalement effacées lorsque l'on redémarre le conteneur ou qu'on le supprime.

Ces données que l'on veut sauvegarder sont en fait stockées dans un _File System_ virtuel appartenant au conteneur. Notre but est donc de sauvegarder ces données dans le _File System_ de l'hôte qui lui est physique. Pour cela on va créer un lien entre un dossier qui est présent sur la machine hôte et un dossier dans le conteneur.

Comme cela, quand le conteneur va écrire des données dans le dossier lié, les modifications seront aussi appliquées sur le dossier physique de notre machine. L'inverse est également possible, on peut écrire des données dans le dossier physique qui seront écrites dans le conteneur.

## Trois types de volumes:

Il existe trois types de volumes; les volumes dis volumes hôte ("Host Volumes"), les volumes dis volumes anonyme ("Anonymous Volumes") et les volumes nommés ("Named Volumes").

### Volumes hôte:

Ils sont définits avec la commande "docker run -v <host-url> <container-url>" et permmettent à l'utilisateur de choisir l'emplacement où les modifications seront stockée sur l'hôte. Dans la commande, on référence le dossier de l'hôte et le dossier qui est dans le conteneur.  


### Volumes anonymes:

Ils sont définits avec la commande "docker run -v <container-url>". Cette fois on ne précise pas le dossier de l'hôte mais on indique uniquement le dossier du conteneur que l'on souhaite cibler. Il existe bien un dossier sur l'hôte qui est lié, mais il est cette fois généré par Docker automatiquement. C'est pourquoi ils sont nommé "volumes anonymes" car on ne possède pas la références du dossier qui a été lié sur la machine hôte.

### Volumes nommés:

Il est définit comme les volumes anonymes sauf que l'on précise un nom qui identifie le dossier utilisé sur la machine hôte. Donc le dossier est toujours généré automatiquement par Docker mais est identifié par un nom.
 
## Quel volume choisi ?

Pour la configuration du service interne, nous avons choisis d'utiliser les volumes hôtes car ils nous permettent de choisir le lien de notre dossier se qui est avantageux pour nous car on peut donc utiliser les dossiers de notre projet qui sont sur git comme dossier partagé avec le conteneur.


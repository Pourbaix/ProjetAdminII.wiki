# Organisation des configurations 

Les fichiers de configuration du service DNS se trouvent [ici](https://github.com/Pourbaix/ProjetAdminII/tree/main/SOA%20EXTERNE). 

Ils ont organisés de la manière suivante : 

- Le fichier [l2-5.ephec-ti.be](https://github.com/Pourbaix/ProjetAdminII/blob/main/SOA%20EXTERNE/l2-5.ephec-ti.be) qui représente la zone de l'entreprise avec toutes les adresses des machines accessibles depuis l'extérieur.
- Le fichier [named.conf](https://github.com/Pourbaix/ProjetAdminII/blob/main/SOA%20EXTERNE/named.conf) qui est le fichier de configuration du SOA et qui lui donne ses directives.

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

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug : 

- Logs : Fichiers /X/Y/logs.log
- Procédure de test 1 : Taper la commande "...." pour tester la joignabilité du service.  Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.  
- Procédure de test 2 : Taper la commande "...." pour tester si le service répond XX à une requête YY.  Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.  

## Erreurs fréquentes

- Oubli de la configuration des ports UDP => le service n'est pas joignable
- Permissions incorrectes sur le fichier XXX  => La page demandée ne s'affiche pas
- ... 






## CONFIGURATION
toutes les étapes de configuration ont été décrites [ici](https://github.com/Pourbaix/ProjetAdminII/wiki/Analyse-service-DNS)

## ORGANISATION DES FICHIERS
l'ensemble des fichiers nécessaire a la configuration se trouve dans  [ce repertoire](https://github.com/Pourbaix/ProjetAdminII/tree/main/SOA%20EXTERNE). 
on a donc:
1. le dockerfile
```options {
    directory "/var/cache/bind";

    listen-on-v6 { none; }; #Le serveur n'écoute pas les requêtes depuis n'importe quelle interface en IPv6

    listen-on { any;}; #Le serveur écoute les requêtes depuis toutes les interfaces 

    dnssec-validation auto;
    allow-query  {any;}; #Autorise les requêtes depuis n'importe quelle interface

    allow-recursion { none; }; 
    recursion no; 
};

// ZONE EXTERNE
zone "l2-1.ephec-ti.be"{
        type master;
        file "/etc/bind/l2-1.ephec-ti.be";
};


        ```



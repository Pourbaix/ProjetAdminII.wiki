#  Identification des risques
Les principales types d'attaques auxquelles s'exposent les serveurs DNS sont:


1. **DNS Cache Poisoning** :Cette attaque vise a acheminer les utilisateurs vers des sites frauduleux. Par exemple, un utilisateur tape « gmail.com » dans un navigateur Web avec pour objectif d’aller consulter sa boîte email, Le DNS ayant été empoisonné, ce n’est pas la page gmail.com qui s’affiche mais une page frauduleuse choisie par l’attaquant. C'est donc une opportunité parfaite pour les attaquants de soutirer des informations sensibles telles que des mots de passes ou encore des informations bancaires.[[4]](https://blog.nameshield.com/fr/2017/09/06/3-attaques-dns-plus-communes-combattre/)

1. **Attaques DNS Flood** Un seul botnet aurait une capacité suffisante pour rendre inutile un serveur DNS normal. un attaquant crée un botnet avec de nombreux ordinateurs zombies. Chaque zombie est programmé pour envoyer plusieurs demandes d'accès à des ressources  web connues par le serveur DNS; l'idée étant de saturer ce dernier de requêtes afin qu'il ne puisse plus fonctionner.[[4]](https://blog.nameshield.com/fr/2017/09/06/3-attaques-dns-plus-communes-combattre/)

1. **Le spoofing** L'attaquant se met entre l'utilisateur effectuant une requête et le serveur. l'idée c'est de récupérer le numéro d’identification de la requête DNS. l'attaquant pourra donc envoyer au client une réponse erronée. Cela causera le fait que le client utilisera l’IP du pirate. [[5]](https://www.ionos.fr/digitalguide/serveur/securite/dns-spoofing/)

#  Contre-mesures contrant les risques identifiés

* parmi les méthodes permettant de se prémunir contre une attaque de type cache poisoning, nous avons la mise a jour régulière du programme, la réduction des temps TTL et la suppression régulière des caches DNS des machines locales et des systèmes réseau.

* pour lutter contre les attaques de type DNS flood, il est impératif de mettre en place DNSSEC qui est un protocole de sécurisation du DNS par authentification des serveurs. Le protocole crée une signature cryptographique unique stockée avec vos autres enregistrements DNS. il permet aussi de diminuer les risque d'attaques de type dns spoofing.

source : [[4]](https://blog.nameshield.com/fr/2017/09/06/3-attaques-dns-plus-communes-combattre/)



# Choix des contre-mesures et justification.
L'une des premières contre mesures mise en place est la mise à jour de notre système.
``` RUN apt-get update \
  && apt-get install -y \
  bind9 \
  bind9utils \
  bind9-doc 
```

**   Deuxiement etant donnée que nous ne disposons pas d'un serveur secondaire, nous allons bloquer tout transfert de zone vers un autre serveur
```
allow-transfer {
		none;
	};


```

* Comme mentionné plus haut, nous allons également mettre en place le DNSSEC grâce en ajoutant les instructions suivantes dans notre fichier de configuration named.conf:
```
dnssec-enable yes;
dnssec-validation auto;

```
* on va ensuite generer 02 clés
1. Key Signing Key(KSK)
```
dnssec-keygen -a RSASHA256 -b 2048 -f KSK l2-5.ephec-ti.be
```
2. Zone Signing Key(ZSK)
```
dnssec-keygen -a RSASHA256 -b 1280 l2-5.ephec-ti.be
```
* On crée un chemin vers les différentes clés dans le fichier de zone grâce a la directive
```
$include "CHEMIN VERS LA CLE KSK"
$include "CHEMIN VERS LA CLE ZSK"
```

on enfin on signe la zone avec la commande suivante:
```
dnssec-signzone -o l2-5.ephec-ti.be -N INCREMENT -t -k KSK_KEY /etc/bind/l2-5.ephec-ti.be ZSK_KEY

```
La commande ci dessus gênera un nouveau fichier de zone signé sous la forme NOM_FICHIER.signed. Pour fichier on ira  le référencer dans le fichier de configuration named.conf

Enfin la dernière étape consiste à envoyer un DS record au responsable de la zone. Pour cela on utilisera la commande suivante dans le répertoire contenant nos differentes clés:
```
dnssec-dsfromkey \
`grep -l key-signing *key`

```
cette commande renverra 02 DS records, on enverra donc la plus longue au responsable de la zone.

## Apercu des resultats
![](https://github.com/Pourbaix/ProjetAdminII/blob/main/images/secuDns.png)


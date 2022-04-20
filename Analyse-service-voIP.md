# Besoins techniques

Le client a une demande importante vis-à-vis du service VoIP.

En effet, depuis le cahier des charges, nous pouvons mettre en avant les besoins fonctionnels suivants:

- Tous les employés doivent disposer d'une boîte leurs permettant de recevoir des messages vocaux.

- L'adresse de contact de l'entreprise est contact@woodytoys.be.

- Tous les appels entrant doivent passer par le secrétaria.

Nous pouvons également mettre en avant les besoins techniques suivants:

- Le service DNS doit être fonctionnel.

- Un serveur doit être disponible pour y configurer le service VoIp.

- La connection entre les différents postes est opérationelle.

### Voici une liste exhaustive des postes VoIP disponibles:

1. Un poste pour les ouvriers (dans le hangar et dans leur atelier), qui leurs permettent de joindre les autres département de l'entreprise (en interne).

2. Un poste pour la secrétaire, qui sera muni d'un pc possédant un soft pour lui permettre de contacter n'importe qui.

3. Un poste pour le service comptable, avec un numéro pour les deux bureaux afin de contacter un des comptable le plus vite possible et un numéro spécifique par bureau. À noter que les comptables peuvent joindre l'extérieur et toute l'entreprise à l'exception du directeur.

4. Un poste pour les commerciaux, où ils disposerons d'un numéro leurs permettant de joindre l'extérieur et l'entreprise à l'exception du directeur. Il faut également prévoir qu'ils puissent utiliser leurs smartphones en déplacement via la téléphonie IP.

4. Finalement, mais pas des moindres, un poste pour le directeur, lui permettant de joindre tous les postes de l'entreprise ainsi que l'extérieur. À noter que sont numéro ne peut pas être join directement par les membres de l'entreprise, et doivent impérativement être redirigé par la secrétaire vers son bureau.


# Identification et comparaison des solutions possibles

## Explication de la VoIP et avantages:

En effet, avant de partir à la recherche de solutions voIp il faut comprendre ce qu'est la VoIP et qu'elle sont ses avantages comparé à la téléphonie classique.

VoIP, abrégé de Voice Over Internet Protocol, est un protocole permettant la transmission de voix sur des réseaux compatibles IP. Cette solution peut fonctionner aussi bien via internet que dans un réseaux intranet. 

### Comparaison VoIP vs Téléphonie classique:

| Technologie | Coûts de mise en place | Coûts de maintenance|  Type de données transmises 	|  Scalabilité	| Utilisation | Prix |
|---   |---	|---	|---	|---	|--- |--- |
| **VoIP** |   Faible	|   Bas	|   Données vidéos ou autre type de multimédias	|  Assez simple à mettre à l'échelle  | Ne peut pas être  utilisé sans connection internet| Permet de passer des appels gratuits à l'internationnal via internet |
| **Téléphonie calssique** |   Haut	|   Haut	|   Seulement la voix	|  Demande plus d'agrent pour agrandir	| Peut être utilisé sans connection internet | Pas d'appels gratuits permits |

Pour notre client la VoIp présente donc de nombreux avantages comparé à un système de téléphonie classique.

## Différentes solutions VoIP disponibles:

Voici les technologies trouvées après quelques recherches: 

### - A. Asterisk:

Asterisk est un logiciel PABX (Autocommutateur téléphonique privé) créé en 1999 par Mark Spencer. Ce logiciel est très utilisé dans les entreprises ou les call-centers et est à la base de nombreux autres logiciels de communication. Il offre une grande variété de possbilités avec des caractéristiques avantageuses pour notre client comme la possibilité de bloquer des appels et/ou de les forwarder (pour le secrétaria), mettre en place des musiques d'attente, etc. En bref une solution complète et intéressante pour notre client. Il est également bien documenté et possède une grosse communauté.

### - B. SIPfoundry:

Créé en 2004, SIPfoundry est l'un des principaux concurrent d'Asterisk. Il est assez customisable pour convenir au besoins du clients en proposant à peu près les mêmes fonctionnalitées qu'Asterisk. Il est totalement gratuit (pour sa configuration et son installation sur un serveur) mais propose des solutions payantes préconfigurées.


### - C. Elastix:

Créé en mai 2006, il est basé sur Asterisk et est complêtement gratuit. Il propose des fonctionnalités très interessantes dans une interface simple.

### sources:

[5 Best Free and Open Source VoIP Software](https://www.itfirms.co/best-voip-software/) - 20 Avril 2021 par un Admin de ITFIRMS

[VoIP Software The 10 Best Free and Open Source VoIP Software](https://www.goodfirms.co/blog/the-10-best-free-and-open-source-voip-software) - par Jemimah Rodriguez

[10 Best Free Open Source PBX Software Solutions](https://getvoip.com/blog/2016/09/23/best-open-source-pbx-software/) - 23 septembre 2016 par Matt Grech

[Compare the Top 10 Best Open Source PBX Software of 2022](https://www.voipreview.org/business-voip/best-open-source-pbx-software) - 2022 par ?

## Comparatif

### Dans ce comparatif nous avons mis en avant les besoins du client par rapport à la VoIP et nous avons également mis en avant la possibilité de faire passienter un appelant car si le directeur est occupé, il est bon de pouvoir faire passienter la personne souhaitant le contacter.

| Solution | Transmition d'appels (Call Forwarding)| Open-source | Documentation | Boite vocale | Call Parking (faire patienter) | Points Positifs - Négatifs|
|---   |---	|---	|---	|---	|--- |--- |
| Asterisk |  Oui | Oui |  Bien documenté (grosse communauté)	| Oui |  Oui | + Designé à la base pour Linux, extrêmement complet si jamais notre client veut ajouter des fonctionnalités - Interface un peu archaïque avec beaucoup d'informations |
| SIPfoundry | Oui | Oui | Moyen | Oui | Oui | + Complêtement gratuit, plusieurs solutions disponibles, assez complet |
| Elastix | Oui | Oui | Moyen | Oui | Non | + Offre une solution toute en un (mail + voIp + fax etc) - Moins complet que les deux autres|



## Choix, descriptif précis et justification de la solution:

Suite à notre analyse, nous choisissons Asterisk car cette solution répond parfaitement au besoins du client. De plus, il nous sera plutôt simple de l'implémenter car c'est la solution la plus complête et la mieux documentée. Sa communauté étant très imposante, il ne sera pas très dure de trouver une solution face à n'importe quel problème.

## Schéma réseau:

![infrastruture reseaux](https://user-images.githubusercontent.com/71372371/164057257-8fe71a67-aa18-4f55-80bf-25dcc5bfb40c.png)


Le service VoIp se situe donc dans la zone DMZ, car c'est un service accessible depuis l'exétrieur.

Typiquement deux ports sont exposés:
- le port 5004 est exposé pour transmettre le flux de données media,
- le port 5060 est exposé pour transmettre les signaux de signalisation.

## Eléments de configuration

- [ ] [Installer Asterisk sur le VPS](https://computingforgeeks.com/how-to-install-asterisk-pbx-on-ubuntu/),
- [ ] Comprendre la structure des fichiers de configuration,
- [ ] Configurer les éléments suivants:
- [ ] Les appels des membres de l'entreprise vers le directeur sont redirigés vers la secrétaire,
- [ ] La secrétaire peut rediriger les appels vers le directeur,
- [ ] Les appels de l'extérieur sont automatiquement redirigés vers la secrétaire,
- [ ] Chaque département peut communiquer avec les autres ,
- [ ] Chaque poste possède un URL SIP,
- [ ] Chaque employé possède une boîte vocale.


## Plan d'adressage téléphonique:

|SECTION|NUMERO|
|---- |---- |
|Hangar|100|
|Atelier|101|
|Compta global|200|
|Compta 1|201|
|Compta 2|202|
|Commerciaux|300|
|Secrétaria|400|
|Direction|500|
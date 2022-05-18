# Conventions et bonnes pratiques pour le repository

## Convention pour l'organisation des fichiers dans le repository:

Pour garantir une certaine facilité de navigation dans les fichiers de notre GitHub, nous avons créé une structure de dossiers assez intuitive. En effet, dans notre répository, on peut trouver un dossier pour chaque service. Cela rend la navigation plus simple quand on cherche un certain fichier de configuration, il suffit alors d'aller dans le dossier concernant le service du fichier recherché et dans la plupart des cas, il est trouvé très rapidement. 

Cependant, pour certain service (les plus imposant généralement), nous avons dû ajouter des sous-dossiers pour faciliter la recherche des fichiers. Prenons pour exemple le dossier `SERVICE INTERNE`. Ce service contient énormément de sous-services comme du partage de fichier, de la résolution de nom, un SOA et une DB. Si nous avions mis tous les fichiers de ces sous-services dans un seul et même dossier se serai la paguaille. C'est pour cela que nous avons créé des sous-dossiers dans le cas des plus gros services comme le service interne.

Dernièrement, cette organisation permet aussi de facilité la localisation des Dockerfile. En effet, ceux-ci sont stocké à la racine du dossier concernant leur service.

## Convention pour les fichiers de configuration des services:

Lors de la configuration des services, on essaye de respecter des conventions quand on crée ou édite des fichiers:

1. Commenter les fichiers de configuration pour que augmenter leurs compréhension.
2. Donner des noms logique et compréhensif aux fichiers (quand il n'y a pas de nomenclature pour ces derniers => noms des fichiers de zones DNS ou sites web).
3. Aérer et bien indenter le code.

# Workflow de développement

Explication + schéma de toutes les étapes depuis l'édition d'un fichier de configuration en local jusqu'au déploiement dans un container sur un VPS.

Lors de la configuration d'un service, beaucoup d'étapes sont à prendre en compte. Voici comment nous passons d'un fichier de configuration à un service déployé sur le VPS:



# Etat d'avancement et de fonctionnement du prototype par services

Voici pour chaque service, le niveau d'avancement:

## Service DNS : 

- Analyse: Terminée ✔️ 
- Configuration: Terminée ✔️ 
- Documentation: Terminée ✔️ 
- Sécurisation: **En cours** Problème avec le DNSSec ❌ 

## Service WEB: 

- Analyse: Terminée ✔️
- Configuration: *PAS PRISE EN COMPTE*
- Documentation: Terminée ✔️ 
- Sécurisation: **En cours** ❌ 

## Service Mail : 

❌ *SERVICE PAS PRIS EN COMPTE* ❌

## Service interne :

- Analyse: *PAS PRISE EN COMPTE*
- Configuration: **En cours** Finalisation avec l'installation des postes clients ❌
- Documentation: **En cours** ❌
- Sécurisation: *PAS PRISE EN COMPTE*  
 
## Service VoIP : 

- Analyse: ✔️ 
- Configuration: **En cours** ❌  
- Documentation: *PAS PRISE EN COMPTE*   
- Sécurisation: **Pas encore commencée** ❌ 

## Prototype :

- Analyse: ✔️ 
- Configuration: **En cours** ❌
- Documentation: **En cours** ❌ 
- Sécurisation: **En cours** ❌ 

# Organisation du travail

Description du mode de fonctionnement 

## Bilan 1 au XX/XX 

Qu'est ce qui fonctionne dans notre méthode de travail?  Qu'est ce qui ne fonctionne pas?  Que modifie-t'on pour la suite

## Bilan 2 au XX/XX 

Qu'est ce qui fonctionne?  Qu'est ce qui ne fonctionne pas?  Les mesures prises la dernière fois sont-elles efficaces?  Que modifie-t'on pour la suite

Etc.  


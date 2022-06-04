# Organisation des fichiers de configurations

Le dossier qui contient les configurations du service interne peut être apperçu dans le repository:

-   SOA EXTERNE
-   **Services_internes**
-   WEB
-   images
-   voip

Le dossier en lui-même est organisé de la manière suivante:

<ul>
<li><i>DB</i></li>
<li><i>POSTE</i></li>
<li><i>RESOLVEUR_INTERNE</i></li>
<li><i>SMB</i></li>
<li><i>SOA_INTERNE</i></li>
<li>docker-compose.yml<br></li>
</ul>

<p>> Dans le dossier <i>DB</i>, on trouve les fichiers de configuration pour la db du service WEB (nous n'allons donc pas nous y intéresser ici).</p>

<p>> Dans le dossier <i>POSTE</i>, on trouve un fichier Dockerfile qui est utilisé pour créer les conteneurs correspondants aux différents postes client.</p>

<p>> Dans le dossier <i>RESOLVER_INTERNE</i>, on trouve la configuration du résolveur du service interne et son fichier Dockerfile pour la création du conteneur.</p>

<p>> Dans le dossier <i>SMB</i>, on trouve les fichiers de configuration du conteneur de partage de fichiers ainsi qu'un dockerfile pour le créer.</p>

<p>> Dans le dossier <i>SOA_INTERNE</i>, on trouve la configuration du soa interne et son fichier Dockerfile pour la création du conteneur.</p>

<p>> On peut également trouver un fichier <b>docker-compose.yml</b>, qui va nous permetre de créer un réseau de conteneur en utilisant tous les dockerfiles qui se trouvent dans les dossiers.</p>

## Docker compose:

Voici notre fichier <i><b>docker-compose.yml</b></i> plus en détail:


```
version: "3.3"

services:
    soa-interne:
        build:
            context: 
                ./SOA_INTERNE
            dockerfile: 
                dockerfile
        networks:
            local_network:
                ipv4_address: 192.168.0.2    
        volumes:
            - ./SOA_INTERNE/named.conf:/etc/bind/named.conf
 
        container_name:
            soa-interne
            
    resolveur-interne:
        build:
            context: 
                ./RESOLVEUR_INTERNE
            dockerfile:
                dockerfile
        ports:
            - "53:53/tcp"
            - "53:53/udp"
        networks:
            local_network:
                ipv4_address: 192.168.0.3
        volumes:
            - ./RESOLVEUR_INTERNE/named.conf:/etc/bind/named.conf
        container_name:
            resolveur-interne
    partage-samba:
        build:
            context:
                ./SMB
            dockerfile:
                dockerfile
        ports:
            - "139:139"
            - "445:445"
        networks:
            local_network:
                ipv4_address: 192.168.0.4
        container_name:
            partage-samba
    atelier:
        build:
            context:
                ./POSTE
            dockerfile:
                Dockerfile
        networks: 
            atelier_network:
                ipv4_address: 192.168.1.2
        container_name:
            poste-atelier
            
    secretariat:
        build:
            context:
                ./POSTE
            dockerfile:
                Dockerfile
        networks: 
            secretariat_network:
                ipv4_address: 192.168.4.2
        container_name:
            poste-secretariat
                
    direction:
        build:
            context:
                ./POSTE
            dockerfile:
                Dockerfile
        networks: 
            direction_network:
                ipv4_address: 192.168.5.2
        container_name:
            poste-direction
            
    commerciaux:
        build:
            context:
                ./POSTE
            dockerfile:
                Dockerfile
        networks: 
            commerciaux_network:
                ipv4_address: 192.168.3.2
        container_name:
            poste-commerciaux
            
    compta:
        build:
            context:
                ./POSTE
            dockerfile:
                Dockerfile
        networks: 
            compta_network:
                ipv4_address: 192.168.2.2
        container_name:
            poste-compta
            
networks:
  local_network:
    ipam:
      driver: default
      config:
        - subnet: 192.168.0.0/24
  direction_network:
    ipam:
      driver: default
      config:
        - subnet: 192.168.5.0/24
  atelier_network:
    ipam:
      driver: default
      config:
        - subnet: 192.168.1.0/24
  compta_network:
    ipam:
      driver: default
      config:
        - subnet: 192.168.2.0/24
  commerciaux_network:
    ipam:
      driver: default
      config:
        - subnet: 192.168.3.0/24
  secretariat_network:
    ipam:
      driver: default
      config:
        - subnet: 192.168.4.0/24
```

Dans la partie services, on définit tous les conteneurs que l'on va construire. Pour chacun on précise le nom, on fournit la localisation du fichier Dockerfile correspondant, on indique une adresse ip (associée à un réseau) et pour certain on crée un volumes.

### Les volumes :

On utilise les volumes pour stocker les modifications qui sont faites sur les conteneurs. En effet,  les modificatio ne sont normalement pas enregistrées quand on change quelque chose dans un conteneur et qu'on le redémarre.

### Les networks :

Ici, on utilise les networks pour placer nos conteneurs dans des sortes d'environnement au niveau de leurs network. Ainsi, ddes conteneurs se trouvants dans le même network peuvent échanger des informations via leurs adresses ip.

La configuration des networks se trouve à la fin du dossier. ON y précise un nom pour chaque network (qui est référencé lors de la création des conteneurs) et une range d'adresse (ici en /24) dans laquelle on va piocher nos adresses pour nos conteneurs. 

Un point auquel il faut faire attention est que l'on ne peut pas utiliser la première adresse disponible normalement. Par exemple dans le réseau 192.168.0.0/24 l'adresse 192.168.0.1 est indisponible. Cette indisponibilité est due au fait que toutes les premières adresses des réseaux créés sont utilisées en interne par docker networks. Ces dernière ne sont donc pas alouable et cela peut mener à l'erreur 'Address already in use'.
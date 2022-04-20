## CONFIGURATION
toutes les étapes de configuration ont été décrites [ici](https://github.com/Pourbaix/ProjetAdminII/wiki/Analyse-service-DNS)

## ORGANISATION DES FICHIERS
l'ensemble des fichiers nécessaire a la configuration se trouve dans  [ce repertoire](https://github.com/Pourbaix/ProjetAdminII/tree/main/SOA%20EXTERNE). 
on a donc:
1. le dockerfile
```FROM ubuntu:bionic 
#image ubuntu

#mise a jour image et installation de bind9 
RUN apt-get update \
  && apt-get install -y \
  bind9 \
  bind9utils \
  bind9-doc 

# activation IPv4
RUN sed -i 's/OPTIONS=.*/OPTIONS="-4 -u bind"/' /etc/default/bind9

# copie des fichiers de configuration de la machine locale vers image docker
COPY named.conf /etc/bind/ 
COPY l2-5.ephec-ti.be /etc/bind/ 

#ouverture du port 53 en udp de image
EXPOSE 53/udp 

#demarrage du serveur dns 
CMD named -g


  ```

2.fichier de configuration
``````



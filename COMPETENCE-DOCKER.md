Tout au long du projet Docker a été un outils indispensable.


1. Construire l'image sur base d'un dockerfile
```
Docker build -t _NomImage _.
```
2. lancer un conteneur sur base d'un image créée

```
docker run -d -p_Port_contenair_e:_Port_hote_/_Protocole_de_transport_ _ NomImage_
```
3. en cas de problème on peut rentrer dans le conteneur grâce a la commande

```
docker exec -it contenairID /bin/bash
```
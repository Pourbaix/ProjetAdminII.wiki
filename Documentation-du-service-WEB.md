# Documentation du service web

## Organisation des configurations:

<br>

Les fichiers de configuration du service Web se trouvent [ici](https://github.com/Pourbaix/ProjetAdminII/tree/main/WEB).

Ils sont organisés de la manières suivante:

-   SITES_AVAILABLE:
      <ul>
          <li><a href="https://github.com/Pourbaix/ProjetAdminII/blob/main/WEB/SITES_AVAILABLE/site-dynamique.conf">site-dynamique.conf</a></li>
          <li><a href="https://github.com/Pourbaix/ProjetAdminII/blob/main/WEB/SITES_AVAILABLE/www.conf">www.conf</a></li>
      </ul>
-   WWW:
      <ul>
          <li><a href="https://github.com/Pourbaix/ProjetAdminII/tree/main/WEB/WWW/site_dynamique">site_dynamique</a></li>
            <ul>
                <li><a href="https://github.com/Pourbaix/ProjetAdminII/blob/main/WEB/WWW/site_dynamique/index.php">index.php</a></li>
            </ul>
          <li><a href="https://github.com/Pourbaix/ProjetAdminII/blob/main/WEB/WWW/index.html">index.html</a></li>
      </ul>
    <br>

Dans le dossier [SITES_AVAILABLE](https://github.com/Pourbaix/ProjetAdminII/tree/main/WEB/SITES_AVAILABLE) se trouvent les fichiers de configuration pour chaque site qui est hébergé dans notre serveur.

Dans le dossier [WWW](https://github.com/Pourbaix/ProjetAdminII/tree/main/WEB/WWW) se trouvent les fichiers de nos pages (html et php) qui seront envoyées au client pour afficher les pages web.
Dans ce dossier on trouve donc un site statique et un site dynamique. La principale différence est que le site dynamique charge des données depuis la DB ce qui veut dire que les données affichées aux clients peuvent varier et ne sont donc pas statiques.

On peut également trouver dans le dossier [Services_Internes/DB](https://github.com/Pourbaix/ProjetAdminII/tree/main/Services_Internes/DB) le fichier de configuration de la DB ([init.sql](https://github.com/Pourbaix/ProjetAdminII/blob/main/Services_Internes/DB/init.sql)). Ce fichier sert à créer quelques tables dans celle-ci et à y insérer quelques données de test.

## site-dynamique.conf

Dans ce fichier on retrouve la configuration pour le VirtualHosting du site dynamique. On utilise le VirtualHosting car nous dvons héberger deux sites web différents sur un même serveur.

## Maintenance:

<br>

### Procédure pour mettre à jour le logiciel serveur:

### Procédure en cas d'ajout d'un site:

## Troubleshooting:

<br>

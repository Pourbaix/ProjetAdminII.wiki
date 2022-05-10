# Documentation du service web

## Organisation des configurations:

<br>

Les fichiers de configuration du service Web se trouvent [ici](https://github.com/Pourbaix/ProjetAdminII/tree/main/WEB).

Ils sont organisés de la manière suivante:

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

Dans le dossier [WWW](https://github.com/Pourbaix/ProjetAdminII/tree/main/WEB/WWW) se trouvent les fichiers de nos pages (html et php) qui seront envoyés au client pour afficher les pages web.
Dans ce dossier on trouve donc un site statique et un site dynamique. La principale différence est que le site dynamique charge des données depuis la DB ce qui veut dire que les données affichées aux clients peuvent varier et ne sont donc pas statiques.

On peut également trouver dans le dossier [Services_Internes/DB](https://github.com/Pourbaix/ProjetAdminII/tree/main/Services_Internes/DB), le fichier de configuration de la DB ([init.sql](https://github.com/Pourbaix/ProjetAdminII/blob/main/Services_Internes/DB/init.sql)). Ce fichier sert à créer quelques tables dans la base de données et à y insérer quelques données de test.

## site-dynamique.conf

```
<VirtualHost *:80>
        ServerAdmin mi.pourbaix@students.ephec.be
        ServerName b2b.l2-5.ephec-ti.be
        DocumentRoot /var/www/site-dynamique/

    <Directory />
        Options FollowSymLinks
        AllowOverride all
    </Directory>

    <Directory /var/www/site-dynamique/>
        Options Indexes FollowSymLinks MultiViews
        AllowOverride all
        Order allow,deny
        allow from all
    </Directory>

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined

</VirtualHost>
```

Dans ce fichier on retrouve la configuration pour le Virtual Hosting du site dynamique. On utilise le Virtual Hosting car nous devons héberger deux sites web différents sur un même serveur.

On y précise le port utilisé par le site ainsi que le nom de domaine pour y accéder. On précise également le dossier ou trouver le fichier de la page ([index.php](https://github.com/Pourbaix/ProjetAdminII/blob/main/WEB/WWW/site_dynamique/index.php)).

## www.conf

```
<VirtualHost *:80>
        ServerAdmin mi.pourbaix@students.ephec.be
        ServerName www.l2-5.ephec-ti.be
        DocumentRoot /var/www/

    <Directory />
        Options FollowSymLinks
        AllowOverride all
    </Directory>

    <Directory /var/www/>
        Options Indexes FollowSymLinks MultiViews
        AllowOverride all
        Order allow,deny
        allow from all
    </Directory>

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined

</VirtualHost>
```

Dans ce fichier on retrouve la configuration du Virtual Hosting du site statique. Elle est assez similaire à celle du site dynamique si ce n'est que la résolution DNS est différente car on a changé le b2b en www.

Le dossier root pour ce site est également différent de l'autre (/var/www).

## Maintenance:

<br>

### Procédure pour mettre à jour le logiciel serveur:

Il se peut que nous voulions mettre à jour le logiciel apache2 afin de corriger des bugs ou acquérir de nouvelles fonctionnalités.

Voici comment procéder:

1. Premièrement, il faut savoir dans quelle version nous nous trouvons. Pour cela, il suffit de tapper la commande `apache2 -v`. Cette dernière devrait donner un output de cette forme:

```
~$ apache2 -v
Server version: Apache/2.4.29 (Ubuntu)
Server built:   2022-03-16T16:53:42
```

2. Si vous constatez que la version est inférieure à la dernière version du logiciel et que vous souhaiter le mettre à jour, il faudra alors exécuter la commande `apt-get upgrade apache2` qui va mettre à jour le logiciel.

3. Une fois apache2 mis à jour, il faut relancer le processus, car la mise à jour d'apache2 arrête automatiquement les processus liés. Pour ce faire, rien de plus simple, il suffit d'effectuer cette commande:

```
systemctl start apache2
```

Voilà votre serveur apache2 mis à jour ! 👍

### Procédure en cas d'ajout d'un site:

Il est fort probable que l'on veuille ajouter un site sur notre serveur web. Pour cela, il va falloir ajouter des choses dans les dossiers et fichiers de configuration d'apache.

Étapes en cas d'ajout d'un serveur:

1. Ajouter les fichiers html, cs et js dans un nouveau dossier à créer dans `/var/www/`.

2. Configurer le Virtual Hosting en créant un nouveau fichier `.conf` dans le dossier `/etc/apache2/sites-available`.
   <br><br>Voici un exemple de nouvelle configuration:<br>

    ```
    <VirtualHost *:80>
         ServerAdmin mi.pourbaix@students.ephec.be
         ServerName nouveau_site.l2-5.ephec-ti.be
         DocumentRoot /var/www/nouveau-site

     <Directory />
         Options FollowSymLinks
         AllowOverride all
     </Directory>

     <Directory /var/www/nouveau-site>
         Options Indexes FollowSymLinks MultiViews
         AllowOverride all
         Order allow,deny
         allow from all
     </Directory>

         ErrorLog ${APACHE_LOG_DIR}/error.log
         CustomLog ${APACHE_LOG_DIR}/access.log combined

     </VirtualHost>
    ```

    Les deux éléments importants à changer sont le `ServerName` et le `DocumentRoot`. Dans `ServerName` il faut préciser le chemin de résolution DNS qui aura été précédemment configuré dans le service DNS externe. Et ajouter le chemin vers les fichiers html, css et js.

3. Il faut activer le site avec la commande `a2ensite + nom du fichier .conf du nouveau site`

4. Pour finir, il faut redémarrer le service apache2 avec la commande `systemctl restart apache2` pour appliquer les modifications.

5. Tester avec links si le site est accessible.

## Troubleshooting:

<br>

### Outils de maintenance:

Voici une liste des outils permettant de résoudre des problèmes avec la configuration d'apache:

-   `ps -A`, pour afficher tous les processus système, ce qui permet de vérifier qu'apache tourne bien.

-   `netstat -nltpu`, cette commande permet de vérifier que le service apache2 écoute bien sur le port 80.

-   `apachectl -t` permet de chercher des erreurs de syntaxe dans les fichiers de configuration d'apache.

-   `systemctl status apache2` permet de voir le status actuel d'apache2 (active, down, etc.).

-   `links` permet de tester l'accès à la page web en fournissant un rendu rudimentaire du site.

### Erreurs fréquentes:

1. Le site est présent dans le dossier `sites-available` mais pas dans `sites-enabled`. Il faut alors l'activer avec la commande `a2ensite + nom du fichier .conf`.

2. Mauvais port assigné au site: Il faut vérifier que le fichier de configuration indique bien le port souhaité.

3. Vérifier que l'adresse de domaine existe bien et qu'elle a bien été configurée dans le service DNS.

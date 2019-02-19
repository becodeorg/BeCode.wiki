Voici comment créer un environnement de développement complet, incluant le combo LAMP:  
- **L**inux (déjà là puisque Ubuntu est une distribution de Linux)  
- **A**pache (le serveur web)  
- **M**ySQL (le serveur de bases de données)  
- **P**HP (logiciel Middleware (comparable à python, ruby, asp, ...)

Cette version a été testée sous Ubuntu 18.04.

1. Vérifie que ton système est à jour et installe taskel

```bash
sudo apt update
sudo apt install tasksel
```

2. Installe le package complet   

```bash
sudo tasksel install lamp-server
``` 

(n'oublie pas l'accent circonflexe!)   

3. Teste que ton serveur Apache fonctionne en allant sur [http://localhost/](http://localhost/)  
4. Teste que PHP fonctionne en créant un fichier :

```bash
sudo touch /var/www/html/info.php
sudo nano /var/www/html/info.php
```

6. Mets ceci dans le fichier:   
```php 
<?php
/*
Cette fonction génère une liste renseignant
pleins d'infos utiles sur ta version de PHP et sa configuration.
*/
phpinfo();
``` 
7. CTRL+X pour quitter nano  
8. Teste en visitant http://localhost/info.php  Tu devrais voir la page d'info de PHP. Il te permet également de voir où se trouve le fichier de configuration de php (`php.ini`) pour le cas où tu as besoin de le modifier.
9. Maintenant configure ton MySQL en t'y connectant avec les droits root comme ceci:

```bash
sudo mysql -u root
```

10. Copie-colle le script suivant dans l'invité de commande de MySQL pour créer les accès:

```sql
CREATE DATABASE user;
GRANT ALL ON user.* TO 'user' IDENTIFIED BY 'user';
```

11. Teste la connection avec MySQL en tapant la commande suivante (entre `user` quand il te demande un mot de passe):

```bash
mysql -u user -p
```

Voilà! Par défaut, Apache "sert" le dossier se trouvant à `/var/www/html/` . 
Autrement dit, quand tu tapes `http://localhost/`dans ton navigateur, tu accèdes à tout ce qui se trouve dans le dossier `/var/www/html/`.  C'est pour cela que l'on parle de "serveur web": un logiciel qui sert le contenu d'un dossier via une adresse URL. Comme eux:

![Serveurs](/becodeorg/BeCode/blob/master/img/server.jpg)

## Gestion des permissions
1. Il faut à présent donner des droits d'écriture, de lecture et d'exécution suffisant dans le dossier servi par le serveur Apache à son utilisateur (normalement il s'appelle : `www-data`)
`sudo chown -R www-data:www-data /var/www/. `
1. Spécifie les droits de lecture (R), d' écriture (W) et d'exécution (X) pour ce dossier et tous ses fichiers et sous-dossiers:  `sudo chmod -R 775 /var/www/.`
1. Pour que tu puisses aussi écrire dans ce dossier (en tant que "user"), le plus simple est d'ajouter ton propre utilisateur dans le groupe www-data (auquel appartient aussi l'utilisateur www-data).
`sudo usermod -a -G www-data YOURUSERNAME  `  
1. Déconnecte-toi, puis reconnecte-toi pour qu'Ubuntu tienne compte des changements.

## Créer sa première base de données MySQL

1. `mysql -u root -p `
1. Il te demande le mot de passe de l'utilisateur root. Indique "user" (ou autre, selon ce que tu as spécifié ci-dessus).  
1. A partir de ce moment, le prompteur s'attend à recevoir des instructions selon la syntaxe SQL.  
Créons une base de données que l'on baptise: "test":  `create database test; ` 

À ce stade, tu as une base de données "test" vide. Utilise un outil tel que [PhpMyAdmin](https://www.phpmyadmin.net/) ou [MySQL Workbench](https://www.mysql.com/products/workbench/) pour te faciliter la création des tables nécessaires.

### Source
[jackreichert.com](https://www.jackreichert.com/2014/08/setting-up-an-ubuntu-desktop-lamp-development-server/)



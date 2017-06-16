## Uniquement php

Si tu dois juste tester un script PHP, tu peux simplement installer php, qui intègre un petit serveur de développement:  

`sudo apt-get install php7.1`  

 puis lancer le serveur php de développement:  

` php -S localhost:8000 -t /chemin/vers/le/dossier/a/servir/ ` 

## Environnement LAMP complet

Voici comment créer un environnement de développement complet, incluant  
- Linux (déjà là puisque Ubuntu est une distribution de Linux)  
- Apache (le serveur web)  
- MySQL (le serveur de bases de données)  
- PHP (logiciel Middleware (comparable à python, ruby, asp, ...)  

1. Vérifie que ton système est à jour  
`sudo apt-get update`  

2. Installe le package complet   
`sudo apt-get install lamp-server^`  (n'oublie pas l'accent circonflexe!)   
3. Il y aura une invitation à indiquer un mot de passe pour mysql. Indique "user" ou choisis-en un autre mais alors, note le quelque part où tu le retrouveras facilement en temps utile (evernote, google docs...) .  
4. Teste que ton serveur Apache fonctionne en allant sur [http://localhost/](http://localhost/)  
5. Teste que PHP fonctionne en créant un fichier :  
`sudo touch /var/www/html/info.php`   
`sudo nano /var/www/html/info.php`   

6. Mets ceci dans le fichier:   
```php 
<?php 
// Cette fonction génère une liste renseignant pleins d'infos utiles sur ta version de PHP et sa configuration
phpinfo();  
``` 
7. CTRL+C pour quitter nano  
8. Teste en visitant http://localhost/info.php  Tu devrais voir la page d'info de PHP. Il te permet également de voir où se trouve le fichier de configuration de php (`php.ini`) pour le cas où tu as besoin de le modifier.  

Voilà! Par défaut, Apache "sert" le dossier se trouvant à `/var/www/html/` . 
Autrement dit, quand tu tapes `http://localhost/`dans ton navigateur, tu accèdes à tout ce qui se trouve dans le dossier `/var/www/html/`.  C'est pour cela que l'on parle de "serveur web": un logiciel qui sert le contenu d'un dossier via une adresse URL. Comme eux:


![Serveurs](https://www.dropbox.com/s/cddxjf5lzzlp71n/server.jpg?dl=1)
## Source et informations complémentaires
Notamment pour terminer la configuration de mySQL et créer ta première base de données
https://www.jackreichert.com/2014/08/setting-up-an-ubuntu-desktop-lamp-development-server/ 



# Modèle Conceptuel de Données (MCD)
Un MCD te permet de concevoir de manière visuelle ta base de données et les relations entre les tables.

![MCD](https://dl.dropboxusercontent.com/u/150457/mcd-printscreen.png)

En général, il y a moyen de le connecter à ton serveur local et d'ainsi appliquer les changements de ton modèle à la base de données.
Il peut également générer automatiquement le code SQL nécessaire pour la création de ta base de données.

### Logiciel de MCD gratuits
- [MySql Workbench](https://www.mysql.com/products/workbench/) est le standard: gratuit, versatile mais parfois buggy et l'interface est peu intuitive.
- [QuickDB](https://app.quickdatabasediagrams.com) permet de concevoir sa DB via un pseudocode simple et visualisé en temps réel.
- [DBeaver](http://dbeaver.jkiss.org/): permet de visualiser (mais pas de modifier) une base de données existante. Nécessite d'installer le [JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

## Pour installer DBeaver sur Ubuntu
```
sudo apt-get install gdebi
wget http://dbeaver.jkiss.org/files/dbeaver-ce_latest_amd64.deb
sudo gdebi dbeaver_4.1.0_amd64.deb
```

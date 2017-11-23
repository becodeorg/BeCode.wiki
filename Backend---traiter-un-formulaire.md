Le traitement d'un input externe (par exemple via un formulaire html) doit TOUJOURS passer par ces 3 étapes, et dans cet ordre.

1. Sanitiser
2. Valider
3. Exécuter
4. Afficher (ou rediriger)

## 1. Sanitiser
La **sanitisation** sert à empêcher du contenu toxique de pénétrer dans ton système. Il s'agit d'éviter la corruption de ton système, typiquement via des attaques mal intentionnées de hackers, ou des maladresses de tes utilisateurs.

![](./assets/airport-security-check.jpg)

## 2. Valider
La **validation** sert à vérifier que le(s) input(s) fourni(s) sont adaptés aux contraintes de ton application (par ex: si l'email est obligatoire pour s'inscrire, il faut vérifier que le formulaire contient bien une adresse email valide : accepter `john@doe.com`, mais refuser `john@doe` ) .  Voici une métaphore illustrant une validation qui se serait mal passée...  

![](./assets/validation-gone-wrong.jpg)

L'input présente une configuration non envisagée par le système conçu par les designers de l'avion.

## 3. Exécuter
Lors de l'exécution, on effectue les changements du système (typiquement du CRUD : récupération, insertion, mise à jour et/ou effacement de données dans une base de données).
![](./assets/code-execution.gif)
Typiquement, appuyer sur ce bouton va déclencher une série d'opérations cachées de l'utilisateur, mais permettant de changer le système (moteur éteint > moteur allumé).

## 4. Afficher le nouvel état de l'interface
Le système ayant changé, l'interface présenté à l'utilisateur doit refléter ce changement.  
Par exemple: retourner du html affichant message de confirmation ou message d'erreur) ou via une redirection (en PHP, via ` header("Location: fichier.extension");` ). 

![](./assets/backend-code-execution.jpg)
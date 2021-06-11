# Contexte : 

* SQLSandbox est une application web qui permet à des personnes novices de manipuler des bases de données. Il est possible d’effectuer des requêtes basiques telles que des requêtes de recherche et de modification d’une base. Les modifications effectuées sur la base de données seront perdues lors de la fermeture de la page du navigateur. La base d’origine sera de nouveau accessible lors du retour sur l’application.
* Il est aussi possible de sauvegarder les requêtes effectuées ainsi que leur résultat obtenu, En revanche, comme pour les bases de données, l’enregistrement des requêtes se réinitialise lors de la fermeture de la page. 
Lorsque nous cliquons sur une base de données, sa description, son modèle, un sommaire d’accès rapide aux tables ainsi que les tables et leurs tuples.
Il est aussi possible de contacter le créateur (E. Desmontils) via un bouton, par mail ou un accès direct sur son site internet.
Enfin, il est possible de voir les mentions légales et des remarques/aides sur  SQL et sur le SGBD utilisé.
* Dans la spécialité “Numérique et sciences informatiques” de lycée, les bases du langage SQL sont dans le programme. Un outil numérique permettant de s’exercer est donc pratique pour apprendre ce langage. 
C’est pourquoi SQLSandbox a pour objectif d’étendre ses fonctionnalités dans le but de répondre aux attentes de cette spécialité

# Critères :

Sur SQLSandbox, il est possible d’effectuer des requêtes libres sur des bases de données prédéfinies. Il est aussi possible de manipuler ces bases de données pour pouvoir insérer, supprimer des éléments. L’ajout d’une BDD par un administrateur est un point fort de l’application. 
En se basant sur les sites similaires visités, il y a plusieurs ressemblances, et différences qui rendent chaque site plus ou moins utile selon les attentes de de l’utilisateur. 
- Une utilisation simple, rapide et intuitive est primordiale dans un site. L’utilisateur ne doit pas passer du temps à chercher où se situent les différentes fonctionnalités auxquelles il a accès. Il doit les trouver en quelques clics.
- Sur une application web à but éducatif, il est nécessaire d’avoir un cours en rapport avec les différentes fonctionnalités possibles sur l’application. Sur un site permettant l’apprentissage du langage SQL par des exercices ou applications, il est donc important d’avoir de façon simple, accès à un cours qui permet à l’utilisateur de comprendre et d’assimiler les requêtes qu’il utilise.
- Pour comprendre un langage comme SQL, il est nécessaire de pouvoir pratiquer par soi-même. La possibilité de faire des requêtes simples comme des SELECT sur des bases de données prédéfinies permet une initiation au requêtage SQL et ainsi comprendre la base.
- Toujours dans l’optique de comprendre le langage, il est aussi important d’avoir des exercices variés pour comprendre plus en profondeur les subtilités du langage. Par exemple, des requêtes à trous permettent à l’utilisateur de savoir s’il comprend ce qui est attendu pour obtenir un résultat défini. L’utilisateur pourrait donc revoir le cours s’il est bloqué.
- L’ajout possible d’une base de données par l’utilisateur n’est pas la fonctionnalité la plus présente au sein des différents sites d'exercices SQL. Néanmoins, cela est un ajout qui permet de se démarquer des autres sites similaires car l'utilisateur, en plus de comprendre le principe des requêtes, peut s’exercer à créer une base de données et l’implémenter.
- Peu d’applications web SQL permettent la manipulation d’une base de données. C’est-à-dire la possibilité d’insérer, modifier ou supprimer un tuple. Cela est donc aussi une démarcation avec les sites concurrents. 
- Sur les exercices proposés par un site, ce sont souvent les mêmes. Néanmoins, les exercices de requêtes SQL à trous sont très peu utilisés. De plus, lors de cet exercice, il est seulement possible de remplir la requête et de savoir s’il est correct ou non, nous n’avons pas le résultat que produit la requête à trous sur les tables concernés. Si l’utilisateur veut de l’aide pour compléter la requête, il obtient directement la réponse, ce qui n’est pas forcément une bonne pratique lors de l’apprentissage du langage. 
La création d’exercices à trous est donc un avantage pour se distinguer.

En conclusion, au vu des différents sites concurrents visités, chaque site propose majoritairement seulement quelques fonctionnalités. Par exemple, certains sites proposent d’effectuer des requêtes simples sur des bases de données prédéfinies, d’autres proposent des requêtes simples et complexes aussi sur des bases de données prédéfinies. Certains permettent la manipulation et d’effectuer des requêtes simples de bases de données déjà implémentées. 
    Lors des travaux pratiques sur SQL, avoir une fenêtre Pop-up avec une aide, comme une partie d’un cours sur l’exercice, qui apparaît lorsque l'utilisateur ne répond pas correctement à la question plusieurs fois à une question serait un atout unique.

# Objectif :

Dans une extension future, Un enseignant pourra ajouter une base de données. Pour cela, il fournira plusieurs fichiers : 
  - Un fichier de configuration au format xml de la forme "config.xml"
  - Le fichier sqlite de la base de données de la forme "nom.sql"

L'enseignant pourra aussi ajouter un/des travaux pratiques pour chaque base de données présente sur l’application web. Un travail pratique sera composé de questions sur un ou plusieurs thèmes.

Pour créer un TP, il commencera par choisir si c'est un TP noté ou non. Ensuite il choisira s'il souhaite que son TP soit accessible de tous, ou uniquement par mot de passe. Une fois cela fait, il peut choisir de récupérer des questions déjà existantes pour les insérer dans son TP, mais il peut aussi créer ses propres questions. Dans ce cas-là, il doit choisir un thème (projection, selection, ...), un type (question à trous, expression d'une intention, ...), Définir sa question ainsi que sa réponse. Il pourra aussi choisir s'il souhaite ajouter ou non des aides pour permettre à l'utilisateur de mieux comprendre.

Il y aura une nouvelle catégorie “Travaux pratiques”, du même style que le sommaire, avec la liste des différents TP non noté qui seront considérés comme des exercices, et une autre liste qui contient les différents TP notés.

Dans le travail pratique, il sera possible d’effectuer plusieurs exercices : 

  - Une recherche avec intention. C'est-à-dire qu'une intention sera fournie et l'utilisateur doit l'interpréter pour exprimer la requête qui permet de répondre à l'intention.
  - Une recherche avec résultat. Une demande telle que "afficher les x éléments de y" sera proposée et l'utilisateur devra exprimer la requête qui permet de répondre à la question. 
  - Une recherche de l'intention. Une requête sera fournie et l'utilisateur doit interpréter cette requête pour expliquer ce qu'elle retourne.
  - Une requête à trous. Par exemple, une requête sera proposée avec une zone de texte à la place du SELECT pour laisser l’utilisateur compléter et ainsi obtenir le résultat attendu.

Dans un TP sous forme d'exercice, l'élève pourra répondre aux questions et aura une correction pour chaque question. La validation ou non d'une répone se fait de façon différente en fonction du type de la question : 
  - Pour une recherche avec intention, une comparaison est effectuée entre la base de données obtenue avec la requête de l'élève et avec la requête réponse. Si les deux bases de données contiennent les mêmes éléments, la réponse sera validée. 
  - Pour une recherche avec résultat, comme précédemment, il y a une comparaison des deux bases de données obtenues.
  - Pour une recherche de l'intention, il n'y aura pas de vérification, l'utilisateur pourra néanmoins comparer son intention avec l'intention qui était attendue et donc, de se faire un avis personnel de la validation de sa réponse.
  - Une requête à trous, la vérification se fait comme pour les deux premiers types, c'est-à-dire en comparant les bases de données obtenues, ou bien en comparant les valeurs placées dans les différents trous avec les valeurs attendues.

Sur chaque question, l'utilisateur pourra avoir accès à une aide, si elle est disponible. L'aide pourra être sous la forme d'un cours, d'une explication, ou d'un indice sur la réponse.

Les TP notés sont de la même forme que les exercices. Sauf qu'ils auront un temps défini de réalisation. L'utilisateur ne pourra plus avoir accès au TP, ou répondre aux questions une fois le temps écoulé après l'ouverture du TP. Lors d'un TP noté, contrairement aux TP classiques, l'utilisateur n'aura ni accès aux aides, ni avoir le résultat d'une question.

À la fin, il sera possible d’enregistrer ses résultats dans un fichier pour ainsi pouvoir permettre d'envoyer ses réponses à l'enseignant.

L’application web pourra aussi permettre de créer des bases de données. Ainsi il sera aussi possible de travailler sur ses propres bases de données. La création et l’implémentation d’une base de données pourront donc aussi être demandée lors d’un travail pratique.

Enfin, un guide d’utilisation de l’application web sera proposé pour ainsi permettre une prise en main facile, rapide et intuitive.
Dans un aspect plus back-end, une optimisation du code pourra être faite. Actuellement, toutes les descriptions des bases de données se trouvent dans le fichier “config.xml”. Pour une meilleure clarté et une meilleure compréhension, il serait bien de générer un fichier xml pour chaque base de données, qui pourront éventuellement être regroupés dans un dossier.
La purge de l’application ayant un problème, une correction devra donc être apportée.

**Fonctionnalités :** 

- Ajout de TP
  - Il sera possible en cliquant sur une des bases de données depuis l’onglet “Description des bases”, de pouvoir cliquer sur un TP disponible en lien avec la BD sélectionnée. Un onglet “TP” dans lequel il y aura le/les TP, peut être envisagé.
Les TP regrouperont différentes questions comme des requêtes simples à effectuer, des requêtes avec un résultat précis attendu, ou encore des requêtes à trous.

- Ajout de fonctionnalités pour les exercices
  - Résultats attendus, il sera possible pour le professeur de déposer dans son TP les résultats attendus pour chaque question. Quand un élève validera sa réponse, elle sera comparée avec le résultat attendu et un message de retour sera envoyé.
  - Requêtes à trou, il sera possible pour le professeur d'ajouter des questions avec des requêtes à trou dans son TP.

- Possibilité de générer un fichier résultat
  - Il sera possible pour l’élève de générer un fichier résultats. Cela peut être nécessaire dans le cas où un élève devra rendre son travail effectué lors du TP. Ce fichier comportera toutes les requêtes SQL “validées” par le logiciel.
Une sauvegarde des données pourra être faite par moments pour ne pas tout copier à la fin de la session.

**Configurations :** 

- Créer un fichier XML contenant les différentes descriptions des BD
  - Chaque base de données est décrite dans le fichier “config.xml”. S’il y a beaucoup de base de données, le fichier de configuration peut vite se remplir. Il serait donc nécessaire de créer un nouveau fichier XML dédié uniquement aux bases de données pour ainsi pouvoir faire appel à ce fichier depuis “config.xml”.

- Ajout de deux rôles utilisateurs (enseignant et élève)
  - Un enseignant aura la possibilité d'ajouter différents travaux pratiques, et les élèves pourront les effectuer.

- Revoir l’aspect interaction
  - Ajout d’un bouton pour accéder au TP en lien avec la BD directement sur la page de la BD associée
Créer un bouton à la fin du TP pour générer le fichier résultat
Rendre les nouvelles fonctionnalités comme l’onglet TP, facile d’accès et ainsi permettre un accès facile et visible.
Une fois dans le TP, il sera aussi possible à tout moment de cliquer sur un bouton permettant la sauvegarde des réponses dans un fichier.

- Ajout d’un guide d’utilisation de l’application
Une fois l’extension de l’application effectuée, il sera nécessaire de créer un document expliquant toutes les fonctionnalités de l’application.

- Purge à régler
  - La purge consiste à réinitialiser la base de données après la fermeture de la session ouverte. Par moments, la purge ne se fait par correctement et donc certaines bases de données sont modifiées à la réouverture de la session alors qu’elle ne le devrait pas
Il sera donc important de régler ce problème si l’application web est destinée à être utilisée par plusieurs personnes à la fois (par exemple une classe).


- Voici le tableau de critères avec différents sites : [Critères applications SQL](https://docs.google.com/spreadsheets/d/1mYn8PeOLjgbDAdoEsOsNIbQB2i1DsObz2EWLG5Ya02E/edit?usp=sharing) 

# Planning Prévisionnel : 

- Voici notre planning prévisionnel : [Planning Prévisionnel](https://docs.google.com/spreadsheets/d/190SI8EAPuJLcGs5S19QKLjw4thqZW69Wxp3TQKhx1sM/edit?usp=sharing)

# Extension (par ordre de priorité)

- Mettre en place la comparaison d'une requête d'un TP avec le résultat de la question. Actuellement seulement le résultat de la requête effectuée est affiché.
- Avoir la possibilité de valider une question.
- Pouvoir retourner à la liste des questions, après avoir cliqué sur une question. En effet, il n'est actuellement pas possible de retourner à la liste des questions. Le bouton retour est mis en place mais n'est pas fonctionnel.
- Enregistrer une question dans l'historique. Le bouton est mis en place mais les données ne sont pas correctement envoyées.
- Extension du timer d'un TP noté. Actuellement le timer n'est qu'indicatif et est définit à 60 minutes. Il faudrait exploiter la date de début et la date de fin d'un TP pour pouvoir mettre en place plusieurs fonctionnalités, comme l'ouverture et la fermeture automatique d'un TP et aussi éviter le reset du Timer lorsqu'on relance un TP après l'avoir quitté.
- Valider un TP. Il n'est pas encore possible de valider un TP lorsque l'utilisateur a validé ses réponses.
- Enregistrer un TP. Après l'avoir validé, avoir la possibilité à l'utilisateur de générer un fichier contenant les résultats des questions de son TP.
- Avoir la possibilité de réaliser des questions plus complexes que des requêtes simples. Comme pouvoir effectuer des questions à trou et des recherches d'intention.
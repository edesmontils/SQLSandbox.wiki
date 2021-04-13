# Contexte : 

*  SQLSandbox est une application web qui permet à des personnes novices de manipuler des bases de données. Il est possible d’effectuer des requêtes basiques telles que des requêtes de recherche et de modification d’une base. Les bases de données sont initialement créées lors de l’ouverture de l’application. 
   Il est aussi possible de sauvegarder les requêtes effectuées ainsi que leur résultat obtenu, néanmoins l’enregistrement des requêtes se réinitialise lors du rafraichissement d’une page. 
   Lorsque nous cliquons sur une base de données, sa description, son modèle, un sommaire d’accès rapide aux tables ainsi que les tables et leurs tuples.
   Il est aussi possible de contacter le créateur (E. Desmontils) via un bouton, par mail ou un accès direct sur son site internet.
Enfin, il est possible de voir les mentions légales et des remarques/aides sur  SQL et sur le SGBD utilisé.
   
   Dans une extension future, il sera possible d’ajouter un/des travaux pratiques pour chaque base de données présente sur l’application web. Dans l’onglet de la base de données, il y aura une nouvelle catégorie “Travaux pratiques”, du même style que le sommaire, avec la liste des différents TP.
Dans le travail pratique, il sera possible d’effectuer plusieurs exercices : 
   - Une requête simple. Il pourra être demandé quelle requête il faut effectuer pour obtenir un certain résultat. 
   - Une requête complexe. Dans le même principe qu’une requête simple, il sera demandé d’effectuer une requête pour obtenir un résultat, mais la requête pourra contenir des spécificités comme ORDER BY, COUNT, ...
   - Une requête à trous. Par exemple, une requête sera proposée avec une zone de texte à la place du SELECT pour laisser l’utilisateur compléter et ainsi obtenir le résultat attendu.
À la fin d’un TP, il sera possible d’enregistrer ses résultats dans un fichier pour ainsi garder une trace du travail effectué. Cela peut être utile dans le cas d’un TP noté où l’élève devra rendre son travail.
    L’application web pourra aussi permettre de créer des bases de données. Ainsi il sera aussi possible de travailler sur ses propres bases de données. La création et l’implémentation d’une base de données pourront donc aussi être demandée lors d’un travail pratique.
    Enfin, un guide d’utilisation de l’application web sera proposé pour ainsi permettre une prise en main facile, rapide et intuitive.
    Dans un aspect plus back-end, une optimisation du code pourra être faite. Actuellement, toutes les descriptions des bases de données se trouvent dans le fichier “config.xml”. Pour une meilleure clarté et une meilleure compréhension, il serait bien de générer un fichier xml pour chaque base de données, qui pourront éventuellement être regroupés dans un dossier.
    La purge de l’application ayant un problème, une correction devra donc être apportée.

# Critères :
    En se basant sur les sites similaires visités, il y a plusieurs ressemblances, et différences qui rendent chaque site plus ou moins utile selon les attentes de de l’utilisateur. 
    Une utilisation simple, rapide et intuitive est primordiale dans un site. L’utilisateur ne doit pas passer du temps à chercher où se situent les différentes fonctionnalités auxquelles il a accès. Il doit les trouver en quelques clics.
    Sur une application web à but éducatif, il est nécessaire d’avoir un cours en rapport avec les différentes fonctionnalités possibles sur l’application. Sur un site permettant l’apprentissage du langage SQL par des exercices ou applications, il est donc important d’avoir de façon simple, accès à un cours qui permet à l’utilisateur de comprendre et d’assimiler les requêtes qu’il utilise.
    Pour comprendre un langage comme SQL, il est nécessaire de pouvoir pratiquer par soi-même. La possibilité de faire des requêtes simples comme des SELECT sur des bases de données prédéfinies permet une initiation au requêtage SQL et ainsi comprendre la base.
    Toujours dans l’optique de comprendre le langage, il est aussi important d’avoir des exercices variés pour comprendre plus en profondeur les subtilités du langage. Par exemple, des requêtes à trous permettent à l’utilisateur de savoir s’il comprend ce qui est attendu pour obtenir un résultat défini. L’utilisateur pourrait donc revoir le cours s’il est bloqué.
    L’ajout possible d’une base de données par l’utilisateur n’est pas la fonctionnalité la plus présente au sein des différents sites d'exercices SQL. Néanmoins, cela est un ajout qui permet de se démarquer des autres sites similaires car l'utilisateur, en plus de comprendre le principe des requêtes, peut s’exercer à créer une base de données et l’implémenter.
    Peu d’applications web SQL permettent la manipulation d’une base de données. C’est-à-dire la possibilité d’insérer, modifier ou supprimer un tuple. Cela est donc aussi une démarcation avec les sites concurrents. 
    Sur les exercices proposés par un site, ce sont souvent les mêmes. Néanmoins, les exercices de requêtes SQL à trous sont minoritaires. La création d’exercices à trous est donc un avantage pour se distinguer.

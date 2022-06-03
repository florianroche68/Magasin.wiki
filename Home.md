# Projet Magasin

Cette application est créer en C# sur le logiciel Visual Studio. La technologie ADO.NET (ActiveX Data Object avec le framework .NET) est utilisée pour réalisé ce projet. La base de donnée est gérer avec le logiciel SQL Server Management Studio.

* [Affichage de la liste de magasin](https://github.com/florianroche68/Magasin/wiki#affichage-de-la-liste-de-magasin-)
* [Recherche d'un magasin précis](https://github.com/florianroche68/Magasin/wiki#recherche-dun-magasin-pr%C3%A9cis-)
* [Création d'un magasin](https://github.com/florianroche68/Magasin/wiki#cr%C3%A9ation-dun-magasin-)
* [Mise à jour d'un magasin](https://github.com/florianroche68/Magasin/wiki#mise-%C3%A0-jour-dun-magasin-)
* [Suppression d'un magasin](https://github.com/florianroche68/Magasin/wiki#suppression-dun-magasin-)
* [Affichage des détails d'une commande](https://github.com/florianroche68/Magasin/wiki#affichage-des-d%C3%A9tails-dune-commande-)
* [Base de données](https://github.com/florianroche68/Magasin/wiki#informations-concernant-la-base-de-donn%C3%A9es)

![appli demarrage](https://user-images.githubusercontent.com/83592070/171776650-c11f98b4-da22-46fe-a8b1-f19c4b95da7e.PNG)



### Affichage de la liste de magasin :
Dans cette application, l'utilisateur peut afficher une liste des magasins présents dans la base de données en cliquant sur le bouton "Liste des magasins" : 

![liste magasin](https://user-images.githubusercontent.com/83592070/171762243-54c43358-8801-44df-a384-5cec4b33bca1.PNG)


### Recherche d'un magasin précis :
Il est possible d'afficher les informations (Localité et Gérant) d'un magasin en renseignant son numéro dans la zone de texte correspondante et en cliquant sur le bouton "Rechercher" : 

![recherche magasin](https://user-images.githubusercontent.com/83592070/171777172-57e90f40-c003-442b-901d-54057901f28a.PNG)


### Création d'un magasin :
Pour créer un magasin, il suffit de remplir les zones de textes en renseignant le numéro du nouveau magasin, ainsi que sa localité et son gérant puis cliquer sur le bouton "Créer".

Dans le cas où l'utilisateur ne renseigne pas tous les champs, ou le cas ou un autre magasin porte le numéro renseigné, un message d'erreur apparait : 

![renseigner tous champs](https://user-images.githubusercontent.com/83592070/171762869-42a5663a-e5ae-4862-8823-040daa8ac9fe.PNG)
![error creer id existe deja](https://user-images.githubusercontent.com/83592070/171762884-61bfc50e-7212-4005-980b-0428571e744e.PNG)


### Mise à jour d'un magasin : 
Pour modifié un magasin il suffit de renseigner le numéro du magasin à modifié, ainsi que les informations sur sa localité et son gérant, puis cliquer sur le bouton "Mettre à jour". Si la modification s'est bien effectué un message l'affirme.

![maj succes](https://user-images.githubusercontent.com/83592070/171763237-cac92324-9d9d-40a4-ab3e-76741251fda0.PNG)


### Suppression d'un magasin : 
Pour finir, il est possible de supprimer un magasin de la base de données. Pour cela il suffit de renseigner le numéro du magasin en question et cliquer sur le bouton "Supprimer". Une fois la suppression effectuée un message confirme cette opération.

![suppr success](https://user-images.githubusercontent.com/83592070/171763446-056a2cd8-0d86-49af-bde6-3a10d4113032.PNG)


## Affichage des détails d'une commande : 

Il est possible d'afficher les détails d'une commande tout simplement en choisissant la date et l'heure de la commande depuis le menu déroulant en bas de l'application (à côté de "Choisir une commande"):

![detail commande](https://user-images.githubusercontent.com/83592070/171776896-c5d23014-6e5b-4976-a507-8e69a6a4526a.PNG)


# Informations concernant la base de données

![BDD](https://user-images.githubusercontent.com/83592070/171764977-b85dc30c-0a4e-4e4b-93ef-2e45d5b89ca2.PNG)

La base de données de ce projet est gérée à l'aide du logiciel SQL Server Management Studio. Voici le Modèle Entité-Association ainsi que le Modèle Logique de Donnée : 

![EA](https://user-images.githubusercontent.com/83592070/171765729-ff6052ca-2e2b-40ba-bd00-188eb274dd94.PNG)

![MLD](https://user-images.githubusercontent.com/83592070/171765766-ab6875f7-cb7c-46af-88b0-834cdbd1e5e4.PNG)

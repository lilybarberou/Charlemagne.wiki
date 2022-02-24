# Accueil

![Page d'accueil admin](https://raw.githubusercontent.com/Nahay/Assets/master/Charlemagne/Admin/Accueil.png)

Page d'accueil du panel admin dans laquelle l'administrateur pourra personnaliser :
- Le message de bienvenue de la page d'accueil utilisateur
- Les informations apparaissant sur chaque commande

<br/>

# Commandes
La page de gestion des commandes est présentée de la manière suivante : 

- Une partie gauche qui contient un calendrier avec toutes les dates où il y a des ventes à emporter (cases orange)
- Une partie droite qui contient les détails des commandes des différents utilisateurs pour la date sélectionnée

<br/>

## Modification d'une commande

![Modifier une commande](https://raw.githubusercontent.com/Nahay/Assets/master/Charlemagne/Admin/Commandes_Modifier.png)

- Chaque commande réalisée apparaîtra dans la liste déroulante, décrite avec le nom/prénom de l'utilisateur qui a passé commande ainsi que l'heure de retrait choisie.

- Lorsqu'on clique sur une de ces commandes, on aura le détail des plats commandés avec leur quantité.

- Il est possible de modifier la quantité d'un plat ou de le supprimer en cliquant sur l'icone 🗑️  à droite de la quantité. Si la commande ne contient plus rien, elle est supprimée.

- On pourra également modifier l'heure de retrait, le choix d'un contenant et le commentaire.

<br/>

    ⚠️  Les modifications devraient être faites suite à une demande utilisateur. Autrement celui-ci ne sera pas prévenu des modifications.

<br/>

## Suppression d'une commande

![Supprimer une commande](https://raw.githubusercontent.com/Nahay/Assets/master/Charlemagne/Admin/Commandes_Supprimer.png)

Une commande peut être rendue invisible en cliquant sur l'icone 🗑️ dans son aperçu. <br/>
Elle sera supprimée de la liste d'affichage afin de réduire la liste au fur à et mesure, mais ne sera cependant pas supprimée de la base de données.

<br/>

    ⚠️  Une commande invisible ne pourra redevenir visible. Pour la voir, il faudra télécharger le rapport de la date.

<br/>

# Comptes

Cette page va permettre la gestion des comptes utilisateurs et administrateurs.

&nbsp;

## Ajout d'un compte

![Ajout d'un compte](https://raw.githubusercontent.com/Nahay/Assets/master/Charlemagne/Admin/Comptes_Ajouter.png)

L'administrateur pourra créer des comptes pour les utilisateurs en précisant le nom d'utilisateur, le mot de passe, l'email, nom, prénom et numéro de téléphone (facultatif).
</br>

En cliquant sur la petite icone de droite, il pourra également créer des comptes admins pour lesquels il faudra uniquement renseigner le nom d'utilisateur et le mot de passe.

&nbsp;

## Modification d'un compte

![Modification d'un compte](https://raw.githubusercontent.com/Nahay/Assets/master/Charlemagne/Admin/Comptes_Modifier.png)

<br/>

    ⚠️  Il ne sera pas possible de voir en clair le mot de passe d'un utilisateur. Il faudra pour cela créer un nouveau mot de passe. Le nom d'utilisateur étant unique ne peut être modifié.

&nbsp;

## Suppression d'un compte

![Suppression d'un compte](https://raw.githubusercontent.com/Nahay/Assets/master/Charlemagne/Admin/Comptes_Supprimer.png)

En cliquant sur 🗑️ une confirmation apparaît sur l'écran, et nous laisse le choix d'annuler ou de supprimer le compte.

<br/>

    ⚠️  La suppression d'un utilisateur le rend invisible dans la liste d'affichage des comptes, mais il ne disparait pas de la base de données. Un administrateur sera cependant totalement supprimé.

<br/>

# Dates

Cette page va permettre l'ajout, la modification et la suppression d'une date.

<br/>

## Ajout d'une date

![Ajout d'une date](https://raw.githubusercontent.com/Nahay/Assets/master/Charlemagne/Admin/Dates_Ajouter.png)

- L'administrateur pourra créer une date qui sera disponible à la vente à emporter.

- Cette date pourra être visible ou non à l'utilisateur. Si elle est choisie comme non visible, l'utilisateur ne la verra pas dans les dates disponibles à la vente à emporter : la case ne sera pas rouge, et elle n’apparaîtra pas dans le format liste.

- Une date aura un intervalle pour l'heure de retrait. L'utilisateur ne pourra pas choisir une heure de retrait extérieure à cet intervalle.

- On pourra ensuite ajouter un nombre illimité de plat à une date, parmi les plats ayant déjà été créés dans la base de données, via la page Plats. On associera à ce plat la quantité qui sera disponible à l'achat.

&nbsp;

## Modification d'une date

&nbsp;![Modification d'une date](https://raw.githubusercontent.com//Nahay/Assets/master/Charlemagne/Admin/Dates_Modifier.png)

<br/>

    ⚠️  Il ne sera pas possible de supprimer un plat d'une date s'il a déjà été commandé.

    ⚠️  Il ne sera pas possible de modifier la quantité à un nombre inférieur si le nombre de commande dépasse cette nouvelle quantité.
        ex : La quantité initiale est de 10. Il y a eu 10 commandes. On pourra modifier la quantité à 11, mais pas à 9.

&nbsp;

## Suppression d'une date

![Suppression d'une plat](https://raw.githubusercontent.com/Nahay/Assets/master/Charlemagne/Admin/Dates_Supprimer.png)

<br/>

    ⚠️  Il ne sera pas possible de supprimer une date s'il y a déjà eu une commande dessus.

<br/>

# Plats

Cette page permet l'ajout, la modification et la suppression de plat. 

Elle contient une liste de tous les plats présents dans la base de données, ainsi qu'un formulaire pour en créer.

## Ajout d'un plat

![Ajout d'un plat](https://raw.githubusercontent.com//Nahay/Assets/master/Charlemagne/Admin/Plats_Ajouter.png)

- Lors de l'ajout d'un plat, il faut renseigner un nom (qui est unique), un prix et une description (facultative).

<br/>


## Modification d'un plat

![Modification d'un plat](https://raw.githubusercontent.com/Nahay/Assets/master/Charlemagne/Admin/Plats_Modifier.png)

- En cliquant sur un plat dans la liste, il peut être modifié à notre guise, les informations actuelles seront remplies automatiquement dans le formulaire. 

<br/>

## Suppression d'un plat

![Suppression d'un plat](https://raw.githubusercontent.com/Nahay/Assets/master/Charlemagne/Admin/Plats_Suppression.png)

- En cliquant sur l'icone 🗑️ , une confirmation apparaît sur l'écran, et nous laisse le choix d'annuler ou de supprimer le plat.

- La suppression de celui-ci le rend invisible dans la liste des entrées/plats/desserts, mais il apparaîtra tout de même dans l'onglet représenté par l'icone 👁️.

<br/>

    ⚠️ La suppression d'un plat n'aura aucune conséquence sur les dates ou les commandes.

<br/>

## Plats invisibles

![Plats invisibles](https://raw.githubusercontent.com/Nahay/Assets/master/Charlemagne/Admin/Plats_Visibilite.png)

- Cet onglet va afficher la liste des tous les plats passés en invisible.

- En cliquant sur l'icone 👁️ à la droite du plat, il sera possible de le refaire passer en visible, le faisant réapparaitre dans les onglets entrées/plats/desserts.
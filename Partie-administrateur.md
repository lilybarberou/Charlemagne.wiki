# Accueil

![Page d'accueil admin](https://raw.githubusercontent.com/Nahay/Portfolio/master/src/assets/Projects/Charlemagne/Admin/Accueil.png)

Page d'accueil du panel admin.

Il va permettre de personnaliser les messages de bienvenus et de détails en bas de commande.

# Commandes
La page de gestion des commanges est présentée de la manière suivante : 

- Une partie gauche qui contient un calendrier avec toutes les dates où il y a des ventes à emporter.
- Une partie droite qui contient les détails des commandes des différents utilisateurs

Lorsqu'un utilisateur passe une commande à une certaine date, sa commande est affichée dans les détails de celle-ci.

<br/>

## Modification d'une commande

![Modifier une commande](https://raw.githubusercontent.com/Nahay/Portfolio/master/src/assets/Projects/Charlemagne/Admin/Commandes_Modifier.png)

L'administrateur pourra modifier les informations concernant la commande d'un utlisateur, comme la description de la commande, s'il a son propre contenant, la quantité de chaque plats, l'heure de récupération, et si la commande est payée ou non.


## Suppression d'une commande

![Supprimer une commande](https://raw.githubusercontent.com/Nahay/Portfolio/master/src/assets/Projects/Charlemagne/Admin/Commandes_Supprimer.png)

En cliquant sur 🗑️ une confirmation apparaît sur l'écran, et nous laisse le choix d'annuler ou de supprimer la commande.

# Comptes

Cette page va permettre la gestion des comptes utilisateurs et administrateurs.

&nbsp;

## Ajout d'un compte

![Ajout d'un compte](https://raw.githubusercontent.com/Nahay/Portfolio/master/src/assets/Projects/Charlemagne/Admin/Comptes_Ajouter.png)

L'administrateur pourra créer des comptes pour les utilisateurs en précisant l'email, le nom d'utilisateur, son mot de passe, nom, prénom et numéro de téléphone.
En cliquant sur la petite icone de droite, il pourra également créer des comptes admins pour lesquels il faudra uniquement renseigner le nom d'utilisateur et le mot de passe.

&nbsp;

## Modification d'un compte

![Modification d'un compte](https://raw.githubusercontent.com/Nahay/Portfolio/master/src/assets/Projects/Charlemagne/Admin/Comptes_Modifier.png)

⚠️  Il ne sera pas possible de voir en clair le mot de passe d'un utilisateur. Il faudra pour cela créer un nouveau mot de passe. Le nom d'utilisateur étant unique ne peut être modifié.

&nbsp;

## Suppression d'un compte

![Suppression d'un compte](https://raw.githubusercontent.com/Nahay/Portfolio/master/src/assets/Projects/Charlemagne/Admin/Comptes_Supprimer.png)

En cliquant sur 🗑️ une confirmation apparaît sur l'écran, et nous laisse le choix d'annuler ou de supprimer le compte.

# Dates

Cette page va permettre l'ajout, la modification et la suppression d'une date.

## Ajout d'une date

![Ajout d'une date](https://raw.githubusercontent.com/Nahay/Portfolio/master/src/assets/Projects/Charlemagne/Admin/Dates_Ajouter.png)

L'administrateur pourra créer une date qui sera disponible à la vente à emporter.

Cette date pourra être visible ou non à l'utilisateur. Si elle est choisie comme non visible, l'utilisateur ne la verra pas dans les dates disponibles à la vente à emporter : la case ne sera pas rouge, et elle n'apparaitra pas dans le format liste.

Une date aura un intervalle de temps. L'utilisateur ne pourra pas choisir une heure de récupération extérieure à cet intervalle.

On pourra ensuite ajouter un nombre illimité de plat à une date, parmis les plats ayant déjà été créés dans la base de données, via la page Plats. On associera à ce plat la quantité qui sera disponible à l'achat.

&nbsp;

## Modification d'une date

&nbsp;![Modification d'une date](https://raw.githubusercontent.com/Nahay/Portfolio/master/src/assets/Projects/Charlemagne/Admin/Dates_Modifier.png)


⚠️  Il ne sera pas possible de supprimer un plat d'une date s'il a déjà été commandé.

⚠️  Il ne sera pas possible de modifier la quantité à un nombre inférieur si le nombre de commande dépasse cette nouvelle quantité.\
ex : La quantité initiale est de 10. Il y a eu 10 commandes. On pourra modifier la quantité à 11, mais pas à 9.

&nbsp;

## Suppression d'une date

![Suppression d'une plat](https://raw.githubusercontent.com/Nahay/Portfolio/master/src/assets/Projects/Charlemagne/Admin/Dates_Supprimer.png)

⚠️  Il ne sera pas possible de supprimer une date s'il y a déjà eu une commande dessus.

# Plats

Cette page permet l'ajout, la modification et la suppression de plat. 

Elle contient une liste de tous les plats, ainsi qu'un formulaire pour en créer.

## Ajout d'un plat

![Ajout d'un plat](https://raw.githubusercontent.com/Nahay/Portfolio/master/src/assets/Projects/Charlemagne/Admin/Plats_Ajouter.png)

Lors de l'ajout d'un plat, il faut renseigner un nom (qui est unique), un prix et une description (qui est facultative).

<br/>


## Modification d'un plat

![Modification d'un plat](https://raw.githubusercontent.com/Nahay/Portfolio/master/src/assets/Projects/Charlemagne/Admin/Plats_Modifier.png)

En cliquant sur un plat dans la liste, il peut être modifié à notre guise, les informations seront remplis automatiquement dans le formulaire. 

<br/>

## Suppression d'un plat

![Suppression d'un plat](https://raw.githubusercontent.com/Nahay/Portfolio/master/src/assets/Projects/Charlemagne/Admin/Plats_Suppression.png)

En cliquant sur 🗑️ une confirmation apparaît sur l'écran, et nous laisse le choix d'annuler ou de supprimer le plat, la suppression de celui-ci engendre la suppression de son affichage sur une date.

⚠️ Si le plat a déjà été commandé, la suppression va être impossible, et un message d'erreur sera affiché.

<br/>

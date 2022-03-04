# Accueil

![Accueil](https://raw.githubusercontent.com/Nahay/Assets/master/Charlemagne/Client/Accueil_Deconnecté.png)

- Page sur laquelle l'utilisateur va être redirigé par défaut.

- Cette page dispose d'un message d'accueil personnalisable par l'administrateur : ici "Nous faisons des ventes à emporter !".

- Si l'utilisateur est connecté, l'onglet historique sera accessible dans le menu.

<br/>

# Contact

![Page contact](https://raw.githubusercontent.com/Nahay/Assets/master/Charlemagne/Client/Contact.png)

- Cette page contient toutes les informations nécessaires afin de prendre contact avec les responsables.

- Au moment d'envoyer le message, le formulaire va vérifier que toutes les informations sont complètes et valides, grâce à une vérification regex. 

<br/>

# Commander

![Page commander](https://raw.githubusercontent.com/Nahay/Assets/master/Charlemagne/Client/Commander.png)

- Cette page contient d'une part un affichage permettant de sélectionner une date, et d'autre part les détails de la date sélectionnée.

Les dates peuvent être affichées sous deux formats différents :

- Le calendrier possédant toutes les dates disponibles pour une date à emporter, indiquées par une case rouge.

    <img src ="https://raw.githubusercontent.com/Nahay/Assets/master/Charlemagne/Client/Commander_Calendrier.png" width="60%" alt="Calendrier">

- La liste affichant uniquement les dates possédant des ventes à emporter à partir de J-7 près 

    <img src ="https://raw.githubusercontent.com/Nahay/Assets/master/Charlemagne/Client/Commander_Liste.png" width="60%" alt="Liste">

&nbsp;

Les plats présents à ce jour sont affichés lors du clic sur une de ces dates. 

<br/>

![Description d'un plat](https://raw.githubusercontent.com/Nahay/Assets/master/Charlemagne/Client/Commander_Details.png)\
*En passant la souris sur le nom d'un plat, sa description est affichée.* 

<br/>

Lors du clic sur le bouton Commander se situant sous la liste des plats, on accédera à la page permettant de passer sa commande.

<br/>

# Passer commande

![Page passer commande](https://raw.githubusercontent.com/Nahay/Assets/master/Charlemagne/Client/Passer_Commande.png)

Après le choix d'une date, l'utilisateur arrivera sur cette page, laquelle lui permettra de passer une commande.

- Des renseignements sur les commandes et la date en question seront fournis en haut de la page par l'administrateur.

- L'utilisateur va pouvoir choisir la quantité voulue de chacun des plats proposés en tapant le nombre lui-même, ou en cliquant sur les boutons + et - . S'il choisit une quantité supérieure au nombre restant, un message d'erreur apparaîtra.

- Une heure à laquelle on viendra chercher sa commande devra être renseignée. Cette heure sera définie dans un intervalle choisi par l'administrateur sur cette date. Si l'utilisateur choisit une heure hors de cet intervalle, un message d'erreur apparaîtra.

- L'utilisateur aura la possibilité de laisser un commentaire sur sa commande, et de préciser s'il a l'intention d'amener ses propres contenants, ainsi que de recevoir un email de confirmation de commande.

&nbsp;

Un récapitulatif de la commande apparaîtra si la commande est une réussite :

<img src="https://raw.githubusercontent.com/Nahay/Assets/master/Charlemagne/Client/Summary.png" alt="Summary" width="700" height="600"/>

<br/>

# Historique

![Page historique](https://raw.githubusercontent.com/Nahay/Assets/master/Charlemagne/Client/History.png)

- Cette page recense toutes les commandes d'un utilisateur. En cliquant sur celles-ci on peut en observer leur contenu.

- Il faut au préalable être connecté sur le site pour y avoir accès.

<br/>

<img src="https://raw.githubusercontent.com/Nahay/Assets/master/Charlemagne/Client/History_details.png" alt="Détails historique" width="700" height="600"/>

- En cliquant sur un des plats, on pourra voir son prix et sa description.

<br/>

# Thèmes

![Thème clair](https://raw.githubusercontent.com/Nahay/Assets/master/Charlemagne/Client/Theme_clair.png)

- En cliquant sur l'icone 💡 , le site basculera sur le thème clair, tandis que l'icone 🌙 fera basculer le site sur le thème sombre.
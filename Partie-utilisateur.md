# Accueil

![Accueil](https://raw.githubusercontent.com/Nahay/Assets/master/Charlemagne/Client/Accueil_Connecte.png)

Page sur laquelle l'utilisateur va être redirigé par défaut.

Cette page dispose d'un message d'accueil personnalisable par l'administrateur : ici "Nous faisons des ventes à emporter".

Selon qu'un utilisateur soit connecté ou non, l'onglet historique sera accessible dans le menu.

# Contact

![Page contact](https://raw.githubusercontent.com/Nahay/Portfolio/master/src/assets/Projects/Charlemagne/Utilisateur/Contact.png)

Cette page contient toutes les informations nécessaires afin de prendre contact avec les responsables. 

Au moment d'envoyer le message, le formulaire va vérifier que toutes les informations sont complètes et valides, grâce à une vérification regex. 

# Commander

![Page commander](https://raw.githubusercontent.com/Nahay/Portfolio/master/src/assets/Projects/Charlemagne/Utilisateur/Commander.png)

Cette page contiendra d'une part un affichage permettant de sélectionner une date, et d'autre part les détails d'une date sélectionnée.

Les dates peuvent être affichées sous deux formats différents :

- Le calendrier possédant toutes les dates disponibles pour une date à emporter, indiquée par une case rouge.

    <img src ="https://raw.githubusercontent.com/Nahay/Assets/master/Charlemagne/Client/Commander_Calendrier.png" width="50%" alt="Calendrier">

- La liste affichant uniquement les dates possédant des ventes à emporter à partir de J-2 près 

    <img src ="https://raw.githubusercontent.com/Nahay/Assets/master/Charlemagne/Client/Commander_Liste.png" width="50%" alt="Liste">

&nbsp;

Les plats présents à ce jour sont affichés lors du clic sur une de ces dates. 

<br/>

![Description d'un plat](https://raw.githubusercontent.com/Nahay/Assets/master/Charlemagne/Client/Commander_Details.png)\
*En passant la souris sur le nom d'un plat, sa description est affichée.* 

<br/>

Lors du clic sur le bouton Commander, on accédera à la page Passer commande.

# Passer commande

![Page passer commande](https://raw.githubusercontent.com/Nahay/Assets/master/Charlemagne/Client/Passer_Commande.png)

Après le choix d'une date, l'utilisateur arrivera sur cette page, laquelle lui permettra de passer une commande.

Il sera possible de choisir l'heure à laquelle on viendra chercher sa commande. Cette heure sera définie dans un intervalle choisi par l'administrateur du site sur cette date. Si l'utilisateur choisit une date hors de cet intervalle, un message d'erreur apparaîtra.

L'utilisateur va pouvoir choisir la quantité voulue de chacun des plats proposés. S'il choisit une quantité supérieure à celle restante, un message d'erreur apparaîtra.

Il y aura la possibilité de laisser un commentaire sur sa commande, et de préciser si on a l'intention d'amener ses propres contenants, ou de recevoir un email de confirmation de commande.

L'administrateur pourra aussi préciser par un message personnalisable des détails sur les commandes (paiement, etc...), affiché en bas à gauche.

# Historique 

![Page historique](https://raw.githubusercontent.com/Nahay/Assets/master/Charlemagne/Client/Historique.png)

Cette page recense toutes les commandes d'un utilisateur. En cliquant sur celles-ci on peut en observer leur contenu.

Il faut au préalable être connecté sur le site pour y avoir accès.
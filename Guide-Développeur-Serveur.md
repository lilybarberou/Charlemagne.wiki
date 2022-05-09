# Structure

C'est le fichier `index.js` qui va gérer toute la structure de l'api.

On va définir des routes qui vont faire correspondre les requêtes voulues à l'url passée dans les appels à l'api. Par exemple, pour la route `usersRoute`, on a attribué l'url `users` :

```js
// on importe la route
const  usersRoute  =  require("./routes/users");

// on crée un middleware où on attribue la route
app.use('/users', usersRoute);
```

## Cors

Dans le fichier d'environnement `.env` , on a créé la variable d'environnement `ALLOWED_ORIGIN` qui va servir ici à autoriser un site à passer des appels à l'api, la valeur de la variable étant l'url du site (ou une adresse IP). Le but est donc de renseigner l'adresse du front.

```js
app.use(cors(process.env.ALLOWED_ORIGIN));
```

<br/>

# Routes

La libraire `Mongoose` est utilisée pour échanger avec la base de données `MongoDB`.

Le plus simple pour comprendre comment la libraire marche est d'aller voir comment sont écrites les fonctions des routes actuelles ou de lire la documentation [ici](https://mongoosejs.com/docs/) .

## Chemin

Dans chaque requête, on va spécifier le chemin qu'il faudra taper pour y accéder. À savoir qu'on ne peut pas avoir plusieurs requêtes de même méthode (GET, POST...) sur le même chemin. Il faudra ajouter au chemin une partie supplémentaire.

Ci-dessous le chemin correspond donc à celui choisi dans `index.js` pour cette route. Si on voulait créer une deuxième requête GET, il faudrait par exemple avoir un chemin comme `/numero-deux` .

```js
router.get("/", async (req, res) => {
	// ...
});

// ignorée
router.get("/", async (req, res) => {
	// ...
});

// OK
router.get("/numero-deux", async (req, res) => {
	// ...
});
```

## Requêtes privées

Si une requête de la route doit être privée, c'est-à-dire qu'on est censé être connecté en tant qu'administrateur pour y avoir accès, alors on doit importer la fonction `getRequestingAdmin` dans le fichier de la route. Si on doit être connecté en tant qu'utilisateur, alors on appelera la fonction `getRequestingUser` .

Cette fonction sera appelée au début du `try` dans le cors de la requête, avant d'envoyer les nouvelles informations à la base de données. Si l'on n'est pas connecté, la fonction échoue et on passe dans le `catch`.

```js
// importation en début de fichier
const { getRequestingAdmin } =  require('./auth');
```

```js
// appel de la fonction dans le try catch
router.post('/', async (req, res) => {
		// ...
	});
	try {
		await  getRequestingAdmin(req, res);
		const  savedDish  =  await dish.save();
		res.json(savedDish);
	} catch(err) {
		res.json({ err });
	}
});
```

<br/>

# Models

Un `model` correspond à une collection qui sera créée dans la base de données. Par convention, on appelera la variable du schema `nomTableSchema` , mais le plus important sera le nom donné lors de l'export du schema, ici `Date`. Ce sera le nom donné à la collection dans la base de données.

```js
const  DateSchema  =  Schema({
	dateC: {
		type:  Number,
		required:  true,
		unique:  true
	},
	// ...
});
module.exports  =  model('Date', DateSchema);
```

## Clés

Comme c'est une base de données `NoSQL`, chaque document sera en `json`, donc en format `clé / valeur` .

Pour chaque clé, on devra spécifier son type (liste des types [ici](https://mongoosejs.com/docs/schematypes.html)).

Ensuite, on pourra indiquer s'il est obligatoire de le rentrer : `required : true` . Par défaut, si on ne spécifie rien, la valeur sera `false` . On pourra indiquer une valeur par défaut, si rien n'est entré, par un `default : valeur` .

Il sera utile de spécifier si la valeur devra être unique par un `unique : true` , par exemple pour un nom d'utilisateur.
# Models Mongoose

## Admin

```js
const AdminSchema = Schema({
    username: {
        type: String,
        unique: true,
        required: true
    },
    password: {
        type: String,
        required: true
    }
});
```

## User

```js
const UserSchema = new Schema({
    username: {
        type: String,
        unique: true,
        required: true
    },
    password: {
        type: String,
        required: true
    },
    name: {
        type: String,
        required: true
    },
    firstname: {
        type: String,
        required: true
    },
    email: {
        type: String,
        required: true
    },
    tel: {
        type: String,
        default: "non défini"
    },
    creationDate: {
        type: Date,
        default: Date.now
    },
    visible: {
        type: Boolean,
        required: false,
        default: true
    }
});
```

## Command

```js
const CommandSchema = new Schema({
    user: {
        type: Schema.Types.ObjectId,
        ref: 'User',
        required: true
    },
    dateC: {
        type: Number,
        required: true
    },
    timeC: {
        type: String,
        required: true
    },
    paid: {
        type: Boolean,
        required: true
    },
    container: {
        type: Boolean,
        required: true
    },
    comment: {
        type: String,
    },
    total: {
        type: Number,
        required: true
    },
    list: [{ 
        type: Schema.Types.ObjectId,
        ref: 'CommandList'
    }]
});
```

## CommandsList

```js
const CommandListSchema = new Schema({
    command: {
        type: Schema.Types.ObjectId,
        ref: 'Command',
        required: true
    },
    dishID: {
        type: String,
        required: true
    },
    quantity: {
        type: Number,
        required: true
    }
});

```

## Dish

```js
const DishSchema = Schema({
  name: {
    type: String,
    unique: true,
    required: true
  },
  price: {
    type: Number,
    required: true
  },
  description: {
    type: String,
    required: false
  },
  type: {
    type: String,
    required: true
  },
  visible: {
    type: Boolean,
    required: false,
    default: true
  }
});
```

## DishDate

```js
const DishDateSchema = Schema({
  dateC: {
    type: Number,
    required: true
  },
  idDish: {
    type: Schema.Types.ObjectId,
    ref:'Dish',
    required: true
  },
  numberKitchen: {
    type: Number,
    required: true,
  },
  numberRemaining: {
    type: Number,
    required: true,
  }
});
```

## Date
```js
const DateSchema = Schema({
    dateC: {
        type: Number,
        required: true,
        unique: true
    },
    visibility: {
        type: Boolean,
        required: true
    },
    timeMin: {
        type: String,
        required: true
    },
    timeMax: {
        type: String,
        required: true
    },
    comment: {
        type: String,
        required: false
    }
});
```

## Params

```js
const ParamSchema = Schema({
    sentence: {
        type: String,
        required: true
    },
    type: {
        type: String,
        required: true
    }
});
```
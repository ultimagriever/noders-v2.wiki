In our last section, we wrote up a Mongoose model representing a registered
user. In this section, we are going to implement the model in reading and
writing `User` documents to the database.

### Creating the `User` controller

The controller is the piece of code that will contain the logic to handle
requests. We are going to express it as an object containing functions that
we will later use as middlewares for the `/user` router.

Create a directory called `controllers` in your `src` folder and add a
`UserController.js` file to it.

```bash
mkdir src/controllers
nano src/controllers/UserController.js
```

```javascript
const User = require('../models/User');

module.exports = {
  // This method will retrieve all of the users in the collection and
  // send an array as the response.
  async list(req, res, next) {
    try {
      const users = await User.find({});

      res.json(users);
    } catch (err) {
      next(err);
    }
  },
  // Retrieves a single user by its document ID.
  async get(req, res, next) {
    try {
      const user = await User.findById(req.params.id);

      res.json(user);
    } catch (err) {
      next(err);
    }
  },
  // Creates a new user and saves it to the database. Prior to calling
  // .save(), Mongoose will execute that hook that we added in the model.
  async create(req, res, next) {
    try {
      const { email, password } = req.body;
      const newUser = new User();
      newUser.email = email;
      newUser.password = password;

      await newUser.save();

      res.status(201).json({ success: true, email });
    } catch (err) {
      next(err);
    }
  },
  // Updates an existing user in the database.
  // The difference between updating like this instead of using
  // .findByIdAndUpdate() is that the latter doesn't trigger our
  // password encryption middleware and the password would end up being
  // saved as plaintext.
  async update(req, res, next) {
    try {
      const { id } = req.params;
      const { email, password } = req.body;
      const user = await User.findById(id);
      if (email) user.email = email;
      if (password) user.password = password;
      await user.save();

      res.json(user);
    } catch (err) {
      next(err);
    }
  },
  // Deletes a user from the database and returns the ID of the
  // user that was deleted.
  async delete(req, res, next) {
    try {
      const { id } = req.params;
      await User.findByIdAndRemove(id);

      res.json({ success: true, id });
    } catch (err) {
      next(err);
    }
  },
  // Checks if the user exists and compares the supplied password against
  // the encrypted one in the database. If the user does not exist (invalid email)
  // or if the password didn't match, the server will respond with a 401
  // code (Unauthorized). It is also important to explicitly select the
  // password here, as it is a protected field, yet we need it here for
  // the comparison.
  async authenticate(req, res, next) {
    try {
      const { email, password } = req.body;
      const user = await User.findOne({ email }).select('+password');

      const unauthorized = { status: 401, message: 'Invalid username and/or password' };

      if (!user) {
        return next(unauthorized);
      }

      user.comparePassword(password, function (err, isMatch) {
        if (err) return next(err);

        if (!isMatch) return next(unauthorized);

        res.json({ success: true });
      });
    } catch (err) {
      next(err);
    }
  }
};
```

##### Async functions

Notice that the functions above have the `async` keyword, as well as
some of the calls inside those functions being preceded by the `await`
keyword. These are shorthands for the handling of Promises without incurring
in [callback hell](http://callbackhell.com/), or the nesting of callback
functions. Async functions always returns Promises, and, by calling a function
that would usually return a Promise with the `await` keyword, the value
the Promise represents is available "right away", which means that, in practice,
it will wait before returning the value to you.

```javascript
function sleep(length = 1000) {
  return new Promise(resolve => setTimeout(() => resolve(`Slept for ${length / 1000} seconds`), length));
}

function sleepCallbackHell() {
  sleep()
    .then((message) => {
      console.log(message);
       
      sleep()
        .then((message2) => {
          console.log(message2);
        });
    });
}

function sleepWithChainedThens() {
  sleep()
    .then((message) => {
      console.log(message);
      return sleep();
    })
    .then(message2 => console.log(message2));
}

async function sleepAsync() {
  console.log(await sleep());
  console.log(await sleep());
}
```

### Create the User router

The User router will implement the functions in the controller as request
middlewares, as explained in the [Introduction to Middlewares](/ultimagriever/noders-v2/wiki/Introduction-to-Middlewares)
section.

```bash
mkdir src/routers
nano src/routers/user.js
```

```javascript
const express = require('express');
const UserController = require('../controllers/UserController');

const router = express.Router();

router.get('/', UserController.list);
router.get('/:id', UserController.get);
router.post('/', UserController.create);
router.post('/authenticate',  UserController.authenticate);
router.put('/:id', UserController.update);
router.delete('/id', UserController.delete);

module.exports = router;
```

In the `app.js` file, add the router to the Express app.

```bash
nano src/app.js
```

```javascript
const express = require('express');
const userRouter = require('./routers/user');

// ....
app.use(express.json());
app.use('/users', userRouter);
// ...
```

Restart your app container with `docker-compose restart api` and
test your endpoints.

```bash
curl http://localhost:3000/users
curl -X POST -H 'Content-Type: application/json' -d '{"email": "test@test.com", "password": "123"}' http://localhost:3000/users
curl -X PUT -H 'Content-Type: application/json' -d '{"email": "test2@test.com", "password": "1234"}' http://localhost:3000/users/<user id>
curl -X DELETE http://localhost:3000/users/<user id>
curl -X POST -H 'Content-Type: application/json' -d '{"email": "test2@test.com", "password": "1234"}' http://localhost:3000/users/authenticate
```

**>> Next step:** [API Authentication](/ultimagriever/noders-v2/wiki/API-Authentication)

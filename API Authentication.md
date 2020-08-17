In stateless applications such as ours, there's no way to save session information
about the user. What we do instead is request that a token identifying the user
be passed in every request that requires the user to be authenticated, also known
as a _bearer token_. The most commonly known way to create such user tokens
is via [JWT](https://jwt.io).

### Authenticating with JWT

The library we're going to use to perform JWT authentication is [Passport.js](http://www.passportjs.org/).
Passport.js contains a series of Express middlewares that will help us secure
our private endpoints.

Authentication methods can be tailored to your business logic through the
instantiation of strategies: for each authentication method, there's a
different set of business logic involved to do the actual authentication
(i.e. Facebook authentication is leagues different from local e-mail/password
authentication).

### Implementing Passport Strategies

First of all, we need to install the packages that we're going to use:

```bash
npm install passport passport-local passport-jwt jwt-simple
```

Create a folder called `services` in your `src` directory and a `passport.js`
file inside it.

```bash
mkdir src/services
nano src/services/passport.js
```

```javascript
const passport = require('passport');
const { Strategy: JwtStrategy, ExtractJwt } = require('passport-jwt');
const LocalStrategy = require('passport-local');
const User = require('../models/User');

// Local strategy - authenticate the user with email/password
// and return the token representing them.
const localLogin = new LocalStrategy({ usernameField: 'email' }, async (email, password, done) => {
  try {
    const user = await User.findOne({ email }).select('+password');

    if (!user) return done(null, false);

    user.comparePassword(password, (err, isMatch) => {
      if (err) return done(err, false);
      if (!isMatch) return done(null, false);

      done(null, user);
    });
  } catch (err) {
    done(err, false);
  }
});

// JWT options - this says that the middleware should look for the token
// in the Authorization header, as well as passing the key used to unlock
// the token.
const jwtOptions = {
  jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
  secretOrKey: process.env.JWT_SECRET_KEY
};

// JWT strategy - authenticate the user via the token that they pass
// to the request header.
const jwtLogin = new JwtStrategy(jwtOptions, async (payload, done) => {
  try {
    const user = await User.findById(payload.sub);

    return user ? done(null, user) : done(null, false);
  } catch (err) {
    return done(err, false);
  }
});

passport.use(localLogin);
passport.use(jwtLogin);
```

The `JWT_SECRET_KEY` environment variable must be added to the `.env` file.
It is a random string that could be anything, but the recommendation is that
it is at least 32 characters long.

```bash
nano .env
```

```dotenv
JWT_SECRET_KEY=keyboardcat
```

We call this new file in `src/app.js` by just requiring it in the beginning
of the file, right after the Express import.

```bash
nano src/app.js
```

```javascript
const express = require('express');
require('./services/passport');
// ...
```

Now, we are going to make a few changes to the user controller and router.
The `authenticate` method will only return the user's token, since Passport
is already doing the authentication part.

```bash
nano src/controllers/UserController.js
```

```javascript
const jwt = require('jwt-simple');
const User = require('../models/User');

function encodeJwt(user) {
  const timestamp = (new Date()).getTime();

  return jwt.encode({
    sub: user._id,
    iat: timestamp
  }, process.env.JWT_SECRET_KEY);
}

module.exports =  {
  // ...
  authenticate(req, res) {
    res.json({ token: encodeJwt(req.user) });
  }
};
```

Notice that the user has been added to the request: in every middleware
that's protected, Passport will include an instance of the user the token
represents.

In the router, we have to add the Passport middlewares for authentication
to work.

```bash
nano src/routers/user.js
```

```javascript
const express = require('express');
const passport = require('passport');
const UserController = require('../controllers/UserController');

const router = express.Router();

const localAuth = passport.authenticate('local', { session: false });
const jwtAuth = passport.authenticate('jwt', { session: false });

router.post('/', UserController.create);

// In this case, when two middleware functions are passed, they will
// execute in sequence.
router.post('/authenticate', localAuth, UserController.authenticate);

router.use(jwtAuth);
router.get('/', UserController.list);
router.get('/:id', UserController.get);
router.put('/:id', UserController.update);
router.delete('/:id', UserController.delete);

module.exports = router;
```

Rebuild your container and test your routes.

```bash
curl -X POST -H 'Content-Type: application/json' -d '{"email": "test2@test.com", "password": "1234"}' http://localhost:3000/users/authenticate
curl -H 'Authorization: Bearer <token>' http://localhost:3000/users

# This will return an error
curl http://localhost:3000/users
```

**>> Next step:** [Create a Todo App](/ultimagriever/noders-v2/wiki/Create-a-Todo-App)

In the [MVC design pattern](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller),
which we are going to follow in this tutorial, a _model_ is a representation
of an entity in the database. Even though the database we're using is non-relational
and schemaless, we are going to define a structure for each of our models,
starting with the `User` model that's going to represent a registered
user.

### Create the `User` model

Mongoose models are formed by a _schema_ representing the document structure
and any optional _hooks_ (functions that run at certain stages of the model).
The `User` model will have a hook that encrypts the user's password before
saving it to the database, as well as a method that compares if the user
supplied the correct password upon logging in. The encryption lib we're using
in this tutorial is `bcrypt-nodejs`, so install it via NPM on your project root.

```bash
npm install bcrypt-nodejs
```

After that, create a `models` directory under `src` and a `User.js` file
where we will declare our `User` model.

```bash
mkdir src/models
nano src/models/User.js
```

```javascript
const mongoose = require('mongoose');
const bcrypt = require('bcrypt-nodejs');

const { Schema } = mongoose;

// This is the structure that the documents inside the 'users' collection
// will follow. We have established here that the documents must have
// an 'email' value that must be unique across the collection, as well as
// a 'password'. The 'timestamps' option adds two other fields to the
// documents: a 'created_at' and an 'updated_at' fields that are automatically
// filled in by Mongoose.
const UserSchema = new Schema({
  email: {
    type: String,
    unique: true,
    required: true,
    lowercase: true
  },
  password: {
    type: String,
    required: true
  }
}, { timestamps: true });

// Before saving the document to the database, the schema will run this
// middleware function that will take the password and encrypt it using
// bcrypt. Never save passwords in plaintext in your applications!
UserSchema.pre('save', function(next) {
  const user = this;

  bcrypt.genSalt(10, function (err, salt) {
    if (err) return next(err);

    bcrypt.hash(user.password, salt, null, function (err, hash) {
      user.password = hash;
      next();
    });
  });
});

// This method will be used to compare a plaintext password to the encrypted
// password in the database. Used when the user signs in to the application.
UserSchema.methods.comparePassword = function (candidatePassword, callback) {
  bcrypt.compare(candidatePassword, this.password, function (err, isMatch) {
    if (err) return callback(err);

    callback(null, isMatch);
  });
};

const User = mongoose.model('user', UserSchema);

module.exports = User;
```

Now that the model is created, we can use it to interact with the database,
creating, retrieving, updating and deleting users.

**>> Next step:** [Implementing the User Model](/ultimagriever/noders-v2/wiki/Implementing-the-User-Model)

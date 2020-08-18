Now that we know the basics of model, controller, routes and authentication/authorization
in Node.js APIs, we're going to put it into practice with a basic To-Do list
app, where the user can create new To-Dos, update them and delete them as they
like. This section will also cover relationships in MongoDB and how different
they are from regular RDBMS table relationship.

### Create the Todo model

```bash
nano src/models/Todo.js
```

```javascript
const mongoose = require('mongoose');
const { Schema } = mongoose;

const TodoSchema = new Schema({
  title: String,
  // This field only accepts the values provided in the enum array. Providing
  // any other value will throw a ValidationException.
  status: {
    type: String,
    required: true,
    enum: ['todo', 'doing', 'done'],
    default: 'todo'
  },
  // This indicates a relationship between the Todos and
  // Users collection. This field is a reference to a User document,
  // in this case the user who created the Todo. References are always
  // of the type Schema.Types.ObjectId.
  owner: {
    type: Schema.Types.ObjectId,
    ref: 'user'
  }
});

const Todo = mongoose.model('todo', TodoSchema);

module.exports = Todo;
```

### Create the Todo controller

Todo items can only be seen by their owners. This means that we will need
authentication on all the routes and we also need to ensure that the user
updating/deleting a Todo item is that item's owner.

```bash
nano src/controllers/TodoController.js
```

```javascript
const Todo = require('../models/Todo');

module.exports = {
  async list(req, res, next) {
    try {
      const todos = await Todo.find({ owner: req.user._id });

      res.json(todos);
    } catch (err) {
      next(err);
    }
  },
  async find(req, res, next) {
    try {
      const todo = await Todo.findById(req.params.id);

      if (!(todo && String(todo.owner._id) === String(req.user._id))) {
        return res.status(404).json({ message: 'Todo not found' });
      }

      res.json(todo);
    } catch (err) {
      next(err);
    }
  },
  async create(req, res, next) {
    try {
      const params = { ...req.body, owner: req.user._id };

      const newTodo = await Todo.create(params);

      res.status(201).json(newTodo);
    } catch (err) {
      next(err);
    }
  },
  async update(req, res, next) {
    try {
      const updatedTodo = await Todo.updateOne({ _id: req.params.id, owner: req.user._id }, { ...req.body, owner: req.user._id }, { runValidators: true });

      res.json(updatedTodo);
    } catch (err) {
      next(err);
    }
  },
  async delete(req, res, next) {
    try {
      const todo = await Todo.findById(req.params.id);

      if (!todo) {
        return res.status(404).json({ message: 'Todo not found' });
      }

      if (String(todo.owner._id) !== String(req.user._id)) {
        return res.status(403).json({ message: "Forbidden" });
      }

      await Todo.deleteOne({ _id: req.params.id });

      res.json({ success: true, id: req.params.id });
    } catch (err) {
      next(err);
    }
  }
};
```

### Create the Todo router

All of the Todo routes are protected by the JWT middleware, so we're doing
it like this:

```bash
nano src/routers/todo.js
```

```javascript
const express = require('express');
const passport = require('passport');
const TodoController = require('../controllers/TodoController');

const router = express.Router();
const jwtAuth = passport.authenticate('jwt', { session: false });

router.use(jwtAuth);

router.get('/', TodoController.list);
router.get('/:id', TodoController.find);
router.post('/', TodoController.create);
router.put('/:id', TodoController.update);
router.delete('/:id', TodoController.delete);

module.exports = router;
```

```bash
nano src/app.js
```

```javascript
// ...
const todoRouter = require('./routers/todo');

// ...
app.use('/todos', todoRouter);
```

Try experimenting with two distinct users to see the differences in payload.

**>> Next step:** [Unit Testing](/ultimagriever/noders-v2/wiki/Unit-Testing)

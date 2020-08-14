This section will cover how to connect to a MongoDB database through
[Mongoose](https://mongoosejs.com/), a Promise-based ORM for MongoDB.

> Promises, in JavaScript, are representations of values that will become
> available at a certain point in the future, such as responses to HTTP
> requests, results from databases and the return value of any asynchronous
> operation.

### About MongoDB

MongoDB is a NoSQL, document-based database. This means that it's not tabular
(there's no such thing as tables as we know them in regular SQL databases)
and, therefore, it does not store data in the same way as relational databases.
Instead, it stores data as _collections of documents_, where each document
is represented in JSON. Think of a collection as a table and a document
as a record, except collections are schemaless and documents can be stored
in any format.

### Adding the MongoDB service to Docker Compose

Instead of installing MongoDB to our machines, we're going to define a
MongoDB container in our `docker-compose.yml` file. This doesn't mean that
the application will use a MongoDB container in production, but you can
use it in development.

```bash
nano docker-compose.yml
```

```yaml
version: '3.7'

services:
  # Under your present app container definition, add this
  db:
    # Use the MongoDB official image instead of a custom one
    image: mongo:3-xenial
    # This ensures that the container will restart should you stop the
    # Docker Engine service or shut your machine down.
    restart: always
    # Declare environment variables for the container.
    environment:
      MONGODB_INIT_ROOT_USERNAME: root
      MONGODB_INIT_ROOT_PASSWORD: example
    ports:
      - 27017:27017
```

If you run `docker-compose up -d`, you will notice that Docker Compose created
a second container using the `mongo:3-xenial` image. When you wish to destroy
the containers, just run `docker-compose down`.

### Creating our Environment Variable file

Containerized applications are, more often than not, [12-factor](https://12factor.net/)
apps. What this means is:

1. We use the same codebase across all environments (dev/test/prod)
1. Our dependencies are explicitly declared in `package.json`
1. **The configuration is stored in environment variables**
1. Our services (in this case, the database) can be attached and detached at
will and any given instance will work
1. Each of our releases is a newly built container image
1. The application is completely stateless (does not store anything locally)
1. The container serves the application in port 3000
1. Because of the stateless nature of the container, it is possible to run
multiple of them in parallel to accommodate surges in requests
1. Again, because the container is stateless, there's no loss in destroying
it and creating one anew
1. The container image is the same across all environments (dev/test/prod)
and executes on any machine regardless of operating system
1. Logs are streamed by the container
1. Scripts are declared in `package.json` and executed via `npm`

In Docker, the easiest possible way to add interchangeable configuration
parameters is through environment variables. They can be either declared
in the `Dockerfile` and/or passed on initialization. When declaring the
environment variables in Docker Compose, there are two ways in which it
can be done:

* `environment`: the values may be declared directly in `docker-compose.yml`,
like in the example above. This is useful when you have default values that
are not sensitive (i.e. API keys)
* `env_file`: instead of supplying the values directly, you may indicate to
`docker-compose.yml` the path to a file that will store the environment variables.
Useful when you have information you don't want to check out to source control,
such as sensitive information, or you need to change the environment variables
frequently and there's no need to keep checking such changes in.

Since we are going to have potentially sensitive information in the
application's environment, the ideal solution is to have an environment
file instead of adding it to `docker-compose.yml`.

In your project root, create a `.env` file:

```bash
nano .env
```

```dotenv
MONGODB_URI=mongodb://db:27017/nodersv2
```

> Containers declared in `docker-compose.yml` are visible to one another
> through its name as declared under `services`. This is why the database URL
> here is pointing to `db` instead of `localhost`.

This should also not go to source code, so add it to your `.gitignore` file,
and it should not go to your container, so add it to your `.dockerignore` file
as well.

```bash
echo ".env*" >> .gitignore
echo ".env*" >> .dockerignore

# Instruct .gitignore to not ignore .env.example
echo "!.env.example" >> .gitignore
```

The `.env.example` file will contain the variable names that the application
is using, so that any other developer who may work on your code can configure
their environment properly.

```bash
nano .env.example
```

```dotenv
MONGODB_URI=
```

In your `docker-compose.yml` file, add the `env_file` property to your
`api` service. It is also important to indicate to `docker-compose.yml`
now that the `api` service is dependent on the `db` service, since the
connection comes from your application. This will ensure that the database
container is initialized before starting your application container.

```bash
nano docker-compose.yml
```

```yaml
# ...
services:
  api:
    # ...
    env_file:
      - .env
    depends_on:
      - db
# ...
```

### Connecting to the MongoDB database

Install the `mongoose` package via NPM:

```bash
npm install mongoose
```

Then, inside your `src/index.js` file, connect to MongoDB using the `mongoose.connect`
function:

```bash
nano src/index.js
```

```javascript
const mongoose = require('mongoose');
const app = require('./app');

const port = process.env.PORT || 3000;

mongoose.connect(process.env.MONGODB_URI)
  .then(() => {
    console.log('Successfully connected to MongoDB.');
    app.listen(port, () => console.log('Express listening on port 3000'));
  })
  .catch((err) => {
    console.error(err);
    process.exit(1);
  });
```

Since the `mongoose.connect()` function returns a Promise, meaning it's
asynchronous, we have to wait until it's done executing before listening
to connections. This is because, if we elect to not wait, there could be a
race condition in which a user may send a request before the database connection
is fully established.

Any blocks of code that must wait for promises to finish must be inside a
function, called a _callback_ that will be passed to the `.then()` method.
The `.then()` method also returns a promise, meaning that you not only
can return values in the handler functions, but also chain `.then()`
calls that will be executed in succession.

If there are any runtime errors along the way, they will be caught and
handled by the function passed to the `.catch()` method, acting very
similarly to a try-catch block.

**>> Next step:** [Mongoose Models](/ultimagriever/noders-v2/wiki/Mongoose-Models)

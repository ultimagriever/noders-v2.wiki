In the last section, we have seen how to write isolated unit tests to assert
individual module behavior while mocking the integrations. In this type of
testing, we assert the actual behavior of the application as a whole, including
external library implementations, database interactions and actual expected
output.

We will still use Jest as our testing library, but this time we're going
to use another library called [Supertest](https://github.com/visionmedia/supertest),
a HTTP assertion library that emulates API calls.

```bash
npm install supertest -D
```

### Docker Compose for Integration Tests

Since integration tests actually need database connectivity, we're going to
have another `docker-compose.yml` file, this time named `docker-compose-test.yml`
but with a few changes.

```bash
nano docker-compose-test.yml
```

```yaml
version: '3.7'

services:
  test:
    build:
      context: .
      args:
        NODE_ENV: development
    command: npm run integration
    environment:
      MONGODB_URI: mongodb://db:27017/test
      JWT_SECRET_KEY: keyboardcatsplaying
    depends_on:
      - db
  db:
    image: mongo:3-xenial
    restart: always
    environment:
      MONGODB_INIT_ROOT_USERNAME: root
      MONGODB_INIT_ROOT_PASSWORD: example
```

Notice that, this time, we don't have any volumes or exposed ports. This
is because we want the test environment to be isolated, to avoid any external
interaction from dirtying the tests.

We have also set the environment directly in the file. This is because,
in [continuous integration](/ultimagriever/noders-v2/wiki/Continuous-Integration)
environments, there's no way we can have an `.env` file laying around.

In order to run the containers in this new file, you have to point out
the file with the `-f` flag:

```bash
docker-compose -f docker-compose-test.yml up
```

If you run the command right now, it will throw an error saying that the
`integration` script does not exist, so let's work on that.

### Setting up Integration Tests

We'll need to place these tests separately from the unit tests, since
they are going to be different tests and shouldn't be executed together.

```bash
mkdir -p test/components
mkdir test/factory
mkdir test/utils
```

* `components` will contain our tests, separated by domains (`todo`, `user`)
* `factory` will contain auxiliary functions to generate dummy data for our tests
* `utils` will contain utility functions whose implementation should not be
in the test code

#### Creating the factories

```bash
nano test/factory/User.js
```

```javascript
const faker = require('faker');
const jwt = require('jwt-simple');

module.exports = {
  getCreateData() {
    return {
      email: faker.internet.email(),
      password: faker.internet.password()
    };
  },
  getAuthToken(user) {
    const timestamp = (new Date()).getTime();

    return jwt.encode({ sub: user._id, iat: timestamp }, process.env.JWT_SECRET_KEY);
  }
};
```

```bash
nano test/factory/Todo.js
```

```javascript
const faker = require('faker');

module.exports = {
  getCreateData() {
    return {
      title: faker.lorem.words()
    };
  },
  get(owner) {
    return {
      ...this.getCreateData(),
      status: 'todo',
      owner
    }
  }
};
```

#### Clearing the database between each test

In order to ensure that each test will have a clean slate, we need to erase
all data that's been saved in between test cases. We're going to create a
function that deletes all of the collections in the database inside the
`test/utils` directory.

```bash
nano test/utils/clearDb.js
```

```javascript
const mongoose = require('mongoose');

function deleteCollection(collection) {
  return new Promise((resolve) => {
    mongoose.connection.collections[collection].remove(resolve);
  });
}

module.exports = () => Promise.all(Object.keys(mongoose.connection.collections).map(deleteCollection));
```

> The `Promise.all` function waits for every promise in an array to resolve
> before resolving itself. In this case, since we need to wait for every
> collection to be removed, we're implementing it.

> The `Array.prototype.map` method executes a function that's passed to it
> against every element in the array and returns a new array with the return
> value of the function passed to it. It's useful to get results of computations
> performed against the elements of the array.

#### Adding the `integration` command to `package.json`

In `package.json`, add the following command:

```bash
nano package.json
```

```json
{
  // ...
  "scripts": {
  // ...
  "integration": "jest test/components/**/*.test.js --bail --runInBand"
  }
}
```

> The `--runInBand` flag indicates that the tests will execute serially
> rather than in parallel. This is important because the tests manipulate
> the database and, therefore, aren't thread-safe.

#### Writing the `User` tests

In the `User` tests, we're going to test whether the user is being signed
up (saved), authenticated, retrieved, updated and deleted.

Let's see how a `User` integration test looks:

```bash
nano test/components/user/User.test.js
```

```javascript
/* global expect */
/* global test */
/* global describe */
/* global beforeEach */
/* global afterEach */

const request = require('supertest');
const mongoose = require('mongoose');
const faker = require('faker');
const app = require('../../../src/app');
const User = require('../../../src/models/User');
const UserFactory = require('../../factory/User');
const clearDb = require('../../utils/clearDb');

describe('User Routes', () => {
  
  // Here, we want to open and close new connections to MongoDB
  // for each test case.
  beforeEach(async () => mongoose.connect(process.env.MONGODB_URI));

  // We're also clearing the database after each test is done running.
  afterEach(async () => {
    await clearDb();
    return mongoose.connection.close();
  });

  test('Signs a user up', async () => {
    const newUser = UserFactory.getCreateData();
 
    // Supertest (request) takes an Express API object
    // and emulates it working as a headless agent.
    const response = await request(app)
      .post('/users')
      .send(newUser)
      .expect(201);

    expect(response.body).toHaveProperty('success');
    expect(response.body).toHaveProperty('email');
    expect(response.body.email).toBe(newUser.email);
  });

  test('Does not create a user without email or password', async () => {
    await request(app)
      .post('/users')
      .send({ email: faker.internet.email() })
      .expect(500);

    await request(app)
      .post('/users')
      .send({ password: faker.internet.password() })
      .expect(500);
  });

  test('Does not create duplicate users', async () => {
    const user = UserFactory.getCreateData();

    await request(app)
      .post('/users')
      .send(user)
      .expect(201);

    await request(app)
      .post('/users')
      .send(user)
      .expect(500);
  });

  test('Authenticates a user', async () => {
    const payload = UserFactory.getCreateData();

    const user = new User(payload);
    await user.save();

    const response = await request(app)
      .post('/users/authenticate')
      .send(payload)
      .expect(200);

    expect(response.body).toHaveProperty('token');
  });

  describe('Accessing Protected User Routes', () => {
    let user;
    const headers = {};

    beforeEach(async () => {
      user = new User(UserFactory.getCreateData());
      await user.save();

      headers.Authorization = `Bearer ${UserFactory.getAuthToken(user)}`;

      return true;
    });

    afterEach(async () => User.deleteOne({ _id: user._id }));

    test('Fetches a list of users', async () => {
      const expectedResult = (await User.find({}))
        .map(user => ({
          _id: String(user._id),
          email: user.email,
          __v: 0,
          createdAt: user.createdAt.toISOString(),
          updatedAt: user.updatedAt.toISOString()
        }));

      const response = await request(app)
        .get('/users')
        .set(headers)
        .expect(200);

      expect(response.body).toHaveLength(expectedResult.length);
      expect(response.body).toEqual(expectedResult);
    });

    test('Updates a single user', async () => {
      const newEmail = faker.internet.email();

      const response = await request(app)
        .put(`/users/${user._id}`)
        .send({ email: newEmail })
        .set(headers)
        .expect(200);

      expect(response.body.email).toBe(newEmail);
    });

    test('Deletes a user', async () => {
      return request(app)
        .delete(`/users/${user._id}`)
        .set(headers)
        .expect(200);
    });
  });
});
```

#### Running the tests

```bash
docker-compose -f docker-compose-test.yml build

# Run the integration tests and get the output directly on the terminal
docker-compose -f docker-compose-test.yml run test npm run integration

# Run the output while following the database logs
docker-compose -f docker-compose-test.yml up
```

### Exercise

Try writing the integration tests for `Todo`.

**>> Next step:** [Continuous Integration](/ultimagriever/noders-v2/wiki/Continuous Integration)

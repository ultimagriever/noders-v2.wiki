Unit testing is a level of software testing where each component of a software
is tested individually and in an isolated manner. The purpose of unit testing
is to validate whether a piece of the software is operating as designed. A
unit is the smallest part of the software and usually has few inputs and
a single output.

### Using Jest

[Jest](https://jestjs.io) is a testing library developed by Facebook that
has a lot of features out-of-the-box, such as BDD[*](#behavior-driven-development)-style
assertions, method spying/mocking and testing asynchronous code. This is
what we're going to use in this tutorial, so let's install it via NPM.

```bash
npm install jest faker -D
```

> The `-D` flag is a shorthand for `--save-dev`, which lists a dependency
> under `devDependencies`, therefore excluding it from production installs.

#### Behavior-driven development

Test-driven development (TDD) is a development process where requirements
turn into specific test cases that the code must be improved on in order
to make the tests pass. From this methodology emerged _behavior-driven development_
(BDD), which is similar to TDD but encourages collaboration between technical
(developers, QA) and non-technical (business) people in the development process.

BDD is facilitated by the use of DSL ([domain-specific language](https://en.wikipedia.org/wiki/Domain-specific_language))
using natural-language constructs in readable English instead of highly technical
assertions that can express the behavior and expected outcomes.

### Adding the `test` command

In `package.json`, under `scripts`, add the test command:

```bash
nano package.json
```

```json
{
  // ...
  "scripts": {
    // ...
    "test": "jest src --coverage --bail"
  }
}
```

> The `--coverage` flag indicates that Jest will measure how much of the
> code your test covers. It is important that, for each module that is being
> tested, there is at least 90% of coverage to ensure it works as intended.
> It is also important to add the `coverage` directory to your `.gitignore`
> and `.dockerignore` files.

> The `--bail` flag means that the test process will stop at the first
> failed test.

### Mocking

Mock testing is an approach of unit testing where you can assert behavior
of interactions with other system modules and/or external dependencies.
It's a way of isolating your code without having to depend on the behavior
of modules you aren't supposed to be testing. Mocked modules attempt to
simulate how the real modules are expected to work.

#### Creating our model mocks

Since we are only testing our controllers in this tutorial, we need to
mock the models so _only_ the controllers are tested. In Jest, a module
is mocked by calling `jest.mock` and passing the path of the module.

```javascript
jest.mock('../models/Todo');
```

This means that, once we import the `Todo` model in the test, instead
of actually importing the model, Jest will return a _mock function_ that
does nothing, but you can assert how many times it was called, with which
arguments etc. Since the `Todo` model has a variety of methods associated
with it, we need to create a manual mock for it where each of the methods
associated with the `Todo` model are mocked.

```bash
mkdir src/models/__mocks__
nano src/models/__mocks__/Todo.js
```

```javascript
module.exports = {
  find: jest.fn(),
  findById: jest.fn(),
  create: jest.fn(),
  updateOne: jest.fn(),
  deleteOne: jest.fn()
};
```

> `jest.fn()` returns a mock function.

### Creating our `TodoController` test cases

Now that we have our `Todo` model properly mocked, we can start writing
our first unit test. Jest watches any file matching `*.test.js`, so we
can add the tests to the same directory as the controller.

```bash
nano src/controllers/TodoController.test.js
```

```javascript
// These variables exist in Jest's context and are here to signal to
// a text editor or IDE so they don't raise any errors.
/* global jest */
/* global test */
/* global describe */
/* global expect */
/* global beforeEach */
/* global afterEach */

// Faker is a library that generates dummy data for testing. We have installed
// it in an earlier step.
const faker = require('faker');

// This mocks the Todo model. This means that, from this point onwards,
// any other code that imports the Todo model will have a mocked implementation
// following our manual mock.
jest.mock('../models/Todo');

// We still need the mocked Todo model in order to track how many times
// and with which arguments the methods were called, as well as mock
// their return values.
const Todo = require('../models/Todo');
const TodoController = require('./TodoController');

// A test always begins with a describe block. The describe block has a
// variety of tests cases within and may have nested describe blocks
// when a unit has many test cases.
describe('Todo Controller', () => {

  // Here we are creating stub representations of the objects passed
  // to the Express middlewares. This way we can only assign values
  // to the keys we actually need in order to test. Any functions
  // that these objects have should be mocked here.
  let req = { user: {} };

  // You can also add custom implementation to Jest mocks, as per
  // this example.
  let res = {
    status: jest.fn().mockImplementation(() => res),
    json: jest.fn()
  };
  let next = jest.fn();

  // This is some mock test data for our test cases. Actually MongoDB
  // uses ObjectIds instead of sequential numbers to index its documents,
  // but this is not relevant for our testing.
  const todos = (new Array(faker.random.number({ min: 1, max: 10 })).fill(0)).map((n, i) => ({
    _id: i + 1,
    title: faker.lorem.words(),
    status: faker.random.arrayElement(['todo', 'doing', 'done']),
    owner: { _id: faker.random.number({ min: 1, max: 2 })}
  }));

  // This will be executed after each test case in this describe block.
  // We're resetting the request function and clearing the state of all
  // mocks so the next test cases have a clean slate to run on.
  afterEach(() => {
    req = { user: {} };

    jest.clearAllMocks();
  });

  test('List returns all todos belonging to user', async () => {
    const result = todos.filter(todo => todo.owner._id === 1);
    
    // This makes the Todo.find function return a Promise
    // with the value of the result constant.
    Todo.find.mockResolvedValue(result);

    req.user._id = 1;

    await TodoController.list(req, res, next);
    
    // BDD-style assertions are designed to be readable even to
    // non-technical personnel.
    expect(Todo.find).toHaveBeenCalledWith({ owner: req.user._id });
    expect(res.json).toHaveBeenCalledWith(result);
  });
});
```

Try running this test in your console.

```bash
npm run test
```

```
> noders-v2@1.0.0 test /Users/pamela/PhpStormProjects/Noders-v2
> jest --coverage --bail

 PASS  src/controllers/TodoController.test.js
  Todo Controller
    ✓ List returns all todos belonging to user (2 ms)

-------------------|---------|----------|---------|---------|-------------------
File               | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s
-------------------|---------|----------|---------|---------|-------------------
All files          |   16.67 |        0 |      20 |   16.67 |
 TodoController.js |   16.67 |        0 |      20 |   16.67 | 10-62
-------------------|---------|----------|---------|---------|-------------------
Test Suites: 1 passed, 1 total
Tests:       1 passed, 1 total
Snapshots:   0 total
Time:        2.576 s
Ran all test suites.
```

Notice that we didn't need Docker to run this test. This is because we
have isolated the controller code from the model, which does the interaction
between the application and the database, thus there's no database connection
and the test can be executed anywhere. The coverage report shows that the current
test coverage is of 16.67% of code statements, meaning it's rather low.
Let's add more test cases and see how the output changes.

```bash
nano src/controllers/TodoController.test.js
```

```javascript
// ...
  test('Sends error to error middleware', async () => {
    const error = new Error(faker.lorem.words());
    Todo.find.mockRejectedValue(error);
    
    req.user._id = faker.random.number();
    
    await TodoController.list(req, res, next);
    
    expect(next).toHaveBeenCalledWith(error);
  });
// ...
```

```bash
npm run test
```

```
> noders-v2@1.0.0 test /Users/pamela/PhpStormProjects/Noders-v2
> jest --coverage --bail

 PASS  src/controllers/TodoController.test.js
  Todo Controller
    ✓ List returns all todos belonging to user (3 ms)
    ✓ Sends error to error middleware (1 ms)

-------------------|---------|----------|---------|---------|-------------------
File               | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s
-------------------|---------|----------|---------|---------|-------------------
All files          |      20 |        0 |      20 |      20 |
 TodoController.js |      20 |        0 |      20 |      20 | 14-62
-------------------|---------|----------|---------|---------|-------------------
Test Suites: 1 passed, 1 total
Tests:       2 passed, 2 total
Snapshots:   0 total
Time:        2.209 s
Ran all test suites.
```

### Exercise

Now that you know how Jest tests are written, try to obtain 100% coverage
on the `TodoController.js` file.

**>> Next step:** [Integration Testing](/ultimagriever/noders-v2/wiki/Integration-Testing)

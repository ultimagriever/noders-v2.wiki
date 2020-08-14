Middleware functions, in Express, are functions that are executed when a
request comes. If the request fits what the middleware is expecting, then it is
executed. These functions usually receive three arguments:

* `request` (often abbreviated to `req`): contains information about the request,
such as query string variables (`?var=value`), request body in case of form
submission, any headers sent and information about the client such as origin,
remote IP address and so on.
* `response` (often abbreviated to `res`): the object containing information
about the response that Express is going to send back to the client. This is
where you determine what you will send, with the format usually inferred by
Express (JSON, plain text, XML etc.)
* `next`: this is a function that's called when you want Express to execute
the next applicable middleware for the request. If called without arguments,
it will simply proceed to the next middleware, forwarding the request and
response objects to it. However, if you pass an argument to `next`, it will
be treated as an error and go directly to the _error middleware_.

Middleware functions can:

* Execute any code
* Modify request/response objects
* Respond to a request
* Call the next middleware

In Express, there are five middleware levels:

* [Application-level middleware](#application-level-middleware)
* [Router-level middleware](#router-level-middleware)
* [Error-handling middleware](#error-handling-middleware)
* [Built-in middleware](#built-in-middleware)
* [Third-party middleware](#third-party-middleware)

### Application-level middleware

Application-level middlewares are the most commonly used types of middleware
and are at the topmost level as well, meaning that they apply to the entire
application. They are bound to the application by using either `app.use()`
(which applies to any request sent) or `app.METHOD()`, where `METHOD` is any
HTTP method you would like to listen to (e.g. `GET`, `POST`).

```javascript
app.use((req, res, next) => {
  console.log('This middleware will execute first and applies to any requests.');
  next();
});

app.use('/', (req, res, next) => {
  console.log('This middleware will execute right after the previous one and only applies to requests sent to \'/\'');
  console.log(`Received ${req.method} request on '/'...`);
  next();
});

app.get('/', (req, res) => {
  console.log('This middleware will execute right after the previous one if it receives a GET request to \'/\'');
  res.send('Hello World!');
});

app.use((req, res) => {
  console.log('Since the last middleware did not call next(), this one will only execute if the request doesn\'t apply to it');
  res.send('This is an invalid route, please try accessing /');
});
```

> Note that the middlewares are always going to be handled in sequence.

### Router-level middleware

A router, in Express, is like a self-contained instance of Express that you
use to encapsulate certain resources and is usually employed when you have
a number of paths with the same prefix (i.e. they all start with `/app`,
like `/app/one`, `/app/two` and so on).

To create a router, you have to declare an instance of `express.Router()`:

```javascript
const express = require('express');

const router = express.Router();
```

Once you have your router instance, you may declare middlewares in the same
fashion as application-level middlewares, except they will only apply to the
router:

```javascript
router.use((req, res, next) => {
  console.log('Received a request to \'/api\', moving on to the next one...');
  next();
});

router.use('/hello-world', (req, res, next) => {
  console.log('This middleware applies to any requests sent to \'/api/hello-world\', moving on...');
  next();
});

router.get('/hello-world', (req, res) => {
  console.log('Received a GET request to \'/api/hello-world\', responding...');
  res.send('Hello World from /api router!');
});

router.use((req, res) => {
  console.log('This was not a valid request, ending it here...');
  res.send('Did you mean \'/api/hello-world\'?');
});

app.use('/api', router);
```

> It is possible, albeit rare, to have various router levels as well.

### Error-handling middleware

Error-handling middlewares are indicated by having an extra argument that
contains the information about the error that it will handle. It will execute
when any other middleware function calls `next` with an argument, which will
serve as the error in question.

```javascript
app.use((err, req, res, next) => {
  console.log('Something broke over here!');
  console.error(err.stack);
  res.status(500).send('Internal Server Error');
});
```

> For more information on HTTP status codes, refer to the
> [W3C Status Code Definition](https://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html).

Error-handling middlewares should always be declared with `app.use()`
and should always be the last in line. You can have multiple error-handling
middlewares, as long as they are declared last, and will execute in sequence.

```javascript
// General logging error-handling middleware
app.use((err, req, res, next) => {
  if (err.stack) {
    console.error(err.stack);
  }
  next(err);
});

// This will respond if it's a XHR (AJAX request)
app.use((err, req, res, next) => {
  if (req.xhr) {
    return res.status(500).send('Something broke!');
  }
  
  next(err);
});

// Catch-all error handler
app.use((err, req, res, next) => {
  res.status(500).send('Internal Server Error');
});
```

If you pass anything to the `next` function (except the string `'route'` -
check the Express documentation on that), Express will regard the request
as an error and skip every other non-error handling middleware functions
directly to the first error-handling middleware in the stack.

# Built-in middlewares

Express ships with a handful of built-in middlewares that you may use in
your application. As of v4.16.0, Express comes with the following middlewares:

* `express.static()`: used to serve static files (images, HTML pages, CSS/JS files etc.)
* `express.json()`: parses incoming requests with JSON-formatted bodies
  * Such requests have a `Content-Type: application/json` header.
* `express.urlencoded()`: parses incoming requests with URL-encoded bodies.
  * These are usually form submissions and have the
  `Content-Type: application/x-www-form-urlencoded` header.

### Third-party middlewares

You can also use third-party library middlewares that you obtain from NPM.
To use them, just install the package associated with them and load them
into your app or router.

```bash
npm install morgan
```

```javascript
const express = require('express');
const morgan = require('morgan');

const app = express();

app.use(morgan('combined'));
```

In this example, we are using the [Morgan](http://expressjs.com/en/resources/middleware/morgan.html)
middleware, a simple request logging library.

**>> Next step:** [Connect to a Database](/ultimagriever/noders-v2/wiki/Connect-to-a-Database)

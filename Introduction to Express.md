[Express](https://expressjs.com) is a popular, lightweight Node.js framework
for web applications. We have installed it in the previous step, now we're going
to implement it in our code.

> From this point onwards, I recommend the use of [Postman](https://www.postman.com/)
> or another API development tool in order to test the endpoints developed here.
> The examples in this tutorial will use `curl`.

### Responding with Hello World

Instead of just printing `Hello World!` to the page, let's have our application
listen to HTTP requests and respond with `Hello World!` when accessed.

```bash
nano src/app.js
```

```javascript
// This will load express from our node_modules directory
const express = require('express');

const app = express();

app.get('/', (req, res) => res.send('Hello World!'));

module.exports = app;
```

```bash
nano src/index.js
```

```javascript
const app = require('./app');

app.listen(3000, () => console.log('Express listening on port 3000'));
```

Let's build our Docker image and run it.

```bash
docker build -t nodersv2 .
docker run -d -p 3000:3000 --name nodersv2 nodersv2:latest
```

This time, since this container will run continuously now that it's
listening for connections, instead of running in interactive mode and
killing the container when it finished executing, we have added a `-d`
(shorthand for `--daemon`) flag which will enable the container to run
on the background, a `-p` flag that will map a host port to a container
port and we have also given it a name, which you will be able to see when
listing the running containers:

```bash
docker ps
```

Try accessing `http://localhost:3300` now using curl or Postman.

```bash
curl http://localhost:3300
```

This works because we have instructed the app to listen to any `GET` requests
going to `/` and respond all such requests with `Hello World!`.

To stop your container, run `docker stop nodersv2`. It will stay available
to start again should you need. However, it won't reflect your newer builds.
If you want your container to reflect your builds, you have to remove the container
once it's stopped, by running `docker rm nodersv2`.

##### Arrow functions

JavaScript has two possible syntaxes for anonymous functions: `function() {}`
and `() => {}`. The latter is known as a _fat arrow function_ or simply arrow
function. They're used as shorthands for the former notation since they can
be represented in just one line.

This means that this function:

```javascript
function (a + b) {
  return a + b;
}
```

can also be written like this:

```javascript
(a, b) => a + b
```

This is used mostly when declaring variable functions or passing them as
arguments to other functions, like we did in the example.

**>> Next step:** [Using Docker Compose](/ultimagriever/noders-v2/wiki/Using-Docker-Compose)

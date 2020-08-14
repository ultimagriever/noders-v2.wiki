[Docker Compose](https://docs.docker.com/compose/) is a tool that allows you
to define and run multi-container applications. This means that you can define
containers for your database and any other service that your application may
leverage.

Compose is usually used in development and automated test environments to
emulate a production setting.

### Adding Docker Compose to our app

To start using Docker Compose, create a file called `docker-compose.yml`
in your project root.

```bash
nano docker-compose.yml
```

> If you would like to know more about YAML, check it out in
> [the official YAML website](https://yaml.org/).

```yaml
# Specify the version of Docker Compose to be used.
version: '3.7'

# Here is where you list all of the services that the app needs.
# On this example, we're only adding the application container.
services:
  # The name of the service. This could be anything as long as it is
  # DNS-compliant, i.e. has only lowercase alphanumeric characters
  # and dashes (-).
  api:
    # This indicates to Compose how to build your container image.
    # The context key is the location of the Dockerfile.
    # The arguments key is a map of arguments as defined in your
    # Dockerfile. Since ours has a NODE_ENV argument, we are defining
    # its value here.
    build:
      context: .
      arguments:
        NODE_ENV: development
    # Here we define the volumes to be mounted. The syntax for defining
    # volumes is always host_directory:container_directory. You can define
    # more than one volume in your application
    volumes:
      - .:/usr/src/app
    # This is where we map the service ports from our host to the container.
    # Since we are serving the app on port 3000, we're going to map to port
    # 3000 on the host as well.
    ports:
      - 3000:3000
```

Notice that our `docker-compose.yml` file pretty much contains all of the
information we were passing as flags when building the image manually.
There are many more options you could add to tweak the container configuration
further, but this should suffice for now. We're going to iterate over this
file many times throughout this tutorial, so stay tuned.

Now that we have our `docker-compose.yml` file, you can run all of the
services it defines by executing the following command on your terminal:

```bash
docker-compose up
```

In the first time, it will do a fresh build of your container and will
execute it in foreground mode, meaning that you will see the execution logs
and it will block your terminal. In order to stop the container, just press
<kbd>Ctrl</kbd> + <kbd>C</kbd> to interrupt the process.
 
If you would like to run the container in the background instead, just add
the `-d` flag to the commmand, like this:

```bash
docker-compose up -d
```

In order to see the logs of Docker Compose containers running in the background,
you can run `docker-compose logs <service-name>` and it will show the latest
lines printed by your application.

```bash
docker-compose logs api
```

> You can follow the logs by adding the `-f` flag right after `logs`.

When you are done developing and need to stop the containers defined in Compose,
you can run the following command that will stop and remove all of the
services:

```bash
docker-compose down
```

**>> Next page:** [Introduction to Middlewares](/ultimagriever/noders-v2/wiki/Introduction-to-Middlewares)

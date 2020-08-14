Now that we know how to execute container images in the Docker Engine, it's time
for us to build our first Docker container image.

### The Dockerfile

A container image is built by processing a file called `Dockerfile`. The
`Dockerfile` is a definition file containing all the steps necessary to
have a runtime environment for your application. You can look at it as if
it were a step-by-step recipe on how to build your image.

In your project root, create your `Dockerfile`.

```bash
nano Dockerfile
```

```dockerfile
# Use the official Node image as your parent image.
FROM node:lts-alpine

# Set the working directory for your application - this could be
# anything, but it's a pattern to set it as /usr/src/app
WORKDIR /usr/src/app

# Copy the index.js file to the container.
COPY index.js .

# Run this command when executing the container.
CMD ["node", "index.js"]
```

To build your image, run the following command on your terminal:

```bash
docker build -t nodersv2 .
```

This will take your `Dockerfile`, build a container image from it, then tag
your build with `nodersv2:latest`. Docker image tags are always represented by
`name:version`, where `version` evaluates to `latest` by default. If you want
to build a different version of your image, just add a version manually. i.e.
`nodersv2:0.0.1` or `nodersv2:initial`.

Once your image is built and tagged, you can run it using `docker run`:

```bash
docker run -it --rm nodersv2:latest
```

**>> Next step:** [Package Manager](/ultimagriever/noders-v2/wiki/Package-Manager)

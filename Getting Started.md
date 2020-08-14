In this section, we will look at how to get started with developing a containerized
Node.js app.

We'll start by creating a new directory, which will serve as our project root.

```bash
mkdir noders-v2
cd noders-v2
```

> All of the commands in this tutorial are Bash-compatible, meaning that
> you can execute them on any Linux distros, macOS and Windows Subsystem
> for Linux.

### Hello World, containerized

Inside our project root, we're going to create our first file, aptly named
`src/index.js`, and print `Hello World!` to the screen.

```bash
mkdir src
nano src/index.js
```

```javascript
console.log('Hello World!');
process.exit();
```

> nano is a simple text editor for command-line interfaces. You can use
> any editor you would like to.

Instead of executing the application as we would normally do, by running
`node src/index.js`, we are going to run it in a Docker container. To do so,
run the following command:

```bash
docker run -it --rm -v $(pwd)/src:/usr/src/app node:lts-alpine  node /usr/src/app/index.js
```
* `-it`: shorthand for `-i -t`
  * `-i` means that the container will use the host's STDIN (input) and
  STDOUT (output) of the host
  * `-t` indicates that the container will run the command at the end
* `--rm`: this means that the container is going to be removed once it finishes executing
* `-v` (shorthand for `--volume`): mounts the current directory (`$(pwd)`)
as a volume to a path in the container (`/usr/src/app`)
  * Volumes will be discussed in a later step.

What this command does is pretty much mirror your project root contents
into a `/usr/src/app` directory in the container, execute the command
passed to it and die upon finishing execution.

**>> Next step:** [Writing your first Dockerfile](/ultimagriever/noders-v2/wiki/Writing-your-first-Dockerfile)

This step will cover the use of [NPM](https://www.npmjs.com/), Node.js's
official package manager. In order to use NPM, it is recommended to install
the latest Node.js LTS (long-term support) version in your machine. Follow
the instructions [here](/ultimagriever/noders/wiki/Installation) to install
Node.js on your machine. The current LTS version is `12.18.3`.

NPM is used to install and document your application's third-party dependencies.
Since Node.js is a very lightweight runtime, development on it tends to be
very barebones unless you use a third-party library, and NPM helps you
manage these libraries.

### Initializing NPM on your app

In your project root, run the following command:

```bash
npm init
```

You will be prompted for a lot of information, all of which are entirely
optional. If you would like to skip the prompts, add the `--yes` flag to
the end of the command.

This will create a `package.json` file in your project root. The `package.json`
file contains information about your application such as name, version, license,
main file, dependencies and scripts.

#### Breakdown of `package.json`

* `name`, `version`, `description`, `author`, `main`, `license` fields
only really matter if you intend to publish your application as a library
for others to download and use. Since this is not the case, these fields
can be safely ignored.
* `dependencies` and `devDependencies`: these list the third-party dependencies
used by your application. Libraries that you would use only in development/test
environments, such as code quality tools and testing frameworks, should be
listed under `devDependencies` as they won't be installed in a production
environment, reducing the container size considerably.
* `scripts`: this is where you define the scripts that can be executed by
your application. Usually this is where you define how your application
starts and/or the commands to run your tests. The commands listed here
can see binaries belonging to your installed libraries, so it is interesting
to list any command that uses a library here.

Inside our `package.json` file, let's add a `start` command indicating how
to run our app.

```bash
nano package.json
```

```json
// ...
"scripts": {
  "start": "node index.js"
}
// ...
```

To execute the script, run `npm run start` in the terminal.

> Since `start` is a standard keyword, you can also run `npm start` and
> it will have the same effect.

Let's update our `Dockerfile` with the new files and starting command:

```bash
nano Dockerfile
```

```dockerfile
# ...
WORKDIR /usr/src/app

COPY package.json .
COPY index.js .

CMD ["npm", "start"]
```

Build your Docker image and try running it again.

### Installing Third-Party Libraries

In order to install a third-party library, you have to run 
`npm install <library-name>` in the terminal, i.e.:

```bash
npm install express
```

This will create a `node_modules` directory on your project root, as well
as add the latest available version of `express` to the `dependencies` section
of your `package.json` file. The `node_modules` directory should never be
checked in to your version control, so remember to add it as an entry in
your `.gitignore` or other ignore files for other VCSes. It will also
create a `package-lock.json` file if it doesn't exist yet, and its purpose
is to ensure that the same version of your dependencies is installed in every
environment.

To install your dependencies again, in the event that you lose your `node_modules`
directory for whatever reason (deleted it, cloned the app from version control
into another directory or computer), run the following command in your terminal,
always in your project root:

```bash
npm install
```

Let's update our `Dockerfile` with the install command:

```bash
nano Dockerfile
```

```dockerfile
# ...

COPY package.json .
COPY package-lock.json .

# Install dependencies
RUN npm install

COPY index.js .
# ...
```

It is also wise to add `node_modules` to a file called `.dockerignore`.
`.dockerignore`, like `.gitignore` and other ignore files, contains a list
of files and directories that the Docker Engine runtime should ignore when
copying files in bulk from the host to the container.

```bash
echo "node_modules" >> .gitignore
echo "node_modules" >> .dockerignore
```

**>> Next step:** [Introduction to Express](/ultimagriever/noders-v2/wiki/Introduction-to-Express)

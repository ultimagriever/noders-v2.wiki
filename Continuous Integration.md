Continuous Integration (CI) is the practice of merging several developers'
working copies in a shared mainline several times each day. Before committing
to the mainline, though, several steps should be taken: ensuring that the
changes work through the use of automated testing, building artifacts if the
language demands it, optionally running automated code review to improve
overall code quality control and as many more steps as the development
process/compliance demands it.

For this step, you will need a [Codeship](https://www.codeship.com) account
as well as push your code to GitHub.

### Create a Codeship project

To create a project, you first need an organization. To create an organization,
click the dropdown right next to the Codeship logo and create a new organization.
The organization name must be globally unique (i.e. shouldn't be taken by
another user).

![New Organization](https://s3.amazonaws.com/noders-tutorial/neworg.png)

Select the organization, which should be now listed under the menu next
to the Codeship logo, and create a new project for it. Select GitHub,
then click on the link below the first dropdown to install the Codeship
GitHub app to your GitHub account. Remember to add it only to the repository
with your tutorial code.

![Codeship Project](https://noders-tutorial.s3.amazonaws.com/Screen+Shot+2020-08-18+at+01.17.41.png)
![Connect to GitHub](https://noders-tutorial.s3.amazonaws.com/Screen+Shot+2020-08-18+at+01.23.54.png)

On the next step, make sure to select Codeship Pro. Don't worry, Codeship
has a free tier of 100 monthly builds and won't require a credit card to be
entered.

![Select Project Type](https://noders-tutorial.s3.amazonaws.com/Screen+Shot+2020-08-18+at+01.29.06.png)

Now that your project is ready, it's time to configure it.

### Setting up Codeship Services and Steps

Codeship Pro is Docker-based and works very similarly to Docker Compose.
It takes two files, `codeship-services.yml` and `codeship-steps.yml`, from
which it constructs its testing environment and executes the steps necessary
to run your Continuous Integration pipeline.

Let's see how each of the files look like.

```bash
nano codeship-services.yml
```

```yaml
api:
  build:
    context: .
    dockerfile: Dockerfile
    args:
      NODE_ENV: development
  environment:
    MONGODB_URI: mongodb://db:27017/test
    JWT_SECRET_KEY: keyboardcatsplayingaround
  depends_on:
    - db

db:
  image: mongo:3-xenial
  environment:
    MONGODB_INIT_ROOT_USERNAME: root
    MONGODB_INIT_ROOT_PASSWORD: example
```

`codeship-services.yml` looks almost exactly like the `docker-compose-test.yml`
file, except it only has the service definitions at the topmost level.

```bash
nano codeship-steps.yml
```

```yaml
- name: unit tests
  tag: master
  service: api
  command: npm run test

- name: integration tests
  tag: master
  service: api
  command: npm run integration
```

Try committing and pushing your changes to GitHub.

This should be the approximated output once the pipeline is done executing:

![Executed Pipeline](https://noders-tutorial.s3.amazonaws.com/Screen+Shot+2020-08-18+at+01.36.41.png)

Codeship will automatically run a new build every time a commit is pushed
against your GitHub repository.

**>> Next step:** [Continuous Delivery and Deployment](/ultimagriever/noders-v2/wiki/Continuous-Delivery-and-Deployment)

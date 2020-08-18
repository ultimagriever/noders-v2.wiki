Continuous Delivery is a software engineering approach that enables the
production of software in short cycles, ensuring that the software may
be released reliably at any given time, but with manual deployments.
In the same vein, Continuous Deployment implements automated deployments.
The combined practices of Continuous Integration, Continuous Delivery and
Continuous Deployment is commonly referred to as CI/CD and is the backbone
of modern DevOps operations.

### Create your MongoDB Atlas database

The production database will be on [MongoDB Atlas](https://www.mongodb.com/cloud/atlas),
MongoDB's own managed database service. Sign up for a MongoDB Atlas account
and create a new cluster. Select the **Shared Clusters** (free) option and
proceed to the next screen.

![Pick a Cluster](https://noders-tutorial.s3.amazonaws.com/Screen+Shot+2020-08-18+at+01.53.32.png)

On the next screen, just change the cluster name (optional).

![Cluster Config](https://noders-tutorial.s3.amazonaws.com/Screen+Shot+2020-08-18+at+01.53.55.png)

After you have finished creating your cluster, add a new user to your
database. This user is not a `User` document, rather a database-level user
for connection authentication.

![Database User](https://noders-tutorial.s3.amazonaws.com/Screen+Shot+2020-08-18+at+01.59.41.png)

Under **Network Access**, add `0.0.0.0/0` to the IP whitelist.

![IP Whitelist](https://noders-tutorial.s3.amazonaws.com/Screen+Shot+2020-08-18+at+02.02.27.png)

> In a real production setting, **NEVER** leave your database open to connections
> from anywhere in the world. Ideally you would only whitelist your server
> IP address, but, for educational purposes and since we don't have a service
> online yet, we're leaving it open. But it's _very_ important to stress over
> how much of an unsafe practice this is in real life.

### Create your AWS account

For the purposes of this tutorial, deployments are going to take place
in [Amazon Web Services](https://aws.amazon.com). To proceed further,
you will need an AWS account. Bear in mind that the service we will use
to deploy the application, [ECS-Fargate](https://aws.amazon.com/fargate),
is not included in the free tier and, therefore, might incur charges for
the time the application is running and for container image storage. I
strongly suggest that any paid resource, such as Fargate tasks and ECR, be
deleted as soon as you get them working in order to incur the least possible
charges. Depending on how low your bill ends up being, AWS may even waive
the charges and you will get the services for free.

> Remember to switch to the N.Viriginia (`us-east-1`) region, as it is the
> cheapest region to deploy services to.

#### Create an IAM user for deployment

In order to deploy the changes to AWS, Codeship requires that you create
an IAM (Identity & Access Management) user with the proper permissions
to use said services. In the [AWS Management Console](https://console.aws.amazon.com),
access the IAM console and create a new user with programmatic access. A
user with programmatic access will be issued an _access key id_ and a
_secret access key_ with which it can interact with the AWS API.

![IAM User Step 1](https://noders-tutorial.s3.amazonaws.com/Screen+Shot+2020-08-18+at+02.23.58.png)

Make sure to select the `AmazonEC2ContainerRegistryPowerUser` and `AmazonECS_FullAccess`
managed policies for that user.

> Disclaimer: again, this is solely for educational purposes and should
> not be done in a real production setting. The right course of action is
> to define in a custom policy exactly which permissions the user is going
> to have and against which resources, which in turn should be planned beforehand
> and automated through a service like [CloudFormation](https://aws.amazon.com/cloudformation).
> This is not a CloudFormation tutorial, though, or even an AWS course,
> so we are going the easiest way here.

Once your user is created, you will be given the access keys for that user.
This is the only time the user's secret access key will be available, so
make sure to download the CSV file before proceeding to the next screen.

![User Keys](https://noders-tutorial.s3.amazonaws.com/Screen+Shot+2020-08-18+at+02.27.10.png)

> Important: **DO NOT EVER** share these credentials with anyone, especially
> these that allow full access to a service. If an attacker has access to
> these keys, they could hijack your account and create expensive services
> for which you would be on the hook. Do not commit these keys in plain
> text to your source code. Do not email the CSV file to anyone. Should these
> keys leak for whatever reason, go to the IAM console and rotate the keys
> (create new keys and deactivate the old ones) as soon as possible to avoid
> further damage to your account. Then scour your account for possible suspicious
> activity.

### Deploying to AWS on Codeship

> For this step, you will need to install [Jet CLI](https://documentation.codeship.com/pro/jet-cli/usage-overview/),
> the Codeship utility command-line interface.

Codeship has a built-in AWS deployment container called `codeship/aws-deployment`
that can be used in `codeship-services.yml`. This is where you are going
to use your IAM access keys, but first you need to encrypt them using your
Codeship AES key. Under **General** in Project Settings, copy your AES
key and paste it to a `codeship.aes` file in your project root.

![Codeship Project Settings](https://noders-tutorial.s3.amazonaws.com/Screen+Shot+2020-08-18+at+02.51.28.png)

```bash
echo "codeship.aes" >> .gitignore
nano codeship.aes
```

```
<your Codeship AES key>
```

Create a new `.env.aws` file containing your IAM keys.

```bash
echo ".env.aws" >> .gitignore
nano .env.aws
```

```dotenv
AWS_ACCESS_KEY_ID=<your IAM access key ID>
AWS_SECRET_ACCESS_KEY=<your IAM secret access key>
```

Now, encrypt the file using the Jet CLI. This encrypted file may be
committed to source control, since you need the correct key in order
to decrypt it.

```bash
jet encrypt .env.aws aws-deployment.env.encrypted
```

In your `codeship-services.yml`, add the deployment services, which
will be used to deploy your container app to AWS.

```bash
nano codeship-services.yml
```

```yaml
# ...

# This container will be used to push your application container image
# to the AWS container registry.
awsdeploy_dockercfg_generator:
  image: codeship/aws-ecr-dockercfg-generator
  add_docker: true
  environment:
    - AWS_REGION=us-east-1
  encrypted_env_file:
    - aws-deployment.env.encrypted

# This container will update your container task definition and update
# the ECS service with the latest available version of your container image.
awsdeploy:
  image: codeship/aws-deployment
  encrypted_env_file:
    - aws-deployment.env.encrypted
  environment:
    - AWS_DEFAULT_REGION=us-east-1
  volumes:
    - ./:/deploy
```

#### Pushing the container image to ECR

In your AWS account, go to the Elastic Container Registry service and
create a new repository called `nodersv2`. Once the repository is created,
you will be supplied a URL, which you will supply to `codeship-steps.yml`
in order to push your image.

```bash
nano codeship-steps.yml
```

```yaml
# ...
- name: Push to Container Registry
  service: api
  type: push
  image_name: image-url/image-name:image-tag
  registry: https://image-url
  dockercfg_service: awsdeploy_dockercfg_generator
```

> If your image URI is `<account-id>.dkr.ecr.<region>.amazonaws.com/image-name`,
> your `registry` value will be `https://<account-id>.dkr.ecr.<region>.amazonaws.com`.

#### Creating an ECS task definition

ECS is a service that executes tasks defined by a task definition. Task
definitions are much like Docker Compose, containing information about
the application such as the container image, environment variables, volumes,
networking and so on.

In the ECS console, create a new task definition with the Fargate launch
type compatibility.

![Launch Type Compatibility](https://noders-tutorial.s3.amazonaws.com/Screen+Shot+2020-08-18+at+03.39.44.png)

The next step will require the aforementioned information. Let's go through it
step-by-step.

##### Configure task and container definitions

* **Task definition name**: can be anything you would like
* **Task Role**: this can be set to None. Task Roles are IAM roles
that can be assigned to ECS tasks that allow your application to access
AWS resources directly. Since our app doesn't rely on any AWS service,
this can be empty.

##### Task size

You can allocate the least possible amount of both CPU and memory (0.25
vCPU and 0.5GB respectively) for the purposes of this tutorial.

##### Container Definitions

Click on "Add Container". You will get a pop-up screen requesting more
information, this time on the container itself. This is similar to a
Docker Compose configuration and most of the values here will be either
the standard values or empty.

* **Container name**: App (or whatever name you would like)
* **Image**: the URI of your container image
* **Port Mappings**: 80/tcp
* **Environment Variables**: (Always select `Value`)
  * **PORT**: 80
  * **MONGODB_URI**: your MongoDB Atlas database URL in the following
  format: `mongodb+srv://user:password@url/db`
  * **JWT_SECRET_KEY**: a random string that's going to be your token
  encryption key.

Now that your task definition is ready, you can create an ECS service
that will execute your containerized app.

In the ECS console, under Clusters, create a new Networking-only cluster.
The cluster can have any name, so long as it is unique. Once the
cluster is created, you will see a screen with various tabs, including
Service, Tasks, Instances, Metrics etc. Under the **Services** tab,
create a new service.

#### Configuring the Service

Most of the form here will also be empty. Fill in the following values:

* **Launch Type**: FARGATE
* **Task Definition**: the task definition you created earlier
* **Service Name**: any name you would like for the service, as long as
it is unique
* **Number of Tasks**: 1

On the next step (Networking), we're going to select the default VPC of
the region, which should be the only option available, and all of the
subnets available in that VPC. On the next step (Auto Scaling), leave
the service auto scaling disabled.

When you create the service, it will automatically try to spin up a new
task according to your task definition. If you go to the **Tasks** tab,
you will be able to accompany the provisioning progress and get the
public IP address of your application. Once the task state changes to
`Running`, the application will be available.

![Available App](https://noders-tutorial.s3.amazonaws.com/Screen+Shot+2020-08-18+at+04.07.56.png)

#### Updating the Service in Codeship

The service is not updated automatically upon pushing a new version of
the container image to ECR. For that reason, we need to add a service
update step to `codeship-steps.yml` that triggers an update.

```bash
nano codeship-steps.yml
```

```yaml
# ...
- name: Update Service
  service: awsdeploy
  command: aws ecs update-service --cluster <cluster-name> --service <service-name> --task-definition <task-definition-name>
```

Try changing something in the code as well, such as the Hello World message
that the app responds with when accessing `/`, 

### Questions?

Feel free to ask any question in this repository's [Issues](/ultimagriever/noders-v2/issues).

Happy learning! :)

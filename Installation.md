In this tutorial, instead of installing the underlying software on your
machine, you are going to use [Docker](https://www.docker.com/), the leading
service for building and deploying containerized applications.

### Containerized Applications

Container images are a package consisting of everything an application needs to
run (code, runtime, system tools, libraries and settings) in an encapsulated
manner, meaning that they can be executed anywhere regardless of computing
environment or operating system. They are more lightweight than a virtual
machine and can be executed inside a virtual machine as well.

A container image becomes a container at runtime, once executed in the
[Docker Engine](https://www.docker.com/products/container-runtime). Containers
are completely isolated from the environment they're running on, thereby
guaranteeing uniformity across all stages (development, staging, production).

### Installation

You may install [Docker Desktop](https://www.docker.com/products/docker-desktop)
following this link.

> Windows users may need to enable HVM virtualization prior to starting
> the Docker service.

In order to check if the service is running properly, run the following
command in your terminal:

```bash
docker run --rm alpine echo "Hello World"
```

* The flag `--rm` indicates that the container should be removed upon
finishing execution.
* `alpine` is the name of the container image to be executed

> Most container images available in [Docker Hub](https://hub.docker.com)
> have [Alpine Linux](https://alpinelinux.org/) versions available.
> Alpine Linux is a lightweight Linux distribution that's preferred
> among Docker developers because it helps keep the container image size
> down.

**>> Next step:** [Getting Started](/ultimagriever/noders-v2/wiki/Getting-Started)

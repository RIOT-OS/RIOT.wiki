# Use Docker to build RIOT

[Docker](https://www.docker.com/) is a platform that allows packaging software into containers that can easily be run on any Linux that has Docker installed.

You can download a RIOT Docker container from the Docker Hub and then use that to build your project making use of all toolchains that we've preinstalled in the container.

First, install Docker. Probably ```sudo apt-get install docker``` (or equivalent) will be all you need.
Second, make sure your user can execute Docker containers. You probably have to add yourself to the docker group and relogin.

Then, download the RIOT Docker container:

``` # docker pull riot/riotbuild```

This will take a while. If it finishes correctly, you can then use the toolchains contained in the Docker container:
(**from the riot root**):

```$ docker run --rm -i -t -u $UID -v $(pwd):/data/riotbuild riot/riotbuild ./dist/tools/compile_test/compile_test.py```

The RIOT build system provides support for using the Docker container to build RIOT projects, so you do not need to type the long docker command line every time:

(**from the directory you would normally run make, e.g. examples/default**)

```$ make BUILD_IN_DOCKER=1```

to always use Docker for building, set BUILD_IN_DOCKER=1 in the environment:

```$ export BUILD_IN_DOCKER=1``` 

running make without specifying BUILD_IN_DOCKER=1 will still use Docker (because of the environment variable)

## Troubleshooting

Depending on your operating system, you might need to add yourself to the docker group:

```
sudo usermod -a -G docker `whoami`
```
On some Ubuntu versions a make with BUILD_IN_DOCKER=1 cant resolve the host name of for example github.com. To fix this add the file /etc/docker/daemon.json with the address of your DNS Server.
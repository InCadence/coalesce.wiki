Most developers will use the "docker-compose.yml" file in the project root directory to build a Docker/Karaf installation of Coalesce that includes containers for linked services and persistors, such as Elasticsearch. However, it's also possible to download and run a bare-bones Coalesce container.

## Pulling the Image from a Repository

Normally, pulling a Docker image from a repository and running it are accomplished with a single command--see the example in [Running the Image](https://github.com/InCadence/coalesce/wiki/Docker-Image#running-the-image), below.

If the server you're logging into does not support HTTPS you will have to add an insecure registry to your Docker daemon. Open Docker preferences, navigate to daemon settings, and add insecure registry as nexusIP:port. To verify configuration, run: 

    docker login nexusip:port

## Building the Image Locally

Please refer to [Karaf Distribution](https://github.com/InCadence/coalesce/wiki/Karaf-Distribution).

## Running the Image

You will need to map ports 8181 for http access and 8101 for ssh. You can start a Coalesce image with the following command. If the image in question does not exist on your computer, it will be downloaded from the repository (normally Docker Hub).

    docker run --name coalesce -p 127.0.0.1:8181:8181 -p 127.0.0.1:8101:8101 <image_name>
For example:

    docker run --name coalesce -p 127.0.0.1:8181:8181 -p 127.0.0.1:8101:8101 incadencecorp/coalesce-karaf:0.0.40

## Troubleshooting Karaf

Check to make sure Karaf is working by navigating to the [Coalesce homepage](https://localhost:8181/home) (there won't be much to look at here, but you should be able to reach it).  If you can't route to the homepage, a handful of brief [troubleshooting steps](https://github.com/InCadence/coalesce/wiki/Troubleshooting-Karaf) should resolve the problem.

## Mounting the Local Maven Repository

You can mount your local Maven repository so code changes are picked up when restarting by adding the -v argument like so:

    -v "~/.m2/repository":"/opt/karaf/system"

You will also need to change the version being referenced: 

1. winpty docker exec -it coalesce bash
1. vi /opt/karaf/etc/org.apache.karaf.features.cfg
1. Update the coalesce-feature version to the version you are debugging

You must: 
1. On Windows, making the link to the repository work requires changing the "Shared Drives" setting in Docker, so that the drive holding the repo is shared.
1. Don't have special characters in your password

## Useful Commands

Once the container has been installed on a machine, it can be run normally by name in a command prompt. If you mounted your .m2 changes are picked up on a restart. 

Start the container. Unless manually stopped the contain will auto restart when Docker is started. 

    docker start coalesce

Stops the container.

    docker stop coalesce

Restarts the container. Use to pick up local changes if you have mounted your .m2. 

    docker restart coalesce

Opens a bash prompt within the container. Karaf is installed at /opt/karaf.

    winpty docker exec -it coalesce bash

## Configuration

See the [Karaf Distribution](https://github.com/InCadence/coalesce/wiki/Karaf-Distribution#Configuration) page for information on configuring Karaf.
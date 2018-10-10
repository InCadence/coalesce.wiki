## Pulling Image from Nexus

If the Nexus server your logging into does not support HTTPS you will have to add an insecure registry to your Docker daemon. Open Docker preferences, navigate to daemon settings, and add insecure registry as nexusIP:port. To verify configuration, run: 

    docker login nexusip:port

## Building Image Locally

Please refer to [Karaf Distribution](https://github.com/InCadence/coalesce/wiki/Karaf-Distribution).

## Running Image

You will need to map ports 8181 for http access and 8101 for ssh. You can start a Coalesce image with the following command.

    docker run --name coalesce -p 127.0.0.1:8181:8181 -p 127.0.0.1:8101:8101 <image_name>
For example:

    docker run --name coalesce -p 127.0.0.1:8181:8181 -p 127.0.0.1:8101:8101 192.168.11.3:8083/coalesce-karaf:0.0.31-SNAPSHOT

## Mounting Local Maven Repository

You can mount your local Maven repository so code changes are picked up when restarting by adding the -v argument like so:

    -v ~/.m2/repository:/opt/karaf/system
In Windows, you may need to specify the absolute path to the directory in question, e.g.:

    -v C:/Users/myusername/.m2/repository:/opt/karaf/system

You must: 
1. On Windows, making the link to the repository work requires changing the "Shared Drives" setting in Docker, so that the drive holding the repo is shared.
2. Don't have special characters in your password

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
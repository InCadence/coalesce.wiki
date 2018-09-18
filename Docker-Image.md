To run the Coalesce Karaf server, use the following commands to pull and run the image.

If your Nexus server does not use HTTPS you will have to add an insecure registry to your Docker daemon. Open Docker preferences, navigate to daemon settings, and add insecure registry as nexusIP:port. To verify configuration, run: 

    docker login nexusip:port

Pull the Coalesce image from Nexus server and build a container:

    docker run --name coalesce -p 127.0.0.1:8181:8181 -p 127.0.0.1:8101:8101 <image_name>
For example:

    docker run --name coalesce -p 127.0.0.1:8181:8181 -p 127.0.0.1:8101:8101 192.168.11.3:8082/coalesce-karaf:0.0.29-SNAPSHOT

### Mounting Local Maven Repository

You can mount your local Maven repository so code changes are picked up when restarting by adding the -v argument like so:

    -v ~/.m2/repository:/opt/karaf/system

You must: 
1. On Windows, making the link to the repository work requires changing the "Shared Drives" setting in Docker, so that the drive holding the repo is shared.
1. Don't have special characters in your password

Once the container has been installed on a machine, it can be run normally by name in Docker and if you mounted your .m2 changes can be picked up on restart:

    docker start coalesce

    docker stop coalesce

    docker restart coalesce
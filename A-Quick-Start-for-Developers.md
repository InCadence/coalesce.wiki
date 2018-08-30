# How to Add Coalesce to your Java Project

## Coalesce For Docker 

To build the Coalesce Karaf server, use the following commands to pull and run the image.

If your Nexus server does not use HTTPS you will have to add an insecure registry to your Docker daemon. Open Docker preferences, navigate to daemon settings, and add insecure registry as nexusIP:port. To verify configuration, run: 

    docker login nexusip:port

Pull the Coalesce image from Nexus server and build a container:

    docker run --name coalesce -p 127.0.0.1:8181:8181 -p 127.0.0.1:8101:8101 <image_location>
For example:

    docker run --name coalesce -p 127.0.0.1:8181:8181 -p 127.0.0.1:8101:8101 192.168.11.3:8082/coalesce-karaf:0.0.29-SNAPSHOT
It's also possible to link the Docker image to the local Maven repository, for testing new code.*  To do so, add:

    -v ~/.m2/repository:/opt/karaf/system
Thus, the command will look something like this:

    docker run -v ~/.m2/repository:/opt/karaf/system --name coalesce -p 127.0.0.1:8181:8181 -p 127.0.0.1:8101:8101 192.168.11.3:8082/coalesce-karaf:0.0.29-SNAPSHOT
If the Docker image already exists locally, you can use the name of that image:

    docker run -v ~/.m2/repository:/opt/karaf/system --name coalesce -p 127.0.0.1:8181:8181 -p 127.0.0.1:8101:8101 coalesce
On Windows, making the link to the repository work requires changing the "Shared Drives" setting in Docker, so that the drive holding the repo is shared.

*At present, the linking functionality does not work as intended.

Once the container has been installed on a machine, it can be run normally by name in Docker:

    docker start coalesce

    docker stop coalesce

## Install Eclipse or another IDE for Java

https://spring.io/tools/sts

The Spring Tools extraction may fail due to the path name being too long.  The default target folder is very long, so it may be necessary to play around with and reduce the length or location of the extraction.

http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html 

Bear in mind, Spring Tools expects 32bit JDK.

Update JAVA_HOME user variable with JDK location and Path environmental variable with JRE location.

## Obtain the Coalesce Binaries
  
##### Nexus

Create a Nexus account.

Install the Apache Maven binary file:

https://maven.apache.org/download.cgi

If in a Windows environment, make sure to update the Path environmental variable to include a path to the Apache Maven binary.

From the InCadence Coalesce code page, click the clone or download button.  Copy the URL and in command line/bash, run the "git clone" command with the copied url as parameter.

Some changes may need to be made in the .m2/settings.xml regarding Nexus server logins.

Add the following repositories:

    http://incadencenexus.incadencecorp.com:8081/nexus/content/repositories/releases
    http://incadencenexus.incadencecorp.com:8081/nexus/content/repositories/snapshots
    http://incadencenexus.incadencecorp.com:8081/nexus/content/repositories/thirdparty/

##### No Access to Nexus

Obtain the Coalesce tar ball (or compile the source code) and either extract to your local .m2 or import it into a local repository such as Nexus or Artifactory. 

## Test Compile of Coalesce

In the cloned repo directory, cd to Coalesce.Bom directory and run "mvn clean install -DskipTests".

The compile can fail due to the Java Heap being out of memory.  It may be necessary to increase heap size via MAVEN_OPTS environmental variables.

## Create New Maven Project

http://www.tech-recipes.com/rx/39279/create-a-new-maven-project-in-eclipse/

## Add References

You will need a reference within your pom.xml to coalesce-core, which contains the meta model: 

        <artifact>
            <groupId>com.incadencecorp.coalesce</groupId>
            <artifactId>coalesce-core</artifactId>
            <version>${coalesce.version}</</version>
        </artifact>   

And a reference to the persister to the backend database you wish to connect to. For this example we will be using Derby:

        <artifact>
            <groupId>com.incadencecorp.coalesce.persistance</groupId>
            <artifactId>persister-derby</artifactId>
            <version>${coalesce.version}</</version>
        </artifact>  

## Initialize the Framework

Using the CoalesceFramework allows you to abstract away the persistance layer from your code (you could also write code to the ICoalescePersister interface). To set the backend database we set the authoritative persister to an appropriate implementation for the desired data store: 

        CoalesceFramework.setAuthoritativePersister(new CoalesceDerbyPersister());

Or for Neo4j it would be:

        CoalesceFramework.setAuthoritativePersister(new CoalesceNeo4jPersister());

Or if you want multiple persisters you will also need to set the secondary persisters, which will be executed in parallel outside of the user's thread (if async is enabled; otherwise it will still be parallel but it will block).

        CoalesceFramework.setAuthoritativePersister(new CoalesceDerbyPersister());
        CoalesceFramework.setSecondaryPersister(new CoalesceNeo4jPersister(), new CoalescePostgresPersister(), etc);

Now you can retrieve and store Coalesce entities to whatever backend the framework is configured for. Please refer to the Javadocs for the framework and persisters for additional configuration options.

## Performing Search

Coming Soon (for now you can reference unit tests as examples)
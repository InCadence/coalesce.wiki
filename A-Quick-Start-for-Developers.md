# How to Add Coalesce to Your Project

## Running Coalesce Server

To expose the [REST API](https://github.com/InCadence/coalesce/wiki/REST-API), most developers will use the "docker-compose.yml" file in the project root directory to build a Docker/Karaf installation of Coalesce that includes containers for linked services and persistors, such as Elasticsearch. However, it's also possible to build and run a bare-bones Coalesce container.  For the latter, refer to:
* [Karaf Distribution](https://github.com/InCadence/coalesce/wiki/Karaf-Distribution) for compiling the code
* or [Docker Image](https://github.com/InCadence/coalesce/wiki/Docker-Image) for using an existing image

Check to make sure Karaf is working by navigating to the [Coalesce homepage](https://localhost:8181/home) (there won't be much to look at here, but you should be able to reach it).  If you can't route to the homepage, a handful of brief [troubleshooting steps](https://github.com/InCadence/coalesce/wiki/Troubleshooting-Karaf) should resolve the problem.

## Install Intellij or another IDE for Java

https://www.jetbrains.com/idea/

## Install JDK

http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html 

Update JAVA_HOME user variable with JDK location and Path environmental variable with JRE location.

## Install Maven

https://maven.apache.org/download.cgi

## Obtain Coalesce Binaries

#### Download

http://incadencenexus.incadencecorp.com:8081/nexus/#nexus-search;quick~coalesce-karaf-dist

#### Using Maven

Add he following repository information to your POM file. 

        <repository>
            <id>incadence</id>
            <name>InCadence Repo</name>
            <url>http://incadencenexus.incadencecorp.com:8081/nexus/content/groups/public/</url>
        </repository>

#### Building
  
Clone this repository and run the following command from the root directory.

    mvn clean install -DskipTests

This will compile all the core libraries that define the data model. There are also two optional profiles that are excluded by default: 

| Profile Name | Description | Arguments |
|--------|--------|-------------|
| react | Contains the Coalesce front-ends written in React |
| bundles | Contains OSGi packaged third party dependencies |
| dist | Contains the projects that compile javadocs, karaf tarball, and the docker image |

Additional arguments can be added to skip phases.

| Argument | Description |
|--------|--------|
| -DskipNPM | Skips running npm version and install when compiling the react profile |
| -DskipDocker | Skips building the docker image when compiling the dist profile |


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
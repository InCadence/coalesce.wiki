## Starting in Docker

1. /src/Coalesce.NiFi/kylo_docker
1. docker build -t kylo .
1. docker network create estest
1. winpty docker run -it -p 8400:8400 -p 8079:8079 --name kylo --net estest kylo bash
1. http://localhost:8079/nifi/
1. http://localhost:8400 (username: dladmin password: thinkbig)

The NiFi processors are to be built with `mvn clean install` and the .nar files that 
are generatred (file is processor_dir/processor-name-nar/target/processor-name-nar-version.nar)
must be placed in the directory /src/Coalesce.NiFi/kylo_docker/scripts
They will then be copied into the directory /opt/nifi/current/lib2.

     docker cp json-csv-nar-0.0.34-SNAPSHOT.nar <Container ID>:/opt/nifi/current/lib2/.

Copy the coalesce tar.gz file to the lib2 folder as well and run the following commands to unpack it from the lib2 directory

     tar -xvf <name>.tar.gz

     find .../lib2 -name "*.jar" -exec mv -i {} -t .../lib2 \;

The Dockerfile also has links from which it downloads some files (links may die at some point): 
* Apache Hive 2.1.1
* MySQL Connector Java 5.1.41
* Kylo 0.8.0.1


## Description
This is a Maven plug-in designed to generate code from a Coalesce template repository. 

## How to Run
After including the plug-in, configured as below.  The plug-in will run and generate code during the maven compile phase.
Or call mvn compile on the project that contains the plug-in.

## How to Configure
The Plug-in requires the following set-up in your the pom of your project.

    <plugin>
        <groupId>com.incadencecorp.coalesce.plugins</groupId>
        <artifactId>template2java-maven-plugin</artifactId>
        <version>0.0.25-SNAPSHOT</version>
        <dependencies>
            <dependency>
                <groupId>[your persister groupId]</groupId>
                <artifactId>[your persister artifactId]</artifactId>
                <version>[your persister ${project.version}]</version>
            </dependency>
        </dependencies>
        <configuration>			
            <filePersistorName> [your fully qualified classname]</filePersistorName>
            <outputDir>[your target directory for generated code]</outputDir>
        </configuration>
        <executions>
            <execution>
                <goals>
                    <goal>generate</goal>
                </goals>
            </execution>
        </executions>
    </plugin>
 
Example using the file persister: 

            <plugin>
                <groupId>com.incadencecorp.coalesce.plugins</groupId>
                <artifactId>template2java-maven-plugin</artifactId>
                <version>${coalesce.version}</version>
                <configuration>
                    <filePersistorName>com.incadencecorp.coalesce.framework.persistance.FilePersistorImpl</filePersistorName>
                    <outputDir>${project.basedir}/src/main/java</outputDir>
                </configuration>
                <executions>
                    <execution>
                        <phase>generate-sources</phase>
                        <goals>
                            <goal>generate</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>


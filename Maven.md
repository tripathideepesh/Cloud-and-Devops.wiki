### The primary goal of Maven is to provide developer with the following −

A comprehensive model for projects, which is reusable, maintainable, and easier to comprehend.

Plugins or tools that interact with this declarative model.

Maven project structure and contents are declared in an xml file, pom.xml, referred as Project Object Model (POM), which is the fundamental unit of the entire Maven system. In later chapters, we will explain POM in detail.

### Convention over Configuration
Maven uses Convention over Configuration, which means developers are not required to create build process themselves.

Developers do not have to mention each and every configuration detail. Maven provides sensible default behavior for projects. When a Maven project is created, Maven creates default project structure. Developer is only required to place files accordingly and he/she need not to define any configuration in pom.xml.

As an example, following table shows the default values for project source code files, resource files and other configurations. Assuming, ${basedir} denotes the project location −

Item	Default
source code	${basedir}/src/main/java
Resources	${basedir}/src/main/resources
Tests	${basedir}/src/test
Complied byte code	${basedir}/target
distributable JAR	${basedir}/target/classes


In order to build the project, Maven provides developers with options to mention life-cycle goals and project dependencies (that rely on Maven plugin capabilities and on its default conventions). Much of the project management and build related tasks are maintained by Maven plugins.

### Maven Installation

 Verify Java Installation on your Machine

$ java -version

If you do not have Java installed, install the Java Software Development Kit (SDK)

### Set JAVA Environment

Set the JAVA_HOME environment variable to point to the base directory location where Java is installed on your machine. 

export JAVA_HOME=/usr/local/java-current

Append Java compiler location to System Path.

export PATH=$PATH:$JAVA_HOME/bin/

### Download Maven Archive

apache-maven-3.3.1-bin.tar.gz

### Extract the Maven Archive

/usr/local/apache-maven

### Set Maven Environment Variables
Add M2_HOME, M2, MAVEN_OPTS to environment variables.

Open command terminal and set environment variables.

export M2_HOME=/usr/local/apache-maven/apache-maven-3.3.1 export M2=$M2_HOME/bin

export MAVEN_OPTS=-Xms256m -Xmx512m

### Add Maven bin Directory Location to System Path

export PATH=$M2:$PATH

### Verify Maven Installation

$ mvn --version

## POM stands for Project Object Model. 

It is fundamental unit of work in Maven. It is an XML file that resides in the base directory of the project as pom.xml.

The POM contains information about the project and various configuration detail used by Maven to build the project(s).

POM also contains the goals and plugins. While executing a task or goal, Maven looks for the POM in the current directory. It reads the POM, gets the needed configuration information, and then executes the goal. Some of the configuration that can be specified in the POM are following −

project dependencies
plugins
goals
build profiles
project version
developers
mailing list
Before creating a POM, we should first decide the project group (groupId), its name (artifactId) and its version as these attributes help in uniquely identifying the project in repository.

POM Example
`<project xmlns = "http://maven.apache.org/POM/4.0.0"`
   `xmlns:xsi = "http://www.w3.org/2001/XMLSchema-instance"`
   `xsi:schemaLocation = "http://maven.apache.org/POM/4.0.0`
   `http://maven.apache.org/xsd/maven-4.0.0.xsd">`
   `<modelVersion>4.0.0</modelVersion>`

   `<groupId>com.companyname.project-group</groupId>`
   `<artifactId>project</artifactId>`
   `<version>1.0</version>`
`</project>`
It should be noted that there should be a single POM file for each project.

All POM files require the project element and three mandatory fields: groupId, artifactId, version.

Projects notation in repository is groupId:artifactId:version.

Minimal requirements for a POM −

Sr.No.	Node & Description
1	
Project root

This is project root tag. You need to specify the basic schema settings such as apache schema and w3.org specification.

2	
Model version

Model version should be 4.0.0.

3	
groupId

This is an Id of project's group. This is generally unique amongst an organization or a project. For example, a banking group com.company.bank has all bank related projects.

4	
artifactId

This is an Id of the project. This is generally name of the project. For example, consumer-banking. Along with the groupId, the artifactId defines the artifact's location within the repository.

5	
version

This is the version of the project. Along with the groupId, It is used within an artifact's repository to separate versions from each other. For example −

com.company.bank:consumer-banking:1.0

com.company.bank:consumer-banking:1.1.

## Super POM
The Super POM is Maven’s default POM. All POMs inherit from a parent or default (despite explicitly defined or not). This base POM is known as the Super POM, and contains values inherited by default.

Maven use the effective POM (configuration from super pom plus project configuration) to execute relevant goal. It helps developers to specify minimum configuration detail in his/her pom.xml. Although configurations can be overridden easily.

An easy way to look at the default configurations of the super POM is by running the following command: mvn help:effective-pom

Create a pom.xml in any directory on your computer.Use the content of above mentioned example pom.

In example below, We've created a pom.xml in C:\MVN\project folder.

Now open command console, go the folder containing pom.xml and execute the following mvn command.

C:\MVN\project>mvn help:effective-pom
Maven will start processing and display the effective-pom.

[INFO] Scanning for projects...
[INFO] Searching repository for plugin with prefix: 'help'.
[INFO] ------------------------------------------------------------------------
[INFO] Building Unnamed - com.companyname.project-group:project-name:jar:1.0
[INFO]    task-segment: [help:effective-pom] (aggregator-style)
[INFO] ------------------------------------------------------------------------
[INFO] [help:effective-pom {execution: default-cli}]
[INFO]

.....

[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] ------------------------------------------------------------------------
[INFO] Total time: < 1 second
[INFO] Finished at: Thu Jul 05 11:41:51 IST 2012
[INFO] Final Memory: 6M/15M
[INFO] ------------------------------------------------------------------------
Effective POM displayed as result in console, after inheritance, interpolation, and profiles are applied.

<?xml version="1.0" encoding="UTF-8"?>
<!-- ============================================== -->
<!-- -->
<!-- Generated by Maven Help Plugin on 2015-04-09T11:41:51 -->
<!-- See: http://maven.apache.org/plugins/maven-help-plugin/ -->
<!-- -->
<!-- ==============================================-->

<!-- ==============================================-->
<!-- -->
<!-- Effective POM for project -->
<!-- 'com.companyname.project-group:project-name:jar:1.0' -->
<!-- -->
<!-- ============================================== -->

`<project xmlns = "http://maven.apache.org/POM/4.0.0" xmlns:xsi = "http://www.w3.org/`

`2001/XMLSchema-instance" xsi:schemaLocation = "http://maven.apache.org/POM/4.0.0 `

`http://maven.apache.org/xsd/maven-4.0.0.xsd">`
   `<modelVersion>4.0.0</modelVersion>`
   `<groupId>com.companyname.project-group</groupId>`
   `<artifactId>project</artifactId>`
   `<version>1.0</version>`
   `<build>`
      `<sourceDirectory>C:\MVN\project\src\main\java</sourceDirectory>`
      `<scriptSourceDirectory>src/main/scripts</scriptSourceDirectory>`

      `<testSourceDirectory>C:\MVN\project\src\test\java</testSourceDirectory>`
      `<outputDirectory>C:\MVN\project\target\classes</outputDirectory>`
      `<testOutputDirectory>C:\MVN\project\target\test-classes</testOutputDirectory>`
      `<resources>`
         `<resource>`
            `<mergeId>resource-0</mergeId>`
            `<directory>C:\MVN\project\src\main\resources</directory>`
         `</resource>`
      `</resources>`
      `<testResources>`
         `<testResource>`
            `<mergeId>resource-1</mergeId>`
            `<directory>C:\MVN\project\src\test\resources</directory>`
         `</testResource>`
      `</testResources>`
      `<directory>C:\MVN\project\target</directory>`
      `<finalName>project-1.0</finalName>`
   
      `<pluginManagement>`
         `<plugins>`
            `<plugin>`
               `<artifactId>maven-antrun-plugin</artifactId>`
               `<version>1.3</version>`
            `</plugin>`
            `<plugin>`
               `<artifactId>maven-assembly-plugin<  /artifactId>`
               `<version>2.2-beta-2</version>`
            `</plugin>`
            `<plugin>`
               `<artifactId>maven-clean-plugin<  /artifactId>`
               `<version>2.2</version>`
            `</plugin>`
         
            `<plugin>`
               `<artifactId>maven-compiler-plugin</artifactId>`
               `<version>2.0.2</version>`
            `</plugin>`
            `<plugin>`
               `<artifactId>maven-dependency-plugin</artifactId>     `
               `<version>2.0</version>`
            `</plugin>`
            `<plugin>`
               `<artifactId>maven-deploy-plugin</artifactId>`
               `<version>2.4</version>`
            `</plugin>`
         
            `<plugin>`
               `<artifactId>maven-ear-plugin</artifactId>`
               `<version>2.3.1</version>`
            `</plugin>`
            `<plugin>`
               `<artifactId>maven-ejb-plugin</artifactId>`
               `<version>2.1</version>`
            `</plugin>`
            `<plugin>`
               `<artifactId>maven-install-plugin</artifactId>`
               `<version>2.2</version>`
            `</plugin>`
         
            `<plugin>`
               `<artifactId>maven-jar-plugin</artifactId>`
               `<version>2.2</version>`
            `</plugin>`
            `<plugin>`
               `<artifactId>maven-javadoc-plugin</artifactId>`
               `<version>2.5</version>`
            `</plugin>`
            `<plugin>`
               `<artifactId>maven-plugin-plugin</artifactId>`
               `<version>2.4.3</version>`
            `</plugin>`
         
            `<plugin>`
               `<artifactId>maven-rar-plugin</artifactId>`
               `<version>2.2</version>`
            `</plugin>`
            `<plugin>`
               `<artifactId>maven-release-plugin</artifactId>`
               `<version>2.0-beta-8</version>`
            `</plugin>`
            `<plugin>`
               `<artifactId>maven-resources-plugin</artifactId>`
               `<version>2.3</version>`
            `</plugin>`
         
            `<plugin>`
               `<artifactId>maven-site-plugin</artifactId>`
               `<version>2.0-beta-7</version>`
            `</plugin>`
            `<plugin>`
               `<artifactId>maven-source-plugin</artifactId>`
               `<version>2.0.4</version>`
            `</plugin>`
            `<plugin>`
               `<artifactId>maven-surefire-plugin</artifactId>`
               `<version>2.4.3</version>`
            `</plugin>`
            `<plugin>`
               `<artifactId>maven-war-plugin</artifactId>`
               `<version>2.1-alpha-2</version>`
            `</plugin>`
         `</plugins>`
      `</pluginManagement>`
   
      `<plugins>`
         `<plugin>`
            `<artifactId>maven-help-plugin</artifactId>`
            `<version>2.1.1</version>`
         `</plugin>`
      `</plugins>`
   `</build>`
   
   `<repositories>`
      `<repository>`
         `<snapshots>`
            `<enabled>false</enabled>`
         `</snapshots>`
         `<id>central</id>`
         `<name>Maven Repository Switchboard</name>`
         `<url>http://repo1.maven.org/maven2</url>`
      `</repository>`
   `</repositories>`
   `<pluginRepositories>`
      `<pluginRepository>`
         `<releases>`
            `<updatePolicy>never</updatePolicy>`
         `</releases>`
         `<snapshots>`
            `<enabled>false</enabled>`
         `</snapshots>`
         `<id>central</id>`
         `<name>Maven Plugin Repository</name>`
         `<url>http://repo1.maven.org/maven2</url>`
      `</pluginRepository>`
   `</pluginRepositories>`
   `<reporting>`
      `<outputDirectory>C:\MVN\project\target/site</outputDirectory>`
   `</reporting>`
`</project>`
`In above pom`.xml, you can see the default project source folders structure, output directory, plug-ins required, repositories, reporting directory, which Maven will be using while executing the desired goals.

Maven pom.xml is also not required to be written manually. Maven provides numerous archetype plugins to create projects, which in order, create the project structure and pom.xml

# What is Build Lifecycle?

A Build Lifecycle is a well-defined sequence of phases, which define the order in which the goals are to be executed. Here phase represents a stage in life cycle. As an example, a typical Maven Build Lifecycle consists of the following sequence of phases.

PVCTPID

P- Prepare Resources

V- Validate

C- compile

T- Test

P- Package

I- Intsall

D- Deploy

## What is Build Profile?
A Build profile is a set of configuration values, which can be used to set or override default values of Maven build. Using a build profile, you can customize build for different environments such as Production v/s Development environments.

Profiles are specified in pom.xml file using its activeProfiles/profiles elements and are triggered in variety of ways. Profiles modify the POM at build time, and are used to give parameters different target environments (for example, the path of the database server in the development, testing, and production environments).

Types of Build Profile

per project - Defined in the project POM file, pom.xml
per user - Defined in Maven settings xml file (%USER_HOME%/.m2/settings.xml)
global -Defined in Maven global settings xml file (%M2_HOME%/conf/settings.xml)

Profile Activation
There may be multiple profiles as per dev,prod,test environments and when you build you may want to use any one of them, in this case we can manually do it doing running mvn command

Explicit activation

1. make an entry of profile in configuration and goals in pom.xml like below 


`<project xmlns = "http://maven.apache.org/POM/4.0.0"
   xmlns:xsi = "http://www.w3.org/2001/XMLSchema-instance"
   xsi:schemaLocation = "http://maven.apache.org/POM/4.0.0
   http://maven.apache.org/xsd/maven-4.0.0.xsd">
   <modelVersion>4.0.0</modelVersion>
   <groupId>com.companyname.projectgroup</groupId>
   <artifactId>project</artifactId>
   <version>1.0</version>
   <profiles>
      <profile>
         <id>test</id>
         <build>
            <plugins>
               <plugin>
                  <groupId>org.apache.maven.plugins</groupId>
                  <artifactId>maven-antrun-plugin</artifactId>
                  <version>1.1</version>
                  <executions>
                     <execution>
                        <phase>test</phase>
                        <goals>
                           <goal>run</goal>
                        </goals>
                        <configuration>
                           <tasks>
                              <echo>Using env.test.properties</echo>
                              <copy file="src/main/resources/env.test.properties"
                                 tofile="${project.build.outputDirectory}
                                 /env.properties"/>
                           </tasks>
                        </configuration>
                     </execution>
                  </executions>
               </plugin>
            </plugins>
         </build>
      </profile>
   </profiles>
</project>`

Now open the command console, go to the folder containing pom.xml and execute the following mvn command. Pass the profile name as argument using -P option.

C:\MVN\project>mvn test -Ptest
Maven will start processing and displaying the result of test build profile.

[INFO] Scanning for projects...
[INFO] ------------------------------------------------------------------
[INFO] Building Unnamed - com.companyname.projectgroup:project:jar:1.0
[INFO] task-segment: [test]
[INFO] ------------------------------------------------------------------
[INFO] [resources:resources {execution: default-resources}]

[WARNING] Using platform encoding (Cp1252 actually) to copy filtered resources,
i.e. build is platform dependent!

[INFO] Copying 3 resources
[INFO] [compiler:compile {execution: default-compile}]
[INFO] Nothing to compile - all classes are up to date
[INFO] [resources:testResources {execution: default-testResources}]

[WARNING] Using platform encoding (Cp1252 actually) to copy filtered resources,
i.e. build is platform dependent!

[INFO] skip non existing resourceDirectory C:\MVN\project\src\test\resources
[INFO] [compiler:testCompile {execution: default-testCompile}]
[INFO] Nothing to compile - all classes are up to date
[INFO] [surefire:test {execution: default-test}]
[INFO] Surefire report directory: C:\MVN\project\target\surefire-reports

-------------------------------------------------------
T E S T S
-------------------------------------------------------

There are no tests to run.
Results :
Tests run: 0, Failures: 0, Errors: 0, Skipped: 0
[INFO] [antrun:run {execution: default}]
[INFO] Executing tasks
[echo] Using env.test.properties
[INFO] Executed tasks

[INFO] ------------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] ------------------------------------------------------------------

[INFO] Total time: 1 second
[INFO] Finished at: Sun Jul 08 14:55:41 IST 2012
[INFO] Final Memory: 8M/64M
[INFO] ------------------------------------------------------------------ 


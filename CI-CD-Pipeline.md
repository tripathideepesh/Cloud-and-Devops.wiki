**Introduction**
continuous delivery is the capability to release a software at all times. It is a practice which ensures that the software is always in a production-ready state.

**Jenkins pipeline?**

A pipeline is a collection of jobs that brings the software from version control into the hands of the end users by using automation tools.

There have been multiple Jenkins pipeline releases including, Jenkins Build flow, Jenkins Build Pipeline plugin, Jenkins Workflow, etc.

**Key features are:**

* They represent multiple Jenkins jobs as one whole workflow in the form of a pipeline.
* What do these pipelines do? These pipelines are a collection of Jenkins jobs which trigger each other in a specified sequence.

Example

 Suppose I’m developing a small application on Jenkins and I want to build, test and deploy it. To do this, I will allot 3 jobs to perform each process. So, job1 would be for build, job2 would perform tests and job3 for deployment. I can use the Jenkins build pipeline plugin to perform this task. After creating three jobs and chaining them in a sequence, the build plugin will run these jobs as a pipeline.

This approach is only suitable for small application when the application is big its maintenance cost increases with number of processes , to resolve this problem jenkins pipeline project came into picture.

**Key Features of Pipeline**

The key feature of this pipeline is to define the entire deployment flow through code. 

**What does this mean? **

It means that all the standard jobs defined by Jenkins are manually written as one whole script and they can be stored in a version control system. It basically follows the ‘pipeline as code’ discipline. 

Instead of building several jobs for each phase, you can now code the entire workflow and put it in a Jenkinsfile.

# Jenkinsfile?

A Jenkinsfile is a text file that stores the entire workflow as code and it can be checked into a SCM on your local system. 

It is written based on two syntaxes, namely:

## Declarative pipeline syntax:

Declarative pipeline is a relatively new feature that supports the pipeline as code concept.This code is written in a Jenkinsfile which can be checked into a source control management system such as Git.

The declarative pipeline is defined within a block labelled ‘pipeline’ 

## Scripted pipeline syntax:

In this pipeline, the Jenkinsfile is written on the Jenkins UI instance.

Scripted pipeline is defined within a ‘node’ 

## Pipeline

This is a user defined block which contains all the processes such as build, test, deploy, etc. It is a collection of all the stages in a Jenkinsfile. 

All the stages and steps are defined within this block. It is the key block for a declarative pipeline syntax.

pipeline {

}

## Node

A node is a machine that executes an entire workflow. It is a key part of the scripted pipeline syntax.

node {

}


There are various mandatory sections which are common to both the declarative and scripted pipelines, such as stages, agent and steps that must be defined within the pipeline

### Agent
An agent is a directive that can run multiple builds with only one instance of Jenkins. This feature helps to distribute the workload to different agents and execute several projects within a single Jenkins instance. It instructs Jenkins to allocate an executor for the builds.

A single agent can be specified for an entire pipeline or specific agents can be allotted to execute each stage within a pipeline. Few of the parameters used with agents are:

### Any
Runs the pipeline/ stage on any available agent.

### None
This parameter is applied at the root of the pipeline and it indicates that there is no global agent for the entire pipeline and each stage must specify its own agent.

### Label
Executes the pipeline/stage on the labelled agent.

### Docker
This parameter uses docker container as an execution environment for the pipeline or a specific stage. In the below example I’m using docker to pull an ubuntu image. This image can now be used as an execution environment to run multiple commands.

pipeline {
 agent {
       docker {
                image 'ubuntu'
              }
       }

}

###  Stages
This block contains all the work that needs to be carried out. 

pipeline {
 agent any {
      stages {
               stage ('build') {
                  steps {
                              echo " running build phase" 
                        }
               }
               stage ('test)   {
                   steps {
                              echo " running test phase" 
                        }
              }
              stage ('deploy') {
                   steps {
                              echo " running deploy phase" 
                        }
              }
            }
          }
}


Example **of Declarative Pipeline **

	
`pipeline {`
         `agent any`
         `stages {`
                 `stage('One') {`
                 `steps {`
                     `echo 'Hi, this is deepesh'`
                 `}`
                 `}`
                 `stage('Two') {`
                 `steps {`
                    `input('Do you want to proceed?')`
                 `}`
                 `}`
                 `stage('Three') {`
                 `when {`
                       `not {`
                            `branch "master"`
                       `}`
                 `}`
                 `steps {`
                       `echo "Hello"`
                 `}`
                 `}`
                 `stage('Four') {`
                 `parallel { `
                            `stage('Unit Test') {`
                           `steps {`
                                `echo "Running the unit test..."`
                           `}`
                           `}`
                            `stage('Integration test') {`
                              `agent {`
                                    `docker {`
                                            `reuseNode true`
                                            `image 'ubuntu'`
                                           `}`
                                    `}`
                              `steps {`
                                `echo "Running the integration test..."`
                              `}`
                           `}`
                           `}`
                           `}`
              `}`
`}`


**Scripted Pipeline**

`node {`
      `for (i=0; i<2; i++) { `
           `stage "Stage #"+i`
           `print 'Hello, world !'`
           `if (i==0)`
           `{`
               `git "https://github.com/Zulaikha12/gitnew.git"`
               `echo 'Running on Stage #0'`
           `}`
           `else {`
               `build 'Declarative pipeline'`
               `echo 'Running on Stage #1'`
           `}`
      `}`
`}`

In the above code I have defined a ‘node’ block within which I’m running the following:

The conditional ‘for’ loop. This for loop is for creating 2 stages namely, Stage #0 and Stage #1. Once the stages are created they print the ‘hello world!’ message
Next, I’m defining a simple ‘if else’ statement. If the value of ‘i’ equals to zero, then stage #0 will execute the following commands (git and echo). A ‘git’ command is used to clone the specified git directory and the echo command simply displays the specified message
The else statement is executed when ‘i’ is not equal to zero. Therefore, stage #1 will run the commands within the else block. The ‘build’ command simply runs the job specified, in this case it runs the ‘Declarative pipeline’ that we created earlier in the demo. Once it completes the execution of the job, it runs the echo command

### post
The post section defines one or more additional steps that are run upon the completion of a Pipeline’s or stage’s run (depending on the location of the post section within the Pipeline). post can support any of of the following post-condition blocks: always, changed, fixed, regression, aborted, failure, success, unstable, unsuccessful, and cleanup. These condition blocks allow the execution of steps inside each condition depending on the completion status of the Pipeline or stage. The condition blocks are executed in the order shown below.

In the top-level pipeline block and each stage block.

Conditions
always
Run the steps in the post section regardless of the completion status of the Pipeline’s or stage’s run.

changed
Only run the steps in post if the current Pipeline’s or stage’s run has a different completion status from its previous run.

fixed
Only run the steps in post if the current Pipeline’s or stage’s run is successful and the previous run failed or was unstable.

regression
Only run the steps in post if the current Pipeline’s or stage’s run’s status is failure, unstable, or aborted and the previous run was successful.

aborted
Only run the steps in post if the current Pipeline’s or stage’s run has an "aborted" status, usually due to the Pipeline being manually aborted. This is typically denoted by gray in the web UI.

failure
Only run the steps in post if the current Pipeline’s or stage’s run has a "failed" status, typically denoted by red in the web UI. Note that if you manually set currentBuild.result = 'FAILURE' in a stage and have a failure post condition on that stage, the failure will not fire for that stage.

success
Only run the steps in post if the current Pipeline’s or stage’s run has a "success" status, typically denoted by blue or green in the web UI.

unstable
Only run the steps in post if the current Pipeline’s or stage’s run has an "unstable" status, usually caused by test failures, code violations, etc. This is typically denoted by yellow in the web UI.

unsuccessful
Only run the steps in post if the current Pipeline’s or stage’s run has not a "success" status. This is typically denoted in the web UI depending on the status previously mentioned

cleanup
Run the steps in this post condition after every other post condition has been evaluated, regardless of the Pipeline or stage’s status.

Example
Jenkinsfile (Declarative Pipeline)
> `pipeline {`
>     `agent any`
>     `stages {`
>         `stage('Example') {`
>             `steps {`
>                 `echo 'Hello World'`
>             `}`
>         `}`
>     `}`
>     `post { `
>         `always { `
>             `echo 'I will always say Hello again!'`
>         `}`
>     `}`
> `}`
Conventionally, the post section should be placed at the end of the Pipeline.
Post-condition blocks contain steps the same as the steps section.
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

cripted pipeline is defined within a ‘node’ 
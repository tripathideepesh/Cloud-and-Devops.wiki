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


pipeline{
    agent any 
    stages{
        
        stage ('Cleaning Workspace'){
            steps{
                dir ('/home/deepesh/.jenkins/workspace/Project_Pipeline/bright'){
                    echo "cleaning bright workspace"
                    deleteDir()
                }
                dir ('/home/deepesh/.jenkins/workspace/Project_Pipeline/spark'){
                    echo "cleaning spark workspace"
                    deleteDir()
                }
                dir ('/home/deepesh/.jenkins/workspace/Project_Pipeline/microservices'){
                    echo "cleaning microservices workspace"
                    deleteDir()
                }
                dir ('/home/deepesh/.jenkins/workspace/Project_Pipeline') {
                    echo "creating checkout subdirectories"
                    sh '''
                    mkdir bright
                    mkdir spark
                    mkdir microservices'''
                }
            }
        }
        stage (' bright Checkout->Build') {
            steps {
                
                dir ('/home/deepesh/.jenkins/workspace/Project_Pipeline/bright') {
                echo "Checking out bright from SCM"
                checkout([$class: 'GitSCM', branches: [[name: '*/integration']], doGenerateSubmoduleConfigurations: false, extensions: [], submoduleCfg: [], userRemoteConfigs: [[credentialsId: '248d5cd0-ad5f-48d3-b288-180d734df77e', url: 'ssh://vcs-user@<IP:Port>/source/rtdeepeshbrightmain.git']]])
                echo "Building bright"
                sh 'cd /home/deepesh/.jenkins/workspace/Project_Pipeline/bright && /usr/share/maven/bin/mvn -f pom.xml clean compile -DskipTests=true package -o '
                }
                
            }
        }
            
        stage (' Spark Services Checkout') {
            steps{
               
               dir ('/home/deepesh/.jenkins/workspace/Project_Pipeline/spark') {
                echo  "Checking out  Flumeservice from SCM"
                checkout([$class: 'GitSCM', branches: [[name: '*/integration']], doGenerateSubmoduleConfigurations: false, extensions: [], submoduleCfg: [], userRemoteConfigs: [[credentialsId: '248d5cd0-ad5f-48d3-b288-180d734df77e', url: 'ssh://vcs-user@<IP:Port>/source/rtdeepeshspark.git']]])
                }
               
            }
        }
        
                stage (' Spark Services build') {
            steps{
               
               dir ('/home/deepesh/.jenkins/workspace/Project_Pipeline/spark/FlumeService') {
                echo "Building Spark FlumeService"
                sh 'cd /home/deepesh/.jenkins/workspace/Project_Pipeline/spark/FlumeService && /usr/share/maven/bin/mvn -f pom.xml clean compile -DskipTests=true package -o '
                }
               dir ('/home/deepesh/.jenkins/workspace/Project_Pipeline/spark/SparkService1') {
                echo "Building Spark SparkService1"
                sh 'cd /home/deepesh/.jenkins/workspace/Project_Pipeline/spark/SparkService1 && /usr/share/maven/bin/mvn -f pom.xml clean compile -DskipTests=true package -o '
                }
                dir ('/home/deepesh/.jenkins/workspace/Project_Pipeline/spark/SparkService2') {
                echo "Building Spark SparkService2"
                sh 'cd /home/deepesh/.jenkins/workspace/Project_Pipeline/spark/SparkService2 && /usr/share/maven/bin/mvn -f pom.xml clean compile -DskipTests=true package -o '
                }
            }
        }
        
        stage (' MicroServices Checkout') {
            steps{
               
                dir ('/home/deepesh/.jenkins/workspace/Project_Pipeline/microservices') {
                echo  "Checking out  Microservices from SCM"
                checkout([$class: 'GitSCM', branches: [[name: '*/integration']], doGenerateSubmoduleConfigurations: false, extensions: [], submoduleCfg: [], userRemoteConfigs: [[credentialsId: '248d5cd0-ad5f-48d3-b288-180d734df77e', url: 'ssh://vcs-user@<IP:Port>/source/rtdeepeshmicroservices.git']]])
                }
               
            }
        }
        
           stage (' MicroServices Building') {
            steps{
               
                dir ('/home/deepesh/.jenkins/workspace/Project_Pipeline/microservices/CacheDropwizard') {
                echo "Building CacheDropwizard"
                sh 'cd /home/deepesh/.jenkins/workspace/Project_Pipeline/microservices/CacheDropwizard && /usr/share/maven/bin/mvn -f pom.xml clean compile -DskipTests=true package -o '
                }
                
                dir ('/home/deepesh/.jenkins/workspace/Project_Pipeline/microservices/Novelvox_Dropwizard') {
                echo "Building Novelvox_Dropwizard"
                sh 'cd /home/deepesh/.jenkins/workspace/Project_Pipeline/microservices/Novelvox_Dropwizard && /usr/share/maven/bin/mvn -f pom.xml clean compile -DskipTests=true package -o '
                }
                
                dir ('/home/deepesh/.jenkins/workspace/Project_Pipeline/microservices/hbaseDataService') {
                echo "Building hbaseDataService"
                sh 'cd /home/deepesh/.jenkins/workspace/Project_Pipeline/microservices/hbaseDataService && /usr/share/maven/bin/mvn -f pom.xml clean compile -DskipTests=true package -o '
                }
                
                dir ('/home/deepesh/.jenkins/workspace/Project_Pipeline/microservices/SpeedTest') {
                echo "Building SpeedTest"
                sh 'cd /home/deepesh/.jenkins/workspace/Project_Pipeline/microservices/SpeedTest && /usr/share/maven/bin/mvn -f pom.xml clean compile -DskipTests=true package -o '
                }
                
                dir ('/home/deepesh/.jenkins/workspace/Project_Pipeline/microservices/WebSpeedTest') {
                echo "Building WebSpeedTest"
                sh 'cd /home/deepesh/.jenkins/workspace/Project_Pipeline/microservices/WebSpeedTest && /usr/share/maven/bin/mvn -f pom.xml clean compile -DskipTests=true package -o '
                }
                
                dir ('/home/deepesh/.jenkins/workspace/Project_Pipeline/microservices/NVRest') {
                echo "Building NVRest"
                sh 'cd /home/deepesh/.jenkins/workspace/Project_Pipeline/microservices/NVRest && /usr/share/maven/bin/mvn -f pom.xml clean compile -DskipTests=true package -o '
                }
            }
        }
    }
}``
pipeline{
    agent any 
    stages{
        
        stage ('Cleaning Workspace'){
            steps{
                dir ('/home/kamal/.jenkins/workspace/JCP_Project_Pipeline/foresight'){
                    echo "cleaning foresight workspace"
                    deleteDir()
                }
                dir ('/home/kamal/.jenkins/workspace/JCP_Project_Pipeline/spark'){
                    echo "cleaning spark workspace"
                    deleteDir()
                }
                dir ('/home/kamal/.jenkins/workspace/JCP_Project_Pipeline/microservices'){
                    echo "cleaning microservices workspace"
                    deleteDir()
                }
                dir ('/home/kamal/.jenkins/workspace/JCP_Project_Pipeline') {
                    echo "creating checkout subdirectories"
                    sh '''
                    mkdir foresight
                    mkdir spark
                    mkdir microservices'''
                }
            }
        }
        stage ('JCP Foresight Checkout->Build') {
            steps {
                
                dir ('/home/kamal/.jenkins/workspace/JCP_Project_Pipeline/foresight') {
                echo "Checking out Foresight from SCM"
                checkout([$class: 'GitSCM', branches: [[name: '*/integration']], doGenerateSubmoduleConfigurations: false, extensions: [], submoduleCfg: [], userRemoteConfigs: [[credentialsId: '248d5cd0-ad5f-48d3-b288-180d734df77e', url: 'ssh://vcs-user@10.140.104.31:8222/source/rtjioforesightjcpmain.git']]])
                echo "Building Foresight"
                sh 'cd /home/kamal/.jenkins/workspace/JCP_Project_Pipeline/foresight && /usr/share/maven/bin/mvn -f pom.xml clean compile -DskipTests=true package -o '
                }
                
            }
        }
            
        stage ('JCP Spark Services Checkout') {
            steps{
               
               dir ('/home/kamal/.jenkins/workspace/JCP_Project_Pipeline/spark') {
                echo  "Checking out JCP Flumeservice from SCM"
                checkout([$class: 'GitSCM', branches: [[name: '*/integration']], doGenerateSubmoduleConfigurations: false, extensions: [], submoduleCfg: [], userRemoteConfigs: [[credentialsId: '248d5cd0-ad5f-48d3-b288-180d734df77e', url: 'ssh://vcs-user@10.140.104.31:8222/source/rtjiojcpspark.git']]])
                }
               
            }
        }
        
                stage ('JCP Spark Services build') {
            steps{
               
               dir ('/home/kamal/.jenkins/workspace/JCP_Project_Pipeline/spark/FlumeService') {
                echo "Building Spark FlumeService"
                sh 'cd /home/kamal/.jenkins/workspace/JCP_Project_Pipeline/spark/FlumeService && /usr/share/maven/bin/mvn -f pom.xml clean compile -DskipTests=true package -o '
                }
               dir ('/home/kamal/.jenkins/workspace/JCP_Project_Pipeline/spark/SparkService1') {
                echo "Building Spark SparkService1"
                sh 'cd /home/kamal/.jenkins/workspace/JCP_Project_Pipeline/spark/SparkService1 && /usr/share/maven/bin/mvn -f pom.xml clean compile -DskipTests=true package -o '
                }
                dir ('/home/kamal/.jenkins/workspace/JCP_Project_Pipeline/spark/SparkService2') {
                echo "Building Spark SparkService2"
                sh 'cd /home/kamal/.jenkins/workspace/JCP_Project_Pipeline/spark/SparkService2 && /usr/share/maven/bin/mvn -f pom.xml clean compile -DskipTests=true package -o '
                }
            }
        }
        
        stage ('JCP MicroServices Checkout') {
            steps{
               
                dir ('/home/kamal/.jenkins/workspace/JCP_Project_Pipeline/microservices') {
                echo  "Checking out JCP Microservices from SCM"
                checkout([$class: 'GitSCM', branches: [[name: '*/integration']], doGenerateSubmoduleConfigurations: false, extensions: [], submoduleCfg: [], userRemoteConfigs: [[credentialsId: '248d5cd0-ad5f-48d3-b288-180d734df77e', url: 'ssh://vcs-user@10.140.104.31:8222/source/rtjiojcpmicroservices.git']]])
                }
               
            }
        }
        
           stage ('JCP MicroServices Building') {
            steps{
               
                dir ('/home/kamal/.jenkins/workspace/JCP_Project_Pipeline/microservices/CacheDropwizard') {
                echo "Building CacheDropwizard"
                sh 'cd /home/kamal/.jenkins/workspace/JCP_Project_Pipeline/microservices/CacheDropwizard && /usr/share/maven/bin/mvn -f pom.xml clean compile -DskipTests=true package -o '
                }
                
                dir ('/home/kamal/.jenkins/workspace/JCP_Project_Pipeline/microservices/Novelvox_Dropwizard') {
                echo "Building Novelvox_Dropwizard"
                sh 'cd /home/kamal/.jenkins/workspace/JCP_Project_Pipeline/microservices/Novelvox_Dropwizard && /usr/share/maven/bin/mvn -f pom.xml clean compile -DskipTests=true package -o '
                }
                
                dir ('/home/kamal/.jenkins/workspace/JCP_Project_Pipeline/microservices/hbaseDataService') {
                echo "Building hbaseDataService"
                sh 'cd /home/kamal/.jenkins/workspace/JCP_Project_Pipeline/microservices/hbaseDataService && /usr/share/maven/bin/mvn -f pom.xml clean compile -DskipTests=true package -o '
                }
                
                dir ('/home/kamal/.jenkins/workspace/JCP_Project_Pipeline/microservices/SpeedTest') {
                echo "Building SpeedTest"
                sh 'cd /home/kamal/.jenkins/workspace/JCP_Project_Pipeline/microservices/SpeedTest && /usr/share/maven/bin/mvn -f pom.xml clean compile -DskipTests=true package -o '
                }
                
                dir ('/home/kamal/.jenkins/workspace/JCP_Project_Pipeline/microservices/WebSpeedTest') {
                echo "Building WebSpeedTest"
                sh 'cd /home/kamal/.jenkins/workspace/JCP_Project_Pipeline/microservices/WebSpeedTest && /usr/share/maven/bin/mvn -f pom.xml clean compile -DskipTests=true package -o '
                }
                
                dir ('/home/kamal/.jenkins/workspace/JCP_Project_Pipeline/microservices/NVRest') {
                echo "Building NVRest"
                sh 'cd /home/kamal/.jenkins/workspace/JCP_Project_Pipeline/microservices/NVRest && /usr/share/maven/bin/mvn -f pom.xml clean compile -DskipTests=true package -o '
                }
            }
        }
    }
}
### first install java if it is not installed.

sudo apt install openjdk-8-jdk

### get right package downloaded with below command

wget https://bintray.com/jfrog/artifactory/download_file?file_path=jfrog-artifactory-oss-6.7.3.zip -O artifactory.zip

### unzip the content

unzip artifactory.zip 
cd artifactory-oss-6.5.1/
cd tomcat/
mkdir logs

### Go to Artifactory Home
cd ~/artifactory/artifactory-oss-6.7.3/bin 

run the artifactory
./artifactoryctl start

### Open in GUI
http://localhost:8081/artifactory

### Do initial setup using artifactory wizard
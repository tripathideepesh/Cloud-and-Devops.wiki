Start by updating the package index:

sudo apt update
Copy
Next, install Maven by typing the following command:

sudo apt install maven

Copy Verify the installation by running the mvn -version command:

mvn -version

Setup environment variables

sudo nano /etc/profile.d/maven.sh

Copy Paste the following configuration:

"/etc/profile.d/maven.sh
export JAVA_HOME=/usr/lib/jvm/default-java
export M2_HOME=/opt/maven
export MAVEN_HOME=/opt/maven
export PATH=${M2_HOME}/bin:${PATH}"

sudo chmod +x /etc/profile.d/maven.sh

source /etc/profile.d/maven.sh
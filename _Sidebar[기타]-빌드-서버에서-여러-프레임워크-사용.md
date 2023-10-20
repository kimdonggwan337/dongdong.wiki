### Open JDK 다운로드
<pre>
wget https://download.java.net/java/GA/jdk17.0.2/dfd4a8d0985749f896bed50d7138ee7f/8/GPL/openjdk-17.0.2_linux-x64_bin.tar.gz
</pre>

### Gradle 다운로드
<pre>
wget https://services.gradle.org/distributions/gradle-8.0-bin.zip
</pre>

### Maven 다운로드
<pre>
wget https://mirror.apache-kr.org/apache/maven/maven-3/3.8.8/binaries/apache-maven-3.8.8-bin.tar.gz
tar xvf apache-maven-3.8.8-bin.tar.gz
</pre>

### Ant 다운로드
<pre>
wget https://downloads.apache.org/ant/binaries/apache-ant-1.10.11-bin.tar.gz
tar -xvzf apache-ant-1.10.11-bin.tar.gz
</pre>

### 파일명: Maven3.8.8.sh
<pre>
export M2_HOME=/home/gitlab-runner/maven/apache-maven-3.8.8
export PATH=${M2_HOME}/bin:${PATH}
</pre>

### 파일명: OpenJDK17.sh
<pre>
export JAVA_HOME=/usr/local/openJDK/jdk-17.0.2
export PATH=${JAVA_HOME}/bin:${PATH}
</pre>

### 파일명: Gradle8.0.sh
<pre>
export GRADLE_HOME=/usr/local/gradle/gradle-8.0
export PATH=${GRADLE_HOME}/bin:${PATH}
</pre>

### 파일명: Ant1.10.11.sh
<pre>
export ANT_HOME=/home/azureuser/ant/apache-ant-1.10.14
export PATH=${ANT_HOME}/bin:$PATH
</pre>

### Azure Container Registry login
<pre>
$ vi ACR.sh
#!/bin/bash

docker login [Azure Container Registry login Server Name] --username [username] --password-stdin <<< [Registry Password]
</pre>
![image](uploads/7cbdf8244021103c86f377133d9a40cb/image.png)
![image](uploads/1ebf86aee8ed8202602c9f66493f3886/image.png)
![image](uploads/23b214342f685924243bc12292a69e35/image.png)

### [참고]
<pre>
source OpenJDK17.sh
source Gradle8.0.sh
source Maven3.8.8.sh
source Ant1.10.11.sh
bash ACR.sh
</pre>

### [참고 .gitlab-ci.yml]
<pre>
stages:         
  - build-adtCollector
  - deploy
  - build-adtConsumer

build-adtCollector:       
  stage: build-adtCollector
  before_script:
    - source /home/gitlab-runner/java/Java11.0.9.sh
    - source /home/gitlab-runner/maven/Maven3.8.8.sh
    - source /home/gitlab-runner/openjdk/OpenJDK17.sh
    - source /home/gitlab-runner/ant/Ant1.10.11.sh
    - source /home/gitlab-runner/gradle/Gradle8.0.sh
    - bash /home/gitlab-runner/repo/ACR.sh
</pre>
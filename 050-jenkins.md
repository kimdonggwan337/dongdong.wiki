# [Jenkins]
* 오픈 소스 지속적 통합(CI) 및 지속적 배포(CD) 도구, 소프트웨어 개발 프로세스의 빌드, 테스트, 배포 등을 자동화하고 관리할 수 있다. 
* 젠킨스는 다양한 플러그인과 함께 여러언어와 프레임워크를 지원한다.
* CI/CD 도구 중 Jenkins 학습하기 위함.


# [Jenkins Master, Agent]
![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/7f3be920-4a08-49a8-a745-991554dd1c9f)
* 젠킨스(Jenkins)를 이용하면서 마스터와 에이전트를 분리하는 이유
* 분산 빌드를 통한 성능 향상: 젠킨스 마스터는 일반적으로 빌드를 관리하고 조정하는 역할, 그러나 모든 빌드 작업을 마스터가 담당하게 되면 과부하가 발생할 수 있음. 이를 해결하기 위해 에이전트를 도입하여 빌드 작업을 분산시키면 마스터의 부하를 줄이고 전체 시스템의 성능을 향상 시킬 수 있음.
* 다양한 환경에서의 빌드 지원: 젠킨스 에이전트는 다양한 운영 체제 환경에서 실행될 수 있있으며, 이를 통해 특정 환경에 의존하는 빌드나 테스트를 수행할 수 있습니다. 예를 들어, Linux 환경에서는 잘 동작하지만 Windows 환경에서는 문제가 발생하는 코드를 찾아낼 수 있습니다.
* 병렬 빌드를 통한 시간 절약: 여러 개의 에이전트를 사용하면 여러 작업을 동시에 수행할 수 있습니다. 이를 통해 빌드 및 테스트 시간을 크게 단축 시킬 수 있습니다.
* 보안 유지: 특정 에이전트에서만 실행되어야 하는 민감한 작업들을 마스터와 분리함으로써 보안을 유지할 수 있습니다.

# [Jenkins 설치]

```
$ mkdir master agent
$ cd agent
$ vi Dockerfile
FROM jenkins/agent
USER root
RUN apt-get update && apt-get install -y python3
USER jenkins
$ docker build -t leszko/jenkins-agent-python .


$ cd master 
$ vi Dockerfile
FROM jenkins/jenkins:lts-jdk11
COPY executors.groovy /usr/share/jenkins/ref/init.groovy.d/executors.groovy
RUN jenkins-plugin-cli --plugins docker-plugin github-branch-source:1.8

$ vi executors.groovy
import jenkins.model.*
Jenkins.instance.setNumExecutors(5)

$ docker build -t jenkins-master .
$ docker run -p 31111:8080 jenkins-master

### Container 확인
$ docker ps
CONTAINER ID   IMAGE            COMMAND                  CREATED       STATUS       PORTS                                                    NAMES
49cd3028d1dd   jenkins-master   "/usr/bin/tini -- /u…"   3 hours ago   Up 3 hours   50000/tcp, 0.0.0.0:31111->8080/tcp, :::31111->8080/tcp   eager_snyder


### images 확인
$ docker images
REPOSITORY                    TAG       IMAGE ID       CREATED       SIZE
jenkins-master                latest    19219442e9ff   3 hours ago   551MB
leszko/jenkins-agent-python   latest    3f08be5f722e   3 hours ago   337MB

### 로그인 비밀번호 확인
$ docker exec -it vigilant_davinci /bin/bash
jenkins@9100e049e4e3:/$ cat /var/jenkins_home/secrets/initialAdminPassword
2e24f88622fb45f6b38f010c4fd266c3

```

# jenkins 로그인 후 import 화면
![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/36665376-1297-46ac-a88a-261e1b2b09cb)

# 계정 생성 후 docker restart
![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/06e93779-d60f-4dd0-9e51-75f22308f207)

# 생성된 계정으로 로그인 > New Item > pipeline
![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/4c45fd52-b130-413f-b05d-9cf19ad22589)

# 빌드 수행
![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/7e4d4f13-d17b-4532-bb18-44ae910815b9)

# Jenkins Agent 추가
![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/e6416776-2998-4e21-9e27-8e77b64371d1)

![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/d83388d0-2f05-470f-bfbb-585e839e9517)

![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/610bbe1c-8678-4b48-82ab-e60c4a239658)

# 노드 서버 접속 후 위 커멘트 입력
```
$ curl -sO http://20.214.182.191:31111/jnlpJars/agent.jar
$ java -jar agent.jar -jnlpUrl http://20.214.182.191:31111/computer/test%2Dnode2/jenkins-agent.jnlp -secret 5f359463c85d76b393c0c606d782bd42aae39a1ee0c5029127b183895029dc7f -workDir "/home/azureuser/docker/agent"
```

![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/1acbbaa6-56e7-4b70-b12c-d29f4ad1f08e)



# [참조]
* https://github.com/AcornPublishing/docker-jenkins
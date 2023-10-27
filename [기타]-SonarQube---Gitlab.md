# [개요]
* 소나큐브는 정적 코드 분석 툴, 즉 소스코드 관리(보안 취약점, 버그)할 수 있도록 여러가지 모니터링 툴을 제공하는 오픈소스 플랫폼

# [장점]
* 오픈소스 프로젝트이기 때문에 라이선스 비용 없이 사용 가능
* 프로그램 설치 후 사용 가능한 Web Monitoring UI (Dashboard) 제공
* 테이블과 차트를 이용하여 시간이 지남에 따라 프로젝트가 얼마나 개선되고 있는지 보여줌
* 소스의 중복이나 복잡도 그리고 유닛 테스트의 커버리지 및 잠재적인 버그의 정보 등, 프로젝트 단위부터 파일 단위까지 제공

# [환경]
* 서버 HostName(IP): vm-kuber-master-001(20.214.182.191)
* Infra: Azure VM
* OS: Ubuntu 20.04.6 LTS

# [사전 작업]

* 환경에 PostgreSQL, JAVA가 설치되어 있어야 함
* TCP 9000 포트가 개방되어 있어야 함.(Azure VM을 사용하므로 Azure Portal에서 네트워크 설정을 통해 열어줌)

## [OpenJDK] 다운로드(SonarQube 7.9.1는 JAVA 버전 11 이상 버전을 사용해야된다)

```
### 해당 서버는 TEST용이므로 여러 OpenJDK Version을 사용할 수도 있어서 바이너리 파일로 설치 

$ pwd
/home/azureuser
$ mkdir jdk
$ wget https://builds.openlogic.com/downloadJDK/openlogic-openjdk/11.0.17+8/openlogic-openjdk-11.0.17+8-linux-x64.tar.gz
$ tar xvf openlogic-openjdk-11.0.17+8-linux-x64.tar.gz
$ rm -rf openlogic-openjdk-11.0.17+8-linux-x64.tar.gz
$ vi OpenJDK17.sh
export JAVA_HOME=/home/azureuser/jdk/jdk11.0.17
export PATH=${JAVA_HOME}/bin:${PATH}
$ chmod +x OpenJDK17.sh
$ source OpenJDK17.sh
$ mv openlogic-openjdk-11.0.17+8-linux-x64 jdk11.0.17
$ java --version
openjdk 17.0.2 2022-01-18
OpenJDK Runtime Environment (build 17.0.2+8-86)
OpenJDK 64-Bit Server VM (build 17.0.2+8-86, mixed mode, sharing)
```
 

## [PostgreSQL] Package 다운로드

```
1. postgresql debian packages repository 추가
$ sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt/ `lsb_release -cs`-pgdg main" > /etc/apt/sources.list.d/pgdg.list'

2. postgresql debian packages repository key 추가
$ sudo wget -q https://www.postgresql.org/media/keys/ACCC4CF8.asc -O - | sudo apt-key add -

3. apt install 명령어로 postgresql 설치
$ sudo apt install postgresql postgresql-contrib -y

4. postgresql 설정
4.1. PGDATA 디렉터리(directory) 생성
$ export LINDAREX_WORKSPACE=${HOME}/workspace
$ mkdir -p ${LINDAREX_WORKSPACE}/pgsql/data

4.2. PGDATA directory 경로(path) 추가
$ sudo vi /etc/profile
--------------------생략--------------------
export LINDAREX_WORKSPACE=/home/azureuser/workspace
export PGDATA=${LINDAREX_WORKSPACE}/pgsql/data
--------------------생략--------------------
위 workspace(LINDAREX_WORKSPACE) directory path는 사용자 계정에 따라 다릅니다.


수정 내역 적용을 위해 아래 명령어를 입력합니다.
$ source /etc/profile

4.3. Database 초기화
$ /usr/lib/postgresql/12/bin/initdb -D ${LINDAREX_WORKSPACE}/pgsql/data
--------------------생략--------------------
Success. You can now start the database server using:

    /usr/lib/postgresql/12/bin/pg_ctl -D /home/azureuser/workspace/pgsql/data -l logfile start
--------------------생략--------------------


4.4. postgresql 설정 수정(아래 설정으로 외부 접속이 가능)
$ sudo vi /etc/postgresql/12/main/postgresql.conf
----------------------------------------
listen_addresses = '*'
----------------------------------------

4.4.1 아래 설정으로 모든 사용자(비밀번호 사용)가 접속이 가능하게 합니다.
$ sudo vi /etc/postgresql/12/main/pg_hba.conf
----------------------------------------
## Add at the bottom
host    all             all             0.0.0.0/0               password
----------------------------------------


```

# [참조] systemctl 명령어로 postgresql 서비스(service) 관리

```
5.1. postgresql service 설정 반영
$ sudo systemctl daemon-reload

5.2. postgresql service 시작
$ sudo systemctl start postgresql.service

5.3. postgresql service 중지
$ sudo systemctl stop postgresql.service

5.4. postgresql service 재시작
$ sudo systemctl restart postgresql.service

5.5. postgresql service 설정 재적용
$ sudo systemctl reload postgresql.service

5.6. postgresql service 상태 조회
$ sudo systemctl status postgresql.service

5.7. postgresql service 활성화(부팅 시 자동 시작)
$ sudo systemctl enable postgresql.service

5.8. postgresql service 비활성화
$ sudo systemctl disable postgresql.service

5.9. postgresql service 및 관련 프로세스 모두 중지
$ sudo systemctl kill postgresql.service
```
![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/5456a31d-4763-4ecc-a46d-1d70ee278edd)


# [SonarQube] 다운로드

```
# workspace 디렉터리를 생성합니다.
$ export LINDAREX_WORKSPACE=${HOME}/workspace
$ mkdir -p ${LINDAREX_WORKSPACE}

1. sonarqube 파일 내려받기
$ wget -P ${LINDAREX_WORKSPACE} https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-7.9.1.zip

2. 내려받은 파일 압축 해제
$ unzip -q ${LINDAREX_WORKSPACE}/sonarqube-7.9.1.zip -d ${LINDAREX_WORKSPACE}

3. Symbolic link 설정
$ ln -s ${LINDAREX_WORKSPACE}/sonarqube-7.9.1 ${LINDAREX_WORKSPACE}/sonarqube

4. PostgreSQL 설정 sonarqube와 연동 될 사용자 계정과 데이터베이스(Database)를 생성합니다.
4.1. postgres 계정 로그인
$ sudo su - postgres

4.2. psql utility 실행
$ psql postgres

4.3. 사용자 생성
postgres=# create user sonar;

4.4. 사용자 Role 설정
postgres=# alter role sonar with createdb;

4.5. 사용자 비밀번호 설정
$ postgres=# alter user sonar with encrypted password 'sonar-password';
$ postgres=# alter user postgres password 'postgres-password';

생성한 사용자 정보를 조회합니다.
$ postgres=# \du

4.6. Database 생성
postgres=# create database sonar owner sonar;

4.7. Privileges 설정
postgres=# grant all privileges on database sonar to sonar;

생성한 Database를 조회합니다.
postgres=# \l

4.8. psql utility 종료
postgres=# \q

4.9. postgres 계정 로그아웃
$ exit

5. sonarqube 설정
위에서 생성한 PostgreSQL 사용자 정보와 Database 정보, sonarqube UI의 포트를 설정합니다.
$ vi ${LINDAREX_WORKSPACE}/sonarqube/conf/sonar.properties
----------------------------------------
sonar.jdbc.username=sonar
sonar.jdbc.password=sonar-password
sonar.jdbc.url=jdbc:postgresql://{MY-IP}/sonar
sonar.web.port=9000

# [Elasticsearch 스토리지 경로 구성]
sonar.path.data=/home/azureuser/workspace/sonarqubedata/data
sonar.path.temp=/home/azureuser/workspace/sonarqube/temp
----------------------------------------

5.1 OpenJDK(Java) 경로를 설정합니다.
$ vi ${LINDAREX_WORKSPACE}/sonarqube/conf/wrapper.conf
----------------------------------------
wrapper.java.command=/home/azureuser/jdk/jdk11.0.17/bin/java
----------------------------------------


6. Max map count 설정
$ sudo vi /etc/profile
----------------------------------------
sudo sysctl -w vm.max_map_count=262144
----------------------------------------
sonarqube를 Linux에 설치 시, 아래 사항이 요구됩니다.

vm.max_map_count :: 262144 이상
fs.file-max :: 65536 이상
file descriptors :: 65536 이상
threads :: 4096 이상
sonarqube 설치 시 필요 요구사항에 대한 자세한 정보는 https://docs.sonarqube.org/latest/requirements/requirements/를 확인해 주시기 바랍니다.



수정 내역 적용을 위해 아래 명령어를 입력합니다.
$ sudo source /etc/profile




7. 스크립트로 sonarqube 서비스(service) 관리
7.1. sonarqube service 시작
$ ${LINDAREX_WORKSPACE}/sonarqube/bin/linux-x86-64/sonar.sh start

7.2. sonarqube service 중지
$ ${LINDAREX_WORKSPACE}/sonarqube/bin/linux-x86-64/sonar.sh stop

7.3. sonarqube service 재시작
$ ${LINDAREX_WORKSPACE}/sonarqube/bin/linux-x86-64/sonar.sh restart

7.3. sonarqube service 상태 조회
$ ${LINDAREX_WORKSPACE}/sonarqube/bin/linux-x86-64/sonar.sh status

8. 웹브라우저로 sonarqube 접속
http://[MY-IP]:9000

```


![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/a958f3ea-d82f-4a87-9c89-6573523b37a0)


# [Gitlab 소스코드 분석]

## [환경]
 
* 프레임워크 / 빌드 도구: OpenJDK17 / gradle 7.6
* 서버 HostName(IP): vm-kube-dev-001(20.196.204.49)
* Infra: Azure VM
* OS: Ubuntu 20.04.6 LTS

## [SonarQube > Create new project]
![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/6e8a0e27-b42e-4853-8b0c-52d0732a102b)


## [Project key 생성]
![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/961c743b-9be2-4839-b94b-ea89cd00f712)


## [Provide a token 생성]
![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/a1c13620-58b1-4191-accf-5accc003026e)

## [설정 선택]
![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/3185d124-319a-42c2-93a0-5aba94cc1c5d)

## [gitlab 변수 설정]
![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/f6f52f39-13dc-44bb-b13a-5f6ad643d77b)


## [build.gradle 파일 수정]

```
plugins {
    id "org.sonarqube" version "2.7"
}

sonarqube {
    properties {
        property 'sonar.host.url', 'http://20.214.182.191/:9000'
        property 'sonar.projectKey', 'dongsonartest'
        property 'sonar.login', '109d53b783c4d09b8811ff3c9f30aec07045ace1'
    }
}

```

## [gitlab-ci.yml 파일]

```
stages:
  - sonar-test         

sonar-test:
  stage: sonar-test   
  before_script:
    - source /home/gitlab-runner/jdk/OpenJDK17.0.2.sh
    - source /home/gitlab-runner/gradle/Gradle-7.6.sh
  script:
    - echo [sonar-test]
    - gradle sonarqube -Dsonar.projectKey=$SONAR_PROJECT_NAME -Dsonar.host.url=$SONAR_HOST_URL -Dsonar.login=$SONAR_TOKEN --warning-mode all

  parallel:
    matrix:
      - RUNNER: Azurevm_k8s
  tags:
    - ${RUNNER}
  only:
    - main
    - dev
  when: manual  
```

![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/0af4d7be-a02d-4810-8a1c-ffbe8f1cefc9)

## [SonarQube 화면]

![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/54a1fd08-5c0b-4db1-9168-a6d6d62850b9)












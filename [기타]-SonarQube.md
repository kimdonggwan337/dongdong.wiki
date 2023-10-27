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

## [OpenJDK] 다운로드

```
### 해당 서버는 TEST용이므로 여러 OpenJDK Version을 사용할 수도 있어서 바이너리 파일로 설치 

$ pwd
/home/azureuser
$ mkdir jdk17.0.2
$ wget https://download.java.net/java/GA/jdk17.0.2/dfd4a8d0985749f896bed50d7138ee7f/8/GPL/openjdk-17.0.2_linux-x64_bin.tar.gz
$ tar xvf openjdk-17.0.2_linux-x64_bin.tar.gz
$ rm -rf openjdk-17.0.2_linux-x64_bin.tar.gz
$ vi OpenJDK17.sh
export JAVA_HOME=/home/azureuser/jdk17.0.2/jdk-17.0.2
export PATH=${JAVA_HOME}/bin:${PATH}
$ chmod +x OpenJDK17.sh
$ source OpenJDK17.sh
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










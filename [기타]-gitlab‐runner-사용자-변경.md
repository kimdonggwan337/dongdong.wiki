# 개요
* 이미 구축된 플랫폼 서비스 중 서버의 특정 유저로 바이너리 파일을 실행시키는 경우 gitlab-runner 구축 시 사용자 변경을 통해 user 사용자 변경해 주기
* 예: 기존 gitlab-runner > azureuser 사용자로 변경하는 방법

![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/f4c1e7fb-d839-45de-8695-f5833c68f72b)

```
sudo gitlab-runner stop
cd /etc/systemd/system
rm -rf gitlab-runner.service
sudo gitlab-runner install --user=azureuser --working-directory=/home/azureuser
sudo gitlab-runner start
systemctl status gitlab-runner 
```
![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/d712fd09-ebb5-49e4-abd9-17bd8109ed1a)

![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/dea64335-6a28-4e7a-843d-01b1f1372fa8)
* 변경 후 Gitlab CI/CD 파이프라인 Error 발생 
* 참조:https://docs.gitlab.com/runner/shells/index.html#shell-profile-loading

```
cd /home/azureuser
vi .bash_logout
### 아래 내용 주석 처리 
if [ "$SHLVL" = 1 ]; then
    [ -x /usr/bin/clear_console ] && /usr/bin/clear_console -q
fi
```

![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/c9e0151d-9ed2-4086-8814-578592630ae5)

* user 변경 완료



### Ubuntu 포트 변경
```
sudo vi /etc/ssh/sshd_config
port 포트번호
sudo systemctl restart ssh

```

### git 버전 업 
* 참조: https://git-scm.com/downloads
```
sudo apt-get remove git
sudo add-apt-repository ppa:git-core/ppa
sudo apt-get install -y git

```

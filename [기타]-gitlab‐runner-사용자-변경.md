# 개요
* 이미 구축된 플랫폼 서비스 중 서버의 특정 유저로 바이너리 파일을 실행시키는 경우 gitlab-runner 구축 시 사용자 변경을 통해 user 사용자 변경해 주기
* 예: 기존 gitlab-runner > azureuser 사용자로 변경하는 방법

```
sudo gitlab-runner stop
cd /etc/systemd/system
rm -rf gitlab-runner.service
sudo gitlab-runner install --user=azureuser --working-directory=/home/azureuser
sudo gitlab-runner start
systemctl status gitlab-runner 
### 아래 내용 확인
     CGroup: /system.slice/gitlab-runner.service
             └─47161 /usr/local/bin/gitlab-runner run --working-directory /home/azureuser --config /etc/gitlab-runner/config.toml --service gitlab-runner --user azureuser

cd /home/azureuser
vi .bash_logout
### 아래 내용 주석 처리 
if [ "$SHLVL" = 1 ]; then
    [ -x /usr/bin/clear_console ] && /usr/bin/clear_console -q
fi
```

![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/47b748ae-d51f-4dbb-9b62-683d4933b8c6)


* 참조:https://docs.gitlab.com/runner/shells/index.html#shell-profile-loading


### Ubuntu 포트 변경
```
sudo vi /etc/ssh/sshd_config
port 포트번호
sudo systemctl restart ssh

# [Azure VM 생성] 
* [참조 URL](https://learn.microsoft.com/ko-kr/azure/virtual-machines/linux/quick-create-portal?tabs=ubuntu)

# [Linux]
## [서버 환경] 
* Infra: Azure VM
* OS: Linux (ubuntu 20.04)
* 서버 HostName: vm-kube-dev-003
* Sku: Standard D2s v3(2개 vcpu, 8GiB 메모리)

# [Gitlab 설치] URL: https://docs.gitlab.com/runner/install/linux-repository.html
<pre><code class="console">
$ sudo curl -L --output /usr/local/bin/gitlab-runner https://gitlab-runner-downloads.s3.amazonaws.com/v16.3.0/binaries/gitlab-runner-linux-amd64
$ sudo chmod +x /usr/local/bin/gitlab-runner
$ sudo useradd --comment 'GitLab Runner' --create-home gitlab-runner --shell /bin/bash
$ sudo gitlab-runner install --user=gitlab-runner --working-directory=/home/gitlab-runner
$ sudo gitlab-runner start
$ sudo systemctl status gitlab-runner
</pre></code>
![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/3e3c92a0-19af-4a18-8af3-1fc5f418cabb)


# gitlab CI/CD 파이프라인 구성

![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/5965373b-c688-4b5f-9e2e-100f2312501c)
![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/d3f829a5-8476-49d5-9cdb-e6931ed684d1)

<pre><code class="console">
$ sudo gitlab-runner register  --url https://gitlab.com  --token glrt-V37UpbHH6K4kJkWm4s3D
Enter the GitLab instance URL (for example, https://gitlab.com/):
[https://gitlab.com]:
Enter a name for the runner. This is stored only in the local config.toml file:
[vm-kube-dev-001]:
Enter an executor: docker-windows, parallels, virtualbox, docker+machine, kubernetes, custom, docker, shell, ssh, docker-autoscaler, instance:
shell
Runner registered successfully. Feel free to start it, but if it's running already the config should be automatically reloaded!
Configuration (with the authentication token) was saved in "/etc/gitlab-runner/config.toml"
</pre></code>

## gitlab CI/CD 파이프라인 구성 확인
<pre><code class="console">
$ cat /etc/gitlab-runner/config.toml
concurrent = 1
check_interval = 0
shutdown_timeout = 0

[session_server]
  session_timeout = 1800

[[runners]]
  name = "Azurevm_k8s"
  url = "https://gitlab.com"
  id = 25636403
  token = "glrt-_49jr69yyhphRpQnxTf-"
  token_obtained_at = 2023-08-01T01:39:31Z
  token_expires_at = 0001-01-01T00:00:00Z
  executor = "shell"
  [runners.cache]
    MaxUploadedArchiveSize = 0
</pre></code>




# .gitlab-ci.yml 

![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/83059c78-69d7-4bf0-af25-a49576b8a7a2)
![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/404ea264-3953-4574-88e9-7521e2a27d3a)


## 아래 yml 파일은 Gitlab에서 제공해 주는 최초 Pipeline efitor 설정 시 작성된 파일 
<pre><code class="yaml">
stages:          # List of stages for jobs, and their order of execution
  - build
  - test
  - deploy

build-job:       # This job runs in the build stage, which runs first.
  stage: build
  script:
    - echo "Compiling the code..."
    - echo "Compile complete."
  tags:
    - Azurevm_k8s

unit-test-job:   # This job runs in the test stage.
  stage: test    # It only starts when the job in the build stage completes successfully.
  script:
    - echo "Running unit tests... This will take about 60 seconds."
    - sleep 60
    - echo "Code coverage is 90%"
  tags:
    - Azurevm_k8s

lint-test-job:   # This job also runs in the test stage.
  stage: test    # It can run at the same time as unit-test-job (in parallel).
  script:
    - echo "Linting code... This will take about 10 seconds."
    - sleep 10
    - echo "No lint issues found."
  tags:
    - Azurevm_k8s

deploy-job:      # This job runs in the deploy stage.
  stage: deploy  # It only runs when *both* jobs in the test stage complete successfully.
  environment: production
  script:
    - echo "Deploying application..."
    - echo "Application successfully deployed."
  tags:
    - Azurevm_k8s
</pre></code>

## CI/CD 파이프라인 성공 시 아래 경로에 Gitlab Repository 파일 업로드

<pre><code class="console">
azureuser@vm-kube-dev-001:/home/gitlab-runner/builds/_49jr69yy/0/dong2151731/azurevm_k8s$ pwd
/home/gitlab-runner/builds/_49jr69yy/0/dong2151731/azurevm_k8s
azureuser@vm-kube-dev-001:/home/gitlab-runner/builds/_49jr69yy/0/dong2151731/azurevm_k8s$ ls -al
total 24
drwxrwxr-x 3 gitlab-runner gitlab-runner 4096 Aug  1 01:57 .
drwxrwxr-x 4 gitlab-runner gitlab-runner 4096 Aug  1 01:57 ..
drwxrwxr-x 5 gitlab-runner gitlab-runner 4096 Aug  1 01:57 .git
-rw-rw-r-- 1 gitlab-runner gitlab-runner 1165 Aug  1 01:57 .gitlab-ci.yml
-rw-rw-r-- 1 gitlab-runner gitlab-runner 6182 Aug  1 01:57 README.md
</pre></code>


# Windows
## [서버 환경]

* Infra: Azure VM
* OS: Windows Server 2019 Datacenter
* 서버 HostName: vm-CICD-windows-dev-001
* Sku: Standard D2s v3(2개 vcpu, 8GiB 메모리)

## [Powershell] Git Download

```

PS C:\Program Files>Invoke-WebRequest -Uri "https://github.com/git-for-windows/git/releases/download/v2.41.0.windows.3/Git-2.41.0.3-64-bit.exe" -OutFile ".\Git-2.41.0.3-64-bit.exe"
PS C:\Program Files>.\Git-2.41.0.3-64-bit.exe install
```

### [Git PATH 등록]

```

PS C:\Program Files>$gitPath = "C:\Program Files\Git\cmd"
$envPath = [System.Environment]::GetEnvironmentVariable("Path", "Machine")
if (-not $envPath.Contains($gitPath)) {
  $newPath = $envPath + ";" + $gitPath
  [System.Environment]::SetEnvironmentVariable("Path", $newPath, "Machine")
}
PS C:\Program Files>setx /M PATH "$env:path;C:\Program Files\Git\cmd"
PS C:\Program Files> git --version
git version 2.41.0.windows.3
```

## [Gitlab-runner Registration]

```
PS C:\Users\gitlab-runner>Invoke-WebRequest -Uri "https://gitlab-runner-downloads.s3.amazonaws.com/latest/binaries/gitlab-runner-windows-amd64.exe" -OutFile ".\gitlab-runner-windows-amd64.exe"
PS C:\Users\gitlab-runner>./gitlab-runner.exe install 
PS C:\Users\gitlab-runner>./gitlab-runner.exe start
```

## [config.toml > shell = "powershell"로 바꾸기]
```plaintext
PS C:\Users\gitlab-runner> cat .\config.toml
concurrent = 1
check_interval = 0
shutdown_timeout = 0

[session_server]
  session_timeout = 1800

[[runners]]
  name = "Azure windows"
  url = "https://gitlab.com"
  id = 25803095
  token = "glrt-hxaoDeNq8mD5w9A9xHJE"
  token_obtained_at = 2023-08-08T07:04:37Z
  token_expires_at = 0001-01-01T00:00:00Z
  executor = "shell"
  shell = "powershell"
  [runners.cache]
    MaxUploadedArchiveSize = 0
```


## [gitlab-ci.yml]

```

stages:         
  - build

build:     
  stage: build
  script:
    - Remove-Item "C:\Users\gitlab-runner\SelfStore*.zip" 
    - $build_number = (Get-Date -Format "yyyyMMdd")
    - Start-Sleep -Seconds 10
    - Compress-Archive -LiteralPath "C:\Users\gitlab-runner\builds\hxaoDeNq8\0\dong2151731\azurevm_k8s" -DestinationPath ("C:\Users\gitlab-runner\SelfStore-Web-" + $CI_COMMIT_BRANCH + "-" + $build_number + "-" + $CI_PIPELINE_ID + "-" + $CI_COMMIT_SHORT_SHA + ".zip") -Force
  parallel:
    matrix:
      - RUNNER: selfstore-web
  tags:
    - ${RUNNER}
  only:
    - master
  when: manual
```


![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/d11735c9-81a3-4b08-ad15-6053062294ea)


 

![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/8c12501d-6758-4107-b93a-540ec44d8a01)




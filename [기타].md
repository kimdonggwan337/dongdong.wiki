### \[1. 참조\]

* Infra: Azure VM
* OS: Windows Server 2019 Datacenter
* 서버 HostName: vm-CICD-windows-dev-001
* Sku: Standard D2s v3(2개 vcpu, 8GiB 메모리)

### \[Powershell\] Git Download

```plaintext

PS C:\Program Files>Invoke-WebRequest -Uri "https://github.com/git-for-windows/git/releases/download/v2.41.0.windows.3/Git-2.41.0.3-64-bit.exe" -OutFile ".\Git-2.41.0.3-64-bit.exe"
PS C:\Program Files>.\Git-2.41.0.3-64-bit.exe install
```

### \[Powershell\] Git PATH 등록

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

### \[Powershell\] Gitlab-runner Registration

```plaintext
PS C:\Users\gitlab-runner>Invoke-WebRequest -Uri "https://gitlab-runner-downloads.s3.amazonaws.com/latest/binaries/gitlab-runner-windows-amd64.exe" -OutFile ".\gitlab-runner-windows-amd64.exe"
PS C:\Users\gitlab-runner>./gitlab-runner.exe install 
PS C:\Users\gitlab-runner>./gitlab-runner.exe start
```

### [Powershell] config.toml > shell = "powershell"로 바꾸기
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


### \[2. 참조\] gitlab-ci.yml

```plaintext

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
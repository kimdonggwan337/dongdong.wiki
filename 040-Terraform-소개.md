# [개요]

* 테라폼(Terraform)은 하시코프(Hashicorp)에서 오픈소스로 개발중인 클라우드 인프라스트럭처 자동화 를 지향하는 코드로서의 인프라스트럭처(IaC)도구입니다. 쉽게 말해, 코드를 통해 인프라 서버를 구축/운영 할 수 있게 해주는 오픈 소스 소프트웨어

# [환경]
* OS: "Ubuntu 20.04.6 LTS"
* Infra: "Azure Cloud"
* 서버 Hostname: "vm-kuber-master-001(20.214.182.191)"

# [다운로드 Linux]

* 참조 URL:(https://www.terraform.io/) 

## [패키지 install]

```
$ wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
$ echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
$ sudo apt update && sudo apt install terraform
```

## [바이너리 install]

```
$ pwd
/home/azureuser
$ mkdir terraform
$ cd terraform
$ wget https://releases.hashicorp.com/terraform/1.6.2/terraform_1.6.2_linux_amd64.zip
$ unzip terraform_1.6.2_linux_amd64.zip
$ vi ~/.bash_profile
export PATH=$PATH:/home/azureuser/terraform
$ source ~/.bash_profile
$ terraform version
Terraform v1.6.2
on linux_amd64
```

# [다운로드 windows]
![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/eef2554d-317e-4409-8dcf-008c4c5c9a2d)


## [환경 설정]
![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/4f7e8194-89e1-42c2-8b1a-77e8271fac41)



# [IDE 구성]
* workspace 디렉토리 생성 > VS Code 실행 > 확장 > HashiCorp HCL 설치
![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/c3fe8c66-fbc9-40a1-ac18-6c327d729e96)


# [기본 사용법]

## [terraform init]
* 자동화 구성을 위한 파이프라인 설계 시 테라폼을 실행하는 시점에 필수적으로 요청되는 명령
* 자바의 pom.xml, Node.js처럼 구성에서 필요한 의존성 정의를 읽고, 최초 실행 시 실행에 필요한 아티팩트나 라이브러리를 다운로드하고 준비시키는 역할

## [terraform plan] 
* 인프라스트럭처 코드를 실행하기 전에 실행 계획을 생성하는 역할
* plan 명령은 변경 사항을 실제로 적용하지는 않으므로, 적용 전에 예상한 구성이 맞는지 검토하는 데 주로 이용
  * 테라폼 실행 이전의 상태와 비교해 현재 상태가 최신화되었는지 확인
  * 적용하고자 하는 구성을 현재 상태와 비교하고 변경점을 확인한다.
  * 구성이 적용되는 경우 대상이 테라폼 구성에 어떻게 반영되는지 확인한다.

## [terraform validate]
* 디렉터리에 있는 테라폼 구성 파일의 유효성 확인

## [terraform apply]
* 코드 적용

## [terraform plan -out={파일명}]
* 파일명으로 생성 > terraform apply {파일명} 으로 적용가능 
* 스크립트 파일이라고 생각하자 예: terraform plan -destroy -out=tfdestroy  로 파일 만들고 terraform apply tfdestroy  하면 모든 객체 삭제됨.


## [terraform 자동완성]
```
$ terraform -install-autocomplete
$ source ~/.bashrc
```


# main.tf 파일 추가
```
resource "local_file" "abc" {
  content  = "abc!"
  filename = "${path.module}/abc.txt"

}



## terraform plan전 terraform init을 실행하라고 안내한다.(초기화)
$ terraform plan
│ Error: Inconsistent dependency lock file
│ 
│ The following dependency selections recorded in the lock file are inconsistent with the current configuration:
│   - provider registry.terraform.io/hashicorp/local: required by this configuration but no version is selected 
│ 
│ To make the initial dependency selections that will initialize the dependency lock file, run:
│   terraform init

$ terraform init
--------------------생략--------------------
Terraform has been successfully initialized!
--------------------------------------------

$ terraform validate
$ terraform plan
$ terraform apply

```
![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/4d70c4ed-2b4e-4295-a13c-f0f17cc6c567)

# def 파일 추가
```
resource "local_file" "abc" {
  content  = "abc!"
  filename = "${path.module}/abc.txt"

}

resource "local_file" "def" {
  content = "def!"
  filename = "${path.module}/def.txt"
  
}
$ terraform apply
```
![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/170486ce-4a6d-428b-8eda-da41ffaebe60)

# [모든 개체 제거]

```
$ terraform destroy
```

# [terraform fmt]
* format or reformat의 줄임 표시로 terraform fmt 명령어로 커맨드 수행
* 테라폼 구성 파일을 표준 형식과 표준 스타일로 적용하는 데 사용(코드 협업 과정에서 작업자별로 코드 작성에 쓰인 정렬, 빈칸, 내려쓰기 등의 규칙이 다른 경우에 유용)

![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/0ade7f88-8f5b-4462-bab1-d379164e87bc)


# [terraform resource]
```
resource "local_file" "abc" {
  content  = "abc!"
  filename = "${path.module}/abc.txt"

}

resource "local_file" "def" {
  content  = local_file.abc.content     # abc 파일 내용을 def에 삽입
  filename = "${path.module}/def.txt"

}
$ terraform apply
```
![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/0235ed28-86de-44a2-8730-9bcddd57e10d)







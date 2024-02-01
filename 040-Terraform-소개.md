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


### terraform docker images

```
$ mkdir /home/azureuser/terraform/learn-terraform-docker-container
$ cd /home/azureuser/terraform/learn-terraform-docker-container
$ vi main.tf
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0.1"
    }
  }
}

provider "docker" {}

resource "docker_image" "nginx" {
  name         = "nginx"
  keep_locally = false
}

resource "docker_container" "nginx" {
  image = docker_image.nginx.image_id
  name  = "tutorial"

  ports {
    internal = 80
    external = 8000
  }
}

$ terraform init  ### 테라폼 프로젝트를 초기화하는 명령어, 테라폼이 필요한 리소스를 관리하기 위한 설정 파일들을 읽고, 플러그인들을 다운로드하여 프로젝트를 사용할 수 있는 상태로 만듬.
$ terraform apply 
$ docker ps
CONTAINER ID   IMAGE          COMMAND                  CREATED          STATUS         PORTS                  NAMES
cb382331479f   a8758716bb6a   "/docker-entrypoint.…"   10 seconds ago   Up 9 seconds   0.0.0.0:8000->80/tcp   tutorial

![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/bf40288a-0732-4dc2-8a06-ebcc2fbe1724)


```
![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/bf40288a-0732-4dc2-8a06-ebcc2fbe1724)

```
$ terraform destroy ### Terraform을 사용하여 생성한 인프라 리소스를 삭제하는 명령어, 테라폼은 설정 파일에 정의된 모든 리소스를 식별하고, 해당 리소스를 삭제하여 클라우드 인프라를 정리.
```

### terraform Azure 연동

* Azure SP 생성: https://learn.microsoft.com/en-us/cli/azure/azure-cli-sp-tutorial-1?tabs=bash 
* Azure CLI Install: https://learn.microsoft.com/ko-kr/cli/azure/install-azure-cli


```
$ az login ### 화면에 보이는 URL  접속 토큰 코드 입력 후 확인
$ az account set --subscription "subscription-id" ### 사용하는 구독 로그인
$ az ad sp create-for-rbac --role="Contributor" --scopes="/subscriptions/<SUBSCRIPTION_ID>"

Creating 'Contributor' role assignment under scope '/subscriptions/subscription-id'
The output includes credentials that you must protect. Be sure that you do not include these credentials in your code or check the credentials into your source control. For more information, see https://aka.ms/azadsp-cli
{
  "appId": "xxxxxx-xxx-xxxx-xxxx-xxxxxxxxxx",
  "displayName": "azure-cli-2022-xxxx",
  "password": "xxxxxx~xxxxxx~xxxxx",ㅂ
  "tenant": "xxxxx-xxxx-xxxxx-xxxx-xxxxx"
}

$ vi azuresp.sh ### 환경 변수 선언
export ARM_CLIENT_ID="<APPID_VALUE>"
export ARM_CLIENT_SECRET="<PASSWORD_VALUE>"
export ARM_SUBSCRIPTION_ID="<SUBSCRIPTION_ID>"
export ARM_TENANT_ID="<TENANT_VALUE>"

$ vi main.tf
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.0.2"
    }
  }

  required_version = ">= 1.1.0"
}

provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "rg" {
  name     = "rg-serviceSREdong-cicd-dev-001"
  location = "Korea Central"
}

$ terraform init
$ terraform fmt       ### 포멧
$ terraform validate  ### 검증
$ terraform apply
--------------ERROR-------------------- ### 변수 설정의  SP가 구독에 권한이 없어서 발생한 오류, 구독에 엑세스 권한 부여 (기여자)
│ Error: Unable to list provider registration status, it is possible that this is due to invalid credentials or the service principal does not have permission to use the Resource Manager API, Azure error: resources.ProvidersClient#List: Failure responding to request: StatusCode=403 -- Original Error: autorest/azure: Service returned an error. Status=403 Code="AuthorizationFailed" Message="The client 'fa4f87cd-b14e-4094-826b-07973224da43' with object id 'fa4f87cd-b14e-4094-826b-07973224da43' does not have authorization to perform action 'Microsoft.Resources/subscriptions/providers/read' over scope '/subscriptions/14c433b3-e0c0-43ad-ac68-b01d74dbf8f2' or the scope is invalid. If access was recently granted, please refresh your credentials."
│
│   with provider["registry.terraform.io/hashicorp/azurerm"],
│   on main.tf line 12, in provider "azurerm":
│   12: provider "azurerm" {
---------------------------------------
$ terraform apply
│ Error: A resource with the ID "/subscriptions/14c433b3-e0c0-43ad-ac68-b01d74dbf8f2/resourceGroups/rg-serviceSREdong-cicd-dev-001" already exists - to be managed via Terraform this resource needs to be imported into the State. Please see the resource documentation for "azurerm_resource_group" for more information.
│
│   with azurerm_resource_group.rg,
│   on main.tf line 16, in resource "azurerm_resource_group" "rg":
│   16: resource "azurerm_resource_group" "rg" {
### rg-serviceSREdong-cicd-dev-001 이미 존재하여 새로 생성 불가한 Error

$ terraform import azurerm_resource_group.rg /subscriptions/14c433b3-e0c0-43ad-ac68-b01d74dbf8f2/resourceGroups/rg-serviceSREdong-cicd-dev-001
### terraform impor 리소스를 가져온 후에는 Terraform으로 해당 리소스를 관리할 수 있습니다.

$ terraform apply

azurerm_resource_group.rg: Refreshing state... [id=/subscriptions/14c433b3-e0c0-43ad-ac68-b01d74dbf8f2/resourceGroups/rg-serviceSREdong-cicd-dev-001]

No changes. Your infrastructure matches the configuration.

Terraform has compared your real infrastructure against your configuration and found no differences, so no changes are needed.

Apply complete! Resources: 0 added, 0 changed, 0 destroyed.

```

```

# main.tf 아래 가상 네트워크 생성 추가
resource "azurerm_virtual_network"  "vnet"  { 
  name                 =  "myTFVnet" 
  address_space        =  [ "10.0.0.0/16" ] 
  location             =  "westus2" 
  resource_group_name  = azurerm_resource_group.rg.name }

$ terraform apply

```
![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/894decc3-1393-4363-92c7-2f04116a114a)



### 기존 리소스 수정 (태그 추가)
```
$ vi main.tf
resource "azurerm_resource_group" "rg" {
  name     = "myTFResourceGroup"
  location = "westus2"

  tags = {
    Environment = "Terraform Getting Started"
    Team = "DevOps"
  }
}
```
* 서버 적용
![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/6ca754e4-3090-42c1-8e15-efeb20eed5c6)

* Azure Portal
![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/204b6dd7-2ac3-43fa-9014-693908591a7b)


### 변수 정의 (variables.tf)
```
$ vi variables.tf
variable "resource_group_name" { 
  default  =  "dongrg-New-resource-group1" 
}
```

### 변수로 리소스그룹 업데이트(main.tf)
```
resource "azurerm_resource_group" "rg" {
  name     = var.resource_group_name
  location = "Korea Central"

  tags = {
    Environment = "Terraform Getting Started"
    Team        = "DevOps"
  }
}
$ terraform apply ### 구성 적용
```

### resource group name 수정
#### 기존 rg-serviceSRE.... 리소스 그룹은 엮여있는 리소스가 많아 TEST하기에 적합하지 않아서 dongrg-resource-group1으로 다시 생성, 위 변수 적용 후 apply 실행
![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/d416d90e-cd3f-4a4c-992b-6cfbfa8ef612)

### terraform cloud 마이크레이션
* 가입: https://developer.hashicorp.com/terraform/tutorials/cloud-get-started/cloud-sign-up
* 토큰 발행: https://developer.hashicorp.com/terraform/tutorials/cloud-get-started/cloud-login
```
$ vi main.tf
terraform {
  required_version = ">= 1.1.0"
  required_providers {
    azurerm = {
      source = "hashicorp/azurerm"
      version = "~> 3.0.2"
    }
  }
  cloud {                                           ### 추가
    organization = "<ORG_NAME>"
    workspaces {
      name = "learn-terraform-azure"
    }
  }                                                 ###
}

provider "azurerm" {
  features {}
}
$ terraform login
yes > ESC > file > exit >  토큰값 입력
```
![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/66c9d1f7-cac4-477e-ae98-bebd007609ee)

### Azure SP 변수 추가
![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/9e1a0d1f-8192-4ee3-af0e-8e4fce410702)

```
$ az login
$ az account set --subscriptiom "subscription ID"
$ terraform apply
```
![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/2f6dac45-09ac-4c1e-85b6-2d61ca193792)








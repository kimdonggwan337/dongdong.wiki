# [개요]

* 테라폼(Terraform)은 하시코프(Hashicorp)에서 오픈소스로 개발중인 클라우드 인프라스트럭처 자동화 를 지향하는 코드로서의 인프라스트럭처(IaC)도구입니다. 쉽게 말해, 코드를 통해 인프라 서버를 구축/운영 할 수 있게 해주는 오픈 소스 소프트웨어

# [환경]
* OS: "Ubuntu 20.04.6 LTS"
* Infra: "Azure Cloud"
* 서버 Hostname: "vm-dongterraform-001(20.200.213.61)"

# [Terraform install]

* 참조 URL:(https://developer.hashicorp.com/terraform/tutorials/aws-get-started/install-cli) 


# [다운로드 windows]
![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/eef2554d-317e-4409-8dcf-008c4c5c9a2d)


## [환경 설정]
![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/4f7e8194-89e1-42c2-8b1a-77e8271fac41)



# [IDE 구성]
* workspace 디렉토리 생성 > VS Code 실행 > 확장 > HashiCorp HCL 설치
![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/c3fe8c66-fbc9-40a1-ac18-6c327d729e96)


# [기본 사용법(terraform 튜토리얼]

* https://developer.hashicorp.com/terraform/tutorials

# [자주 사용하는 명령어]

## [terraform init]
* 자동화 구성을 위한 파이프라인 설계 시 테라폼을 실행하는 시점에 필수적으로 요청되는 명령
* 자바의 pom.xml, Node.js처럼 구성에서 필요한 의존성 정의를 읽고, 최초 실행 시 실행에 필요한 아티팩트나 라이브러리를 다운로드하고 준비시키는 역할
  * resource "<리소스 유형>" 리소스 유형 프로바이드 설치 시 필요, 예 도커 리소스 유형 추가 apply > 실행확인 > local_file 리소스 유형 추가 > apply > 실패 > init -upgrade 실행 > apply > 정상 작동 

## [terraform plan] 
* 인프라스트럭처 코드를 실행하기 전에 실행 계획을 생성하는 역할
* plan 명령은 변경 사항을 실제로 적용하지는 않으므로, 적용 전에 예상한 구성이 맞는지 검토하는 데 주로 이용

## [terraform validate]
* 디렉터리에 있는 테라폼 구성 파일의 유효성 확인

## [terraform apply]
* 코드 적용
* 개인적인 terraform 실행 순서 init > plan > apply

## [terraform destroy]
* 모든 개체 제거
  * 특정 프로바이드 제거는 main.tf 파일에서 코드 삭제 > terraform apply > 특정 개체 제거 완료

## [terraform fmt]
* format or reformat의 줄임 표시로 terraform fmt 명령어로 커맨드 수행, **main.tf 파일 정렬 기능**

## [terraform 자동완성]
```
$ terraform -install-autocomplete
$ source ~/.bashrc
```



# AWS terraform
* VPC > 서브넷 > 보안 그룹 > 키 페어 > EC2 생성


```
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 4.16"
    }
  }

  required_version = ">= 1.2.0"
}

# Terraform AWS Provider 설정
provider "aws" {
  region = "ap-northeast-2" # 원하는 리전으로 변경하세요
}

# VPC 리소스 정의
resource "aws_vpc" "vpc-dong-dev-001" {
  cidr_block       = "10.160.0.0/16" # 원하는 CIDR 블록으로 변경하세요
  instance_tenancy = "default"

  tags = {
    Name = "vpc-kdg-dev-001" # VPC 이름을 원하는 대로 변경하세요
  }
}

# 서브넷 리소스 정의
resource "aws_subnet" "subnet-dong-dev-001" {
  vpc_id                  = aws_vpc.vpc-dong-dev-001.id
  cidr_block              = "10.160.0.0/24" # 원하는 CIDR 블록으로 변경하세요
  map_public_ip_on_launch = true

  tags = {
    Name = "subnet-kdg-dev-001" # 서브넷 이름을 원하는 대로 변경하세요
  }
}

resource "aws_security_group" "security-dong-dev-001" {
  # 보안 그룹 설명
  description = "Security group required before creating EC"

  # VPC ID
  vpc_id = aws_vpc.vpc-dong-dev-001.id

  # 인바운드 80 port 모두 허용
  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  # 인바운드 22 port 모두 허용
  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  # 인바운드 443 port 모두 허용
  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  # 아웃바운드 모두 허용
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "security-kdg-dev-001" # 보안그룹 이름
  }

}

resource "aws_key_pair" "key-dong-dev-001" {

  key_name = "key-kdg-dev-001"
  # 공개 키의 경로 지정
  public_key = file("~/.ssh/id_rsa.pub")

}

resource "aws_instance" "EC2-dong-dev-001" {
  ami           = "ami-09eb4311cbaecf89d"
  instance_type = "t2.micro"

  subnet_id                   = aws_subnet.subnet-dong-dev-001.id
  key_name                    = aws_key_pair.key-dong-dev-001.key_name
  associate_public_ip_address = true # 자동 공용 IP 할당
  vpc_security_group_ids      = [aws_security_group.security-dong-dev-001.id]


  tags = {
    Name = "EC2-kdg-dev-001"
  }
}


```



# terraform docker images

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

$ terraform init  
$ terraform fmt
$ terraform plan
$ terraform apply 
$ docker ps
CONTAINER ID   IMAGE          COMMAND                  CREATED          STATUS         PORTS                  NAMES
cb382331479f   a8758716bb6a   "/docker-entrypoint.…"   10 seconds ago   Up 9 seconds   0.0.0.0:8000->80/tcp   tutorial
$ terraform destroy
```
![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/bf40288a-0732-4dc2-8a06-ebcc2fbe1724)

# terraform Azure 연동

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
$ terraform fmt       
$ terraform plan  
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








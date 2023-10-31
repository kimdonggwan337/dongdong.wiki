# [개요]

* 테라폼(Terraform)은 하시코프(Hashicorp)에서 오픈소스로 개발중인 클라우드 인프라스트럭처 자동화 를 지향하는 코드로서의 인프라스트럭처(IaC)도구입니다. 쉽게 말해, 코드를 통해 인프라 서버를 구축/운영 할 수 있게 해주는 오픈 소스 소프트웨어

# [환경]
* OS: "Ubuntu 20.04.6 LTS"
* Infra: "Azure Cloud"
* 서버 Hostname: "vm-kuber-master-001(20.214.182.191)"

# [다운로드]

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





# [Azure Active Directory Service Principal 생성]

* portal.azure.com > Azure Active Driectory

![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/ea01a641-72dd-4df1-a27d-285f12d93134)


* 앱 등록 > 새 등록

![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/3e88578f-9f5f-41dc-8f7e-b2f1911ded74)


* 새 등록

![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/9c87375c-23d4-46ac-a3b7-2b162cf4bb74)


# [애플리케이션 등록]
* 이름: 사용할 이름 예) CICDDEV01, 지원되는 계정 유형: 이 조직 디렉터리의 계정만

![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/806d9370-abf7-4279-b1c1-ff1140ae50fd)

* 인증서 및 암호 > 새 클라이언트 암호(클라이언트 비밀)

![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/894b8d85-6ffb-42fb-97dc-c6bb64635fda)

* 설명: 간략한 설명 기입, 만료 시간: 최대 24개월, **만료 후 키 교체 필요**

![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/334c58c9-a44c-4c05-8f15-7287d6b50fe8)

* 추가 버튼 클릭 시 key 값 표출 **키 생성 후 key값은 1회만 노출되므로 반드시 저장**

![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/ed7d2a77-8de9-4624-91d8-7699611de767)

* 개요 > 클라이언트 IP, Tenat IP 표출

![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/bf4df665-6f85-4457-be0b-53d63fb9e9bd)


# [Service Principal] 
*    <key>2yj8Q~HWODySJkFP4S8CSpGvXMzlb8IRolFaTdoC</key>    #key 값
*    <client>4873776d-3bd4-4353-a71f-0a307deacefc</client>  # Client IP
*    <tenant>e6252c9e-7b9f-488c-81fc-d414459b75d9</tenant>  # 테넌트IP

# [예) maven pom.xml]

![image](https://github.com/kimdonggwan337/dongdong/assets/76460594/1578c97d-7ff9-4c8e-8464-738ccc6f574f)


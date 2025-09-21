```
import os
import logging
import logging.config
import logging.handlers
from datetime import datetime
import requests
import json
import time
import telnetlib
from configparser import ConfigParser
import subprocess

# 변수 정의
pyPath = os.path.dirname(os.path.abspath(__file__))
if not os.path.exists(f"{pyPath}/logs"):
    os.makedirs(f"{pyPath}/logs")

confFile = f"{pyPath}/config/conf.ini"
config = ConfigParser()
config.read(confFile)

patch_path = config['conf']['patch_path']
kubespray_path = config['conf']['kubespray_path']
nas = config['conf']['nas']
ns_webapps = config['conf']['ns_webapps']
ns_auth = config['conf']['ns_auth']
ns_nginx = config['conf']['ns_nginx']
ns_mail = config['conf']['ns_mail']
ns_daemon = config['conf']['ns_daemon']
ns_jitsi = config['conf']['ns_jitsi']
git_repository = config['conf']['git_repository']
namespaceSuffix = config['conf']['namespaceSuffix']
serviceSuffix = config['conf']['serviceSuffix']
argo_cd_yn = config['conf']['argo_cd_yn']
retryCnt=5



# 업데이트에 필요한 파일 이름 정의
ansible_playbook_file = f"{patch_path}/update/playbook.yaml"
ansible_inventory_file = f"{kubespray_path}/inventory/sample/inventory.ini"

namespace = f"{ns_auth} {ns_daemon} {ns_mail} {ns_nginx} {ns_webapps}"
namespace = namespace.split()


# Log

logger = logging.getLogger(__name__)
logger.setLevel(logging.INFO)

formatter = logging.Formatter("%(asctime)s - %(levelname)s - %(message)s",
                              "%Y-%m-%d %H:%M:%S")

stream_hander = logging.StreamHandler()
stream_hander.setFormatter(formatter)

if (logger.hasHandlers()):
    logger.handlers.clear()
logger.addHandler(stream_hander)

file_handler = logging.handlers.TimedRotatingFileHandler(
    filename=f"{pyPath}/logs/update.log", when='midnight', interval=1,  encoding='utf-8', backupCount=30
)

file_handler.setFormatter(formatter)
logger.addHandler(file_handler)


# 함수
def check_variable():
    logger.info("필수 디렉터리 Check")
    if os.path.isdir(kubespray_path) == False:
        logger.error("kubespray 프로젝트가 존재하지 않습니다")
        return_to_gw("F", "")
        exit(0)
    elif os.path.isdir(nas) == False:
        logger.error("nas 폴더가 존재하지 않습니다")
        return_to_gw("F", "")
        exit(0)
    elif os.path.isdir(patch_path) == False:
        logger.error("patch 프로젝트가 존재하지 않습니다")
        return_to_gw("F", "")
        exit(0)
    logger.info("필수 디렉터리 Check 완료")

def check_communication_status_with_kdocker():
    try:
        logger.info(f"{git_repository} 와 80, 443, 5050 포트 통신 상태 체크")
        telnetlib.Telnet(git_repository, port=80, timeout=5)
        telnetlib.Telnet(git_repository, port=443, timeout=5)
        telnetlib.Telnet(git_repository, port=5050, timeout=5)
        logger.info(f"{git_repository} 와 80, 443, 5050 포트 통신 성공")
    except Exception as e:
        return_to_gw("F", "")
        logger.error(e)
        exit(0)

def git_work(status,static_file_path):
    try:
        logger.info(f"git {status} try")
        subprocess.run(['git', status], cwd=static_file_path, check=True, stdout=subprocess.PIPE, stderr=subprocess.PIPE, universal_newlines=True)
        return True;
    except subprocess.CalledProcessError as e:
        logger.info(e.stderr)
        logger.info(e.returncode)
        return False;

def update_static_file():
    try:
        try:
            duzon_yn = config['conf']['duzon_yn']
            static_file_path = "/home/install/duzon"
            group_seq = "duzon"
        except:
            # GET NEOS DB
            neos_db = os.popen("kubectl exec -it -n redis redis-node-0 -c redis -- redis-cli -p 16384 -a 1234 -n 2 hget manage_local.group.seq DB_NEOS | grep neos | cut -d'\"' -f2").read().split("\n")[0]
            logger.info(f"neos_db : {neos_db}")
            neos_pw = os.popen("kubectl describe cm boot-cm -n webapps |grep -i neos -A 5 |grep password | cut -d ':' -f2 | sed 's/ //g'").read().split("\n")[0]

            noesdb_pod = os.popen(f"kubectl get pod -n mariadb -o wide |grep -i 'neos' | egrep -i 'Running|2/2' | grep -v NAME |" + "awk '{print $1}' | head -1").read().split("\n")[0]
            logger.info(f"neosdb_pod : {noesdb_pod}")
            group_seq = os.popen(f"kubectl exec -it -n mariadb {noesdb_pod} -c mariadb -- mysql -uneos -p{neos_pw} -se 'select group_seq from {neos_db}.t_co_group;' | tail -1").read().split("\n")[0]

            logger.info(f"group_seq : {group_seq}")
            static_file_path = f"/home/install/{group_seq}"


        logger.info(f"static_file_path : {static_file_path}")

        before_tag = os.popen("kubectl get deployment -n webapps gw -o jsonpath='{.spec.template.spec.containers[0].image}'").read().split(":")[2]
        jitsi_image = os.popen("kubectl get deployment -n jitsi-meet jitsi-jitsi-meet-web -o jsonpath='{.spec.template.spec.containers[0].image}'").read().split(":")[2]

        patch = getPatchVersion()
        after_tag = patch[0]

        logger.info(f"before_tag : {before_tag}, after_tag : {after_tag}")

        if group_seq != "duzon" and group_seq != "bumin":
            os.system(f"cd {static_file_path}")
            cnt=0
            status=False
            while cnt < retryCnt:
                status=git_work("pull",static_file_path)
                if status:
                    break
                cnt += 1
                logger.info(f"git pull {status}")
                time.sleep(5)

            if not status:
                logger.error("git pull 실패")
                send_update_status("F", "")
                exit(0)

        webapps_deploy_list = os.popen("find " + static_file_path + "/webapps/deploy/ -type f -name '*.yml' ! -name '*-cust*' ").read().split("\n")

        for i in range(0, len(webapps_deploy_list)-1):
            os.system(f"sed -i 's/{before_tag}/{after_tag}/g' {webapps_deploy_list[i]}")

        # auth, daemo
        os.system(f"sed -i 's/{before_tag}/{after_tag}/g' {static_file_path}/auth/deploy/*ml")
        os.system(f"sed -i 's/{before_tag}/{after_tag}/g' {static_file_path}/daemon/deploy/*ml")
        os.system(f"sed -i 's/{before_tag}/{after_tag}/g' {static_file_path}/mail/deploy/*ml")
        os.system(f"sed -i 's/{before_tag}/{after_tag}/g' {static_file_path}/nginx/deploy/*ml")
        os.system(f"sed -i 's/{before_tag}/{after_tag}/g' {static_file_path}/nginx/deploy/*ml")

        # jitsi
        if jitsi_image == "lastest":
            os.system(f"sed -i 's/lastest/{after_tag}/g' {static_file_path}/jitsi/native-values.yaml")
        else:
            os.system(f"sed -i 's/{before_tag}/{after_tag}/g' {static_file_path}/jitsi/native-values.yaml")

        logger.info("Static 파일 변경 완료")

        if group_seq != "duzon" and group_seq != "bumin":
            os.system(
                f"cd {static_file_path} && git add --all && git commit -m 'Rugular Update.. Update Version : {after_tag}'")

            cnt=0
            status=False
            while cnt < retryCnt:
                status=git_work("push",static_file_path)
                if status:
                    break
                cnt += 1
                logger.info(f"git push {status}")
                time.sleep(5)
            if not status:
                logger.error("git push 실패")
                send_update_status("F", "")
                exit(0)

        logger.info("Git Commit & Push 완료")

        if group_seq == "duzon" or group_seq == "bumin":
            logger.info(f"Group seq : {group_seq}. Static 파일 반영")
            module=["webapps", "mail", "daemon", "nginx", "auth"]
            for mo in module:
                response = os.popen(f"kubectl apply -f  {static_file_path}/{mo}/deploy").read().split("\n")
                for res in response:
                    logger.info(res)


    except Exception as e:
        logger.error("Static File 업데이트에 실패하였습니다.")
        logger.error("ERROR Message : " + e)
        return_to_gw("F", "")
        exit(0)

def argocd_sync():
    try:
        if argo_cd_yn == "y":
            logger.info("ArgoCD Sync 시작")

            # mariadb elastic redis emqx prometheus prometheus-adapter loki kafka sm 제외
            module_list = "webapps nginx cronjob auth daemon mail"
            module_list = module_list.split()

            argocd_server = subprocess.check_output("kubectl get pod -n argocd | grep argocd-server | awk '{print $1}'", shell=True).strip(
            ).decode('utf8')
            argocd_server_ip = subprocess.check_output("kubectl get svc -n argocd | grep argocd-server | awk '{print $3}'", shell=True).strip(
            ).decode('utf8')
            os.system(
                f"kubectl exec -it -n argocd {argocd_server} -- argocd login {argocd_server_ip} --username admin --password duzon@1234 --insecure")

            for i in module_list:
                os.system(
                    f"kubectl exec -it -n argocd {argocd_server} -- argocd app sync {i} --retry-limit 5")

            logger.info("ArgoCD Sync 완료")

        elif argo_cd_yn == "n":
            logger.info("ArgoCD 가 설치되어 있지 않습니다. ArgoCD Sync 를 진행하지 않습니다.")
    except Exception as e:
        return_to_gw("F", "업데이트 실패")
        logger.error(e)
        exit(0)

def jitsi_update():
    try:
        if argo_cd_yn == "y":

            neos_db = os.popen("kubectl exec -it -n redis redis-node-0 -c redis -- redis-cli -p 16384 -a 1234 -n 2 hget manage_local.group.seq DB_NEOS | grep neos | cut -d'\"' -f2").read().split("\n")[0]
            neos_pw = os.popen("kubectl describe cm boot-cm -n webapps |grep -i neos -A 5 |grep password | cut -d ':' -f2 | sed 's/ //g'").read().split("\n")[0]

            neosdb_pod = os.popen(f"kubectl get pod -n mariadb -o wide |grep -i 'neos' | egrep -i 'Running|2/2' | grep -v NAME |" + "awk '{print $1}' | head -1").read().split("\n")[0]

            argocd_server = subprocess.check_output("kubectl get pod -n argocd | grep argocd-server | awk '{print $1}'", shell=True).strip(
            ).decode('utf8')
            argocd_server_ip = subprocess.check_output("kubectl get svc -n argocd | grep argocd-server | awk '{print $3}'", shell=True).strip(
            ).decode('utf8')
            os.system(
                f"kubectl exec -it -n argocd {argocd_server} -- argocd login {argocd_server_ip} --username admin --password duzon@1234 --insecure")
            os.system(
                    f"kubectl exec -it -n argocd {argocd_server} -- argocd app sync jitsi --retry-limit 5")
            logger.info("jitsi-meet ArgoCD Sync 완료")
            os.system(
                    f"kubectl exec -it {neosdb_pod} -n mariadb -- mysql -uneos -p{neos_pw} {neos_db} -e " "\"INSERT IGNORE INTO t_co_code_detail (detail_code, code, comp_seq, ischild, order_num, flag_1, flag_2, use_yn, create_seq, " "create_date, modify_seq, modify_date, edit_yn, ctrl_nm, co_cd, module_cd, ctrl_fg, reg_dt, to_dt, del_fg, comp_cd, type_gubun, " "detail_name_kr, detail_name_en, detail_name_jp, detail_name_cn, detail_name_ex, note_m) " "VALUES ('meet@server@versions', 'OPTIONS', '0', 'N', null,'2.0', null, 'Y', null, null, null, null, 'Y', null, null, null, 'A', " "null, null, 'N', null, null, '화상대화 버전정보', 'MEET VERSIONS', null, null, null, null);\"")

        elif argo_cd_yn == "n":
            logger.info("ArgoCD 가 설치되어 있지 않습니다. ArgoCD Sync 를 진행하지 않습니다.")
    except Exception as e:
        return_to_gw("PF", "업데이트 실패")
        logger.error(e)
        #exit(0)

def check_pod_running():
    time.sleep(5)
    #webapps pod running 상태 리스트 조회
    podList = os.popen(f"kubectl get pod -n webapps | grep Running |" + " awk '{print $1}'").read().split("\n")

    for podName in podList:
        if podName :
            result = os.popen(
                f"kubectl describe pod {podName} -n webapps | grep -A 5 Conditions").read()
            if "False" in result:
                logger.info(f"[{podName}] 기동중")
                return False
    return True

def delete_pod_unexpect():
    os.system("kubectl get pods -n webapps | egrep -i 'OutOfpods|OutOfCpu|Evicted|ContainerStatusUnknown|Error' | awk '{print $1}' | xargs kubectl delete pods -n webapps")
    while True:
        logger.info("Checking for OutOfpod")
        terminatingoutPodsCount = os.popen("kubectl get pod -n webapps | egrep -i 'OutOfpods|OutOfCpu|Evicted|ContainerStatusUnknown|Error' | wc -l").read()
        if terminatingoutPodsCount[0] == "0":
            break
        time.sleep(5)
    logger.info("Terminating POD is Complete")

def wating_for_pod_running():
    try:
        return_to_gw("I", "updateImgDown")
        logger.info("Wating For POD Restart")
        for ns in namespace:
            deployment_list = os.popen(
                "kubectl get deployment -n %s | awk '{print $1}' | grep -v NAME" % (ns)).read()
            deployment_list = deployment_list.split()
            for deployment in deployment_list:
                os.system(
                    f"kubectl rollout status deployment -n {ns} {deployment}")
                logger.info(f"[{deployment}] Restart 완료")

        while True:
            logger.info("Checking for Terminating POD")
            terminatingPodsCount = os.popen(
                "kubectl get pod -n webapps | egrep 'Terminating|Pending|Creating' | wc -l").read()
            if terminatingPodsCount[0] == "0":
                break
            time.sleep(5)

        logger.info("Terminating POD is Complete")

        running_bool=False
        while not running_bool:
            delete_pod_unexpect()
            running_bool=check_pod_running()

        logger.info("POD running checks are Completed")

        delete_pod_unexpect()

        return_to_gw("I", "updateImg")

    except Exception as e:
        return_to_gw("F", "업데이트 실패")
        logger.error(e)
        exit(0)

def waiting_for_jitsi_running():
    try:
        # POD 삭제 여부 확인
        while True:
            logger.info("Checking for Terminating POD")
            terminatingPodsCount = os.popen(
                "kubectl get pod -n jitsi-meet | egrep 'Terminating|Pending|Creating' | wc -l").read()
            if terminatingPodsCount[0] == "0":
                break
            time.sleep(5)

        logger.info("Terminating POD is Complete")

    except Exception as e:
        return_to_gw("F", "업데이트 실패")
        logger.error(e)
        exit(0)

def dbPatch():
    try:
        logger.info("DB 패치 시작")

        # 이전 POD 종료시간 확보
        time.sleep(180)

        # Get Pod IP
        dbpatch_pod_ip = getPodIP("dbpatch")

        # Get Patch Version & Seq
        patch = getPatchVersion()
        patchVer = patch[0]
        patchSeqVer = patch[1]

        # send dbpatch api
        request_domain = f"http://{dbpatch_pod_ip}:8080/dbpatch/startDBUpdate"
        headers = {'Content-Type': 'application/json; chearset=utf-8'}
        data = {'patchVer': f'{patchVer}', 'patchSeqVer': f'{patchSeqVer}',
                'dbDumpYn': 'N', 'dbBackupYn': 'N', 'isK8s': 'Y',
                "namespaceSuffix": f"{namespaceSuffix}",
                "serviceSuffix": f"{serviceSuffix}"}

        logger.info(
            f"Request Domain : {request_domain}, Request Header : {str(headers)}, Request Data : {str(data)}")

        res = requests.post(
            request_domain, data=json.dumps(data), headers=headers)



        # response  확인
        if res.text == "성공":
            logger.info("DB 패치 성공")
        else:
            logger.error("DB 패치 실패")
            return_to_gw("F", "업데이트 실패")
            exit(0)

    except Exception as e:
        return_to_gw("F", "업데이트 실패")
        logger.error(e)
        exit(0)

def restart_daemon():
    try:
        logger.info("Daemon 재시작")
        os.system("kubectl rollout restart deployment -n daemon $(kubectl get deployment -n daemon | grep -v NAME | cut -d' ' -f1)")
    except Exception as e:
        return_to_gw("F", "")
        logger.error(e)
        exit(0)

def prune_image():
    try:
        logger.info("Playbook 생성 시작")

        os.system(f"echo '- hosts: all' > {ansible_playbook_file}")
        os.system(f"echo '  become: true' >> {ansible_playbook_file}")
        os.system(f"echo '  tasks:' >> {ansible_playbook_file}")
        os.system(f"echo '  - name: Start get_image script' >> {ansible_playbook_file}")
        os.system(f"echo '    shell : |' >> {ansible_playbook_file}")
        os.system(f"echo '  export PATH=$PATH:/usr/local/bin' >> {ansible_playbook_file}")

        get_cri = os.popen(
            "kubectl get node -o jsonpath='{.items[0].status.nodeInfo.containerRuntimeVersion}' | cut -d':' -f1").read().split()
        cri_kind = get_cri[0]

        if cri_kind == "cri-o":
            os.system(f"echo '        crictl rmi --prune' >> {ansible_playbook_file}")
        elif cri_kind == "docker":
            os.system(f"echo '        docker image prune --all -f' >> {ansible_playbook_file}")


        logger.info("Playbook 생성 완료")
        logger.info("inventory 파일 내 노드 핑 체크 시작")
        check_node = os.system(
            f"ansible -i {ansible_inventory_file} -v all -m ping"
        )

        if check_node == 0:
            logger.info("inventory 파일 내 노드 핑 체크 완료")
        else:
            logger.error("inventory 파일 내 노드 핑 체크 실패")
            return_to_gw("PF", " inventory 업데이트 실패")
            #exit(0)

        logger.info("이미지 Prune 시작")

        success = os.system(f"ansible-playbook {ansible_playbook_file} -i {ansible_inventory_file}")

        if success == 0:
            logger.info("이미지 Prune 완료")
        else:
            logger.error("이미지 Prune 실패")
            return_to_gw("PF", " Prune 업데이트 실패")
            #exit(0)
        return_to_gw("I", "PruneImage")
    except Exception as e:
        return_to_gw("PF", "prune_image Exception")
        logger.error(e)
        #exit(0)

def return_to_gw(result_code, result_message):
    try:
        gw_pod_ip = getPodIP("gw")

        request_domain = f"http://{gw_pod_ip}:8080/gw/gw129A11"
        headers = {'Content-Type': 'application/json; chearset=utf-8'}
        data = {'updateResult': f'{result_code}',
                'processStatus': f'{result_message}'}

        requests.post(request_domain, data=json.dumps(data), headers=headers)

        logger.info(
            f"Request Domain : {request_domain}, Request Header : {str(headers)}, Request Data : {str(data)}")

    except Exception as e:
        logger.error(e)
        #exit(0)

def getPodIP(module):
    try:
        pod_ip = None

        while pod_ip is None or pod_ip.strip() == "":
            get_pod_ip_command = (
                f"kubectl get pods -n {ns_webapps} -l module={module} -o jsonpath="
                f"'{{range .items[?(@.status.phase==\"Running\")]}}{{.status.podIP}} {{range .status.containerStatuses[*]}}{{.ready}}\\n{{end}}'"
                f"| grep true | awk 'NR==1 {{print $1}}'"
            )

            pod_ip = subprocess.check_output(get_pod_ip_command, shell=True).strip().decode('utf8')
            logger.info({pod_ip})

            if pod_ip == "":
                os.system("kubectl get pods -n webapps | egrep -i 'OutOfpods|OutOfCpu|Evicted' | awk '{print $1}' | xargs kubectl delete pods -n webapps")
                time.sleep(10)  # 5초 동안 대기
        return pod_ip

    except Exception as e:
        return_to_gw("PF", " getPodIP 조회 실패 ")
        logger.error(e)
        #exit(0)

def getPatchVersion():
    try:
        gw_pod_ip = getPodIP("gw")

        request_domain = f"http://{gw_pod_ip}:8080/gw/gw129A14"
        headers = {'Content-Type': 'application/json; chearset=utf-8'}
        data = {}

        res = requests.post(
            request_domain, data=json.dumps(data), headers=headers)
        global patchVer
        global patchSeqVer
        patchVer = res.json()["resultData"]["patchVer"]
        patchSeqVer = res.json()["resultData"]["patchVerSeq"]

        patch = []
        patch.append(patchVer)
        patch.append(patchSeqVer)

        return patch

    except Exception as e:
        return_to_gw("F", "getPatchVersion 조회 실패")
        logger.error("Patch Version 가져오기에 실패하였습니다.")
        logger.error("에러 내용 : " + e)
        exit(0)

def check_version(namespace,deployment):
    try:
        ver_tag = os.popen(f"kubectl get deployment -n {namespace} {deployment} -o jsonpath='{{.spec.template.spec.containers[0].image}}'").read().split(":")[2]

        global patchVer
        logger.info(f"patchVer_tag : {patchVer}, after_tag : {ver_tag}")

        if ver_tag == patchVer:
            logger.info("서비스 이미지 정상 반영")
        else:
            logger.info("서비스 이미지 업데이트 실패")
            return_to_gw("F", "서비스 이미지 업데이트 실패")
            exit(0)
    except Exception as e:
        return_to_gw("F", "서비스 이미지 업데이트 실패")
        logger.error(e)
        exit(0)

# 실제 이미지가 정상반영되지 않았지만 반영된 것처럼 표시되는 현상 수정을 위한 부분 psm 2023.04.26
def check_image():
    namespace_arr=["webapps", "auth", "nginx", "daemon", "daemon", "mail"]
    deploy_arr=["gw", "go-auth", "nginx-front", "crawler", "scheduler", "mail-smtp"]
    for i in range(len(namespace_arr)):
        check_version(namespace_arr[i], deploy_arr[i])

def notnormal_pod_kill():
    os.system("kubectl get pods --all-namespaces | egrep -i 'OutOfpods|OutOfCpu|Evicted|Shutdown|ImagePullBackOff|OutOfmemory|ErrImagePull' | awk '{print $2 \" -n \" $1}' | xargs -n 3 kubectl delete pod")
    while True:
        logger.info("Checking for OutOfpod")
        terminatingoutPodsCount = os.popen("kubectl get pod | egrep -i 'OutOfpods|OutOfCpu|Evicted|Shutdown|ImagePullBackOff|OutOfmemory|ErrImagePull' | wc -l").read()
        if terminatingoutPodsCount[0] == "0":
            break
        time.sleep(5)
    logger.info("Terminating POD is Complete")



# Main
def main():
    check_variable()
    check_communication_status_with_kdocker()
    notnormal_pod_kill()
    logger.info("=2")
    update_static_file()
    logger.info("=1")
    argocd_sync()
    logger.info("1")
    wating_for_pod_running()
    logger.info("2")
    dbPatch()
    jitsi_update()
    waiting_for_jitsi_running()
    restart_daemon()
    prune_image()
    check_image()

    logger.info("업데이트 완료")
    return_to_gw("S", "")


if __name__ == "__main__":
    main()

```
```
import os
import logging
import logging.config
import logging.handlers
from datetime import datetime
from configparser import ConfigParser
import requests
import subprocess
import json
import time
import importlib

# ./update.py import
import update

##############################################################################
# 변수 정의
##############################################################################



# 실행시킨 .py 파일의 경로 구하기
# 해당 경로/logs 폴더 존재 확인 및 없다면 생성

pyPath = os.path.dirname(os.path.abspath(__file__))

if not os.path.exists(f"{pyPath}/logs"):
    os.makedirs(f"{pyPath}/logs")

# config 파일 경로 및 config 객체 생성
confFile = f"{pyPath}/config/conf.ini"
config = ConfigParser()
config.read(confFile)

# config 값 가져오기
# config['section명']['key 값']
patch_path = config['conf']['patch_path']
ns_webapps = config['conf']['ns_webapps']

git_repository = config['conf']['git_repository']
git_account = config['conf']['git_account']

patch_git_repo = f"https://{git_account}@{git_repository}/amaranth10/patch.git"


##############################################################################
# Log
##############################################################################



logger = logging.getLogger(__name__)
logger.setLevel(logging.INFO)

#
# log format
# formatter = logging.Formatter('%(asctime)s - %(levelname)s - %(message)s')
#
formatter = logging.Formatter("%(asctime)s - %(levelname)s - %(message)s",
                            "%Y-%m-%d %H:%M:%S")


#
# console output
#
stream_hander = logging.StreamHandler()

stream_hander.setFormatter(formatter)
logger.addHandler(stream_hander)


#
# file output
#
file_handler = logging.handlers.TimedRotatingFileHandler(
    filename=f"{pyPath}/logs/update.log", when='midnight', interval=1,  encoding='utf-8', backupCount=30
)

file_handler.setFormatter(formatter)
logger.addHandler(file_handler)


##############################################################################
# Function
##############################################################################

#
# 업데이트 상태값 체크
# resultData.updateProcYn : Y 일때 업데이트 시작
#
def check_update_status():
    try:
        get_pod_ip_command = None

        #get_pod_ip_command = f"kubectl get pods -n webapps -l module=gw -o jsonpath='{{.items[0].status.podIP}}'"
        get_pod_ip_command = (
            f"kubectl get pods -n webapps -l module=gw -o jsonpath="
            f"'{{range .items[?(@.status.phase==\"Running\")]}}{{.status.podIP}} {{range .status.containerStatuses[*]}}{{.ready}}\\n{{end}}'"
            f"| grep true | awk 'NR==1 {{print $1}}'"
        )

        gw_pod_ip = subprocess.check_output(
            f"{get_pod_ip_command}", shell=True).strip().decode('utf8')

        request_domain = f"http://{gw_pod_ip}:8080/gw/gw129A09"
        headers = {'Content-Type': 'application/json; chearset=utf-8'}
        data = {'mesaage': 'check_update'}
        res = requests.post(request_domain, data=json.dumps(data), headers=headers)

        if res.json()["resultData"]["updateProcYn"] == "Y":
            logger.info("업데이트 시작")
        else:
            logger.info("")
            exit(0)

    except Exception as e:
        logger.error(e)
        exit(0)

#
# Git Pull
#
def git_pull():
    try:
        logger.info("업데이트 스크립트 업데이트 시작")
        os.system(f"cd {patch_path} && git pull")
        time.sleep(3)
        # 추후 라이브러리 추가가 필요할 때를 위해 매번 라이브러리 다운로드 요청
        os.system(f"cd {patch_path} && pip3 install -r requirements.txt")
        logger.info("업데이트 스크립트 업데이트 완료")
        update.return_to_gw("I", "updateScriptSync")
    except Exception as e:
        update.return_to_gw("F", "")
        logger.error(e)
        exit(0)


#
# update.py 실행
#
def call_update():
    try:
        logger.info("update 스크립트 호출")
        importlib.reload(update)
        update.main()
    except Exception as e:
        update.return_to_gw("F", "")
        logger.error(e)
        exit(0)


##############################################################################
# Main
##############################################################################


def main():
    check_update_status()
    git_pull()
    call_update()


if __name__ == "__main__":
    main()
```
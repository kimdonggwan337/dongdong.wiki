# [파일 내용 치환]

```
#!/bin/bash

### 공통 함수(git clone, git push) ###
RETRY_RUN() {
    local CMD="$1"      
    local MAX_TRY=3 
    local TRY=1
    # TRY =< MAX_TRY  
    while [ $TRY -le $MAX_TRY ]; do
        
        echo "[시도 $TRY/$MAX_TRY] 실행: $CMD"
        if eval "$CMD"; then
            return 0
        fi

        echo "[실패] $CMD"
        # TRY == MAX_TRY
        if [ $TRY -eq $MAX_TRY ]; then
            echo "$MAX_TRY 번 모두 실패 → 스크립트 종료"
            exit 1
        fi

        TRY=$((TRY + 1))
        sleep 1
    done
}

### git clone ###
GIT_REPO_PATH() {
    # patch pod 존재 여부 
    CHECK_POD=$(kubectl get deployment -n patch patch --ignore-not-found)
    
    if [ -n "$CHECK_POD" ]; then
        # NAS PATH를 불러와서 BASE_PATH 선언
        NAS_PATH=$(kubectl get deployment -n webapps event -o json | jq -r \
            '.spec.template.spec.volumes[] | select(.name=="nfs-vol-data") | .hostPath.path')
        BASE_PATH="${NAS_PATH}/patch"
    else
        BASE_PATH="/home/install"
    fi

    #### 가장 최신것만 받게 할수도있다.####
    cd "$BASE_PATH"
    GIT_URL="https://{ID, PWD}@kdocker.amaranth10.co.kr/amaranth10/gcmsAmaranth${NEW_GCMSID}"
    RETRY_RUN "git clone \"$GIT_URL\""
}

### 문자열 치환 ###
GCMSID_CHANGE() {
    NEW_BASE_PATH="${BASE_PATH}/gcmsAmaranth${NEW_GCMSID}"
    
    echo "치환 중"
    while true; do
        # NEW_BASE_PATH에 모든파일 내용 중 _${OLD_GCMSID}, gcmsAmaranth${OLD_GCMSID} 치환
        find "$NEW_BASE_PATH" -type f -exec sed -i \
            -e "s/_${OLD_GCMSID}/_${NEW_GCMSID}/g" \
            -e "s/gcmsAmaranth${OLD_GCMSID}/gcmsAmaranth${NEW_GCMSID}/g" {} +
        
        # 치환되지 않은 OLD_GCMSID 조회
        RETRY_COUNT=$(grep -R "${OLD_GCMSID}" "$NEW_BASE_PATH" | wc -l)
        if [ "$RETRY_COUNT" -eq 0 ]; then
            echo "치환 완료"
            return 0
        fi

        # 치환되지 않은 목록 출력
        grep -R "${OLD_GCMSID}" "$NEW_BASE_PATH"

        while true; do
            read -p "치환되지 않은 항목이 존재합니다. 재치환을 진행하시겠습니까? (Y=재치환, N=종료, S=git push 실행)" ANSWER 
            case "$ANSWER" in
                Y|y)
                    echo "재치환을 진행합니다."
                    break
                    ;;
                N|n)
                    echo "스크립트를 종료합니다."
                    exit 0
                    ;;
                S|s)
                    echo "재치환 단계를 건너뛰고 git push를 진행합니다."
                    return 0
                    ;;
                *)
                    echo "잘못된 입력입니다. 다시 입력해주세요."
                    ;;
            esac
        done
    done
}

### git push ###
GIT_REPO_PUSH() {
    # 기존 디렉터리 삭제
    OLD_BASE_PATH="${BASE_PATH}/gcmsAmaranth${OLD_GCMSID}"
    rm -rf "$OLD_BASE_PATH"
    cd "$NEW_BASE_PATH"

    # git push
    RETRY_RUN "git add --all && git commit -m \"마이그레이션(SaaS형 -> 구축형)\" && git push"
}

main() {
    # 사용자 입력
    read -p "변경 전 GCMSID 입력 -> ex) 29866 : " OLD_GCMSID
    read -p "변경 후 GCMSID 입력 -> ex) 35542 : " NEW_GCMSID
    
    # gitlab clone, 작업 디렉터리 지정
    GIT_REPO_PATH
    # 문자 치환
    GCMSID_CHANGE
    # git push, 기존 디렉터리 삭제
    GIT_REPO_PUSH
}

main

```

# [모듈 설치]
```
#!/bin/bash

# 공통 재시도 함수
## 디렉터리 생성, 파일 다운로드, deploy-webhwpctrl.yml 치환, git push, 압축해제
function RETRY_RUN() {
    local CMD="$1"
    local MAX_TRY=3
    local TRY=1

    while [ $TRY -le $MAX_TRY ]; do
        echo "[시도 $TRY/$MAX_TRY] 실행: $CMD"
        if eval "$CMD"; then
            echo "[성공]"
            return 0
        fi

        TRY=$((TRY+1))  
        sleep 1

    done
    echo "$MAX_TRY회 모두 실패 → 스크립트 종료"
    exit 1
}

function MODULE_FILE_DOWN() {
    # PATCH POD 존재 여부 확인(설치 경로 설정)
    CHECK_POD=$(kubectl get deployment -n patch patch --ignore-not-found)
    # NAS 경로 (ex: /data), dirname으로 상위 경로 추출
    NAS_PATH=$(dirname "$(kubectl describe deploy gw -n webapps | grep -A 2 'nfs-vol-data' | tail -n 1 | awk '{print $2}')")
    # 다운로드 URL 및 출력 파일 경로 설정
    DOWNLOAD_URL="https://kdocker.amaranth10.co.kr/api/v4/projects/702/repository/files/module_install.tar.gz/raw?ref=master"

    # 설치 경로 설정
    if [ -n "$CHECK_POD" ]; then
        BASE_PATH="${NAS_PATH}/data/patch"
    else
        BASE_PATH="/home/install"
    fi

    OUT_FILE="$BASE_PATH/module_add/module_install.tar.gz"
    # 디렉터리 생성
    RETRY_RUN "mkdir -p $BASE_PATH/module_add"

    if [ -f "$BASE_PATH/module_add/module_install/webhwpctrl/deploy-webhwpctrl-v2.yml" ]; then
        echo "이미 디렉터리/파일이 존재합니다 → 압축파일 다운로드 생략"
    else
        RETRY_RUN "curl -s -X GET --header \"PRIVATE-TOKEN: YE-Gp1-sudfnc1xnGVPt\" \"$DOWNLOAD_URL\" -o \"$OUT_FILE\""
        RETRY_RUN "tar -xzf \"$OUT_FILE\" -C \"$BASE_PATH/module_add\""
        echo "다운로드 및 압축해제 완료"
    fi
}

# cm-auth.yaml, nginx-cm.yaml 수정 함수
function CM_EDIT() {  
    local MAX_TRY=3
    local TRY=1

    while [ $TRY -le $MAX_TRY ]; do
        read -p "GCMSID 값을 입력하세요 (예: 29135): " GCMSID
        GCMS_DIR="${BASE_PATH}/gcmsAmaranth${GCMSID}"
        # 디렉터리 확인
        if [ -d "$GCMS_DIR" ]; then
            break
        fi

        echo "디렉터리가 없습니다. 다시 입력해주세요"
        TRY=$((TRY+1))
    done

    if [ $TRY -gt $MAX_TRY ]; then
        echo "${MAX_TRY}회 모두 실패 → 스크립트를 종료합니다."
        exit 1
    fi

    # cm-auth.yaml, nginx-cm.yaml 경로 설정
    CM_AUTH="${GCMS_DIR}/auth/cm/cm-auth.yaml"
    CM_NGINX="${GCMS_DIR}/nginx/cm/cm-nginx.yaml"

    # auth, nginx 백업 생성
    RETRY_RUN "cp \"$CM_AUTH\" \"${CM_AUTH}.bak\""
    RETRY_RUN "cp \"$CM_NGINX\" \"${CM_NGINX}.bak\""

    # cm-nginx.yaml -> location ~ /( 로 시작하고 event, apiproxy 포함된 라인 찾기
    NGINX_NUM=$(awk '/^[[:space:]]*location[[:space:]]+~[[:space:]]+\/\(/ && /event/ && /apiproxy/ {print NR; exit}' "$CM_NGINX")

    # location 라인을 찾지 못한 경우 종료
    if [ -z "$NGINX_NUM" ]; then
        echo "location 라인을 찾을 수 없습니다"
        exit 1
    fi
       
    WEBHWP=("webhwpctrl" "webhwpctrl-admin")
    for HWP in "${WEBHWP[@]}"; do
        # location 목록에 존재하지 않으면 항목 추가 및 검증
        # 1. 줄 끝 공백 제거
        # 2. )/{ , ) / {, )    / { 등 공백 제거 
        # 3. 치환 후 존재 여부 검증
        if ! sed -n "${NGINX_NUM}p" "$CM_NGINX" | grep -qE "(\(|\|)${HWP}(\||\))"; then
            RETRY_RUN "
                sed -i \"${NGINX_NUM}s/[[:space:]]*$//\" \"$CM_NGINX\" &&
                sed -i \"${NGINX_NUM}s/)[[:space:]]*\/[[:space:]]*{/|${HWP})\/ {/\" \"$CM_NGINX\" &&
                sed -n \"${NGINX_NUM}p\" \"$CM_NGINX\" | grep -qE \"(\\(|\\|)${HWP}(\\||\\))\"
            "
        fi
    
        # auth ROUTING
        # 1. routing, freepath, request 마지막 줄 번호 조회
        # 2. 마지막 줄 바로 아래 Klago.freepath.${HWP}=* 추가
        # 3. 검증
        if ! grep -qF "Klago.routing.${HWP}=webhwpctrl-svc.webapps:8080" "$CM_AUTH"; then
            RETRY_RUN "
                ROUT_LINE=\$(grep -n 'Klago.routing.' \"$CM_AUTH\" | tail -n 1 | cut -d ':' -f1) &&
                sed -i \"\${ROUT_LINE} a\\"Klago.routing.${HWP}=webhwpctrl-svc.webapps:8080"\" \"$CM_AUTH\" &&
                grep -qF \""Klago.routing.${HWP}=webhwpctrl-svc.webapps:8080"\" \"$CM_AUTH\"
            "
        fi

        # auth FREEPATH
        if ! grep -qF "Klago.freepath.${HWP}=*" "$CM_AUTH"; then
            RETRY_RUN "
                FREE_LINE=\$(grep -n 'Klago.freepath.' \"$CM_AUTH\" | tail -n 1 | cut -d ':' -f1) &&
                sed -i \"\${FREE_LINE} a\\Klago.freepath.${HWP}=*\" \"$CM_AUTH\" &&
                grep -qF \"Klago.freepath.${HWP}=*\" \"$CM_AUTH\"
            "
        fi

        # auth REQUEST
        if ! grep -qE \"\\|${HWP}(\\||$)\" \"$CM_AUTH\"; then
            RETRY_RUN "
                REQU_LINE=\$(grep -n 'Klago.request.body.out' \"$CM_AUTH\" | tail -n 1 | cut -d ':' -f1) &&
                sed -i \"\${REQU_LINE}s/\\$/|${HWP}/\" \"$CM_AUTH\" &&
                grep -qE \"\\|${HWP}(\\||$)\" \"$CM_AUTH\"
            "
        fi

    done
    RETRY_RUN "kubectl apply -f \"$CM_AUTH\""
    RETRY_RUN "kubectl apply -f \"$CM_NGINX\""
}

function FILE_REPLACE() {
    # webhwpctrl-v2 다운로드 파일 경로
    HWP2_PATH="${BASE_PATH}/module_add/module_install/webhwpctrl/deploy-webhwpctrl-v2.yml"

    # 소스 파일 존재 여부 확인
    if [ ! -f "$HWP2_PATH" ]; then
        echo "소스 파일이 존재하지 않습니다: $HWP2_PATH"
        exit 1
    fi

    RETRY_RUN "cp \"$HWP2_PATH\" \"${GCMS_DIR}/webapps/deploy\"" 

    #  gw 배포 이미지 태그 추출
    IMAGE=$(kubectl get deploy gw -n webapps -o jsonpath='{.spec.template.spec.containers[0].image}' | awk -F: '{print $NF}')
    
    # 1. 치환
    # 2. 검증
    RETRY_RUN "
        sed -i \"s|/var_data|${NAS_PATH}|g\" \"${GCMS_DIR}/webapps/deploy/deploy-webhwpctrl-v2.yml\" &&
        grep -q \"${NAS_PATH}\" \"${GCMS_DIR}/webapps/deploy/deploy-webhwpctrl-v2.yml\"
    "
    RETRY_RUN "
        sed -i \"s|:lastest|:${IMAGE}|g\" \"${GCMS_DIR}/webapps/deploy/deploy-webhwpctrl-v2.yml\" &&
        grep -q \":${IMAGE}\" \"${GCMS_DIR}/webapps/deploy/deploy-webhwpctrl-v2.yml\"
    "
    
    if [ -f "${GCMS_DIR}/webapps/deploy/deploy-webhwpctrl.yml" ]; then
        RETRY_RUN "mv \"${GCMS_DIR}/webapps/deploy/deploy-webhwpctrl.yml\" \"${GCMS_DIR}/webapps/deploy/deploy-webhwpctrl.yml.bak\""
    fi
    
    cd "$GCMS_DIR"
    # git push
    RETRY_RUN "git add --all && git commit -m \"웹한글기안기v2 설치\" && git push"
}

function LICENSE_DIR_CREATE() {

    # webhwpctrl 기본 디렉터리
    LICENSE_PATH="${NAS_PATH}/data/webhwpctrl"
    CUST_PATH="${LICENSE_PATH}/customfont"
    FRON_PATH="${LICENSE_PATH}/Fonts"

    # 디렉터리 생성
    RETRY_RUN "mkdir -p \"${LICENSE_PATH}/customfont\" \"${LICENSE_PATH}/Fonts\""
    # 권한 변경, 검증
    RETRY_RUN "chown -R 1000:1000 \"$LICENSE_PATH\" && stat -c '%u' \"$LICENSE_PATH\" | grep -q '^1000$'"

}

function POD_DEPLOY() {

    echo " Pod 적용 시작 "
    # auth 파드 적용
    RETRY_RUN "kubectl rollout restart deployment go-auth -n auth"

    # nginx 파드 적용 
    RETRY_RUN "kubectl rollout restart deployment nginx nginx-front -n nginx"

    # 웹한글기안기 v2 배포
    RETRY_RUN "kubectl apply -f \"${GCMS_DIR}/webapps/deploy/deploy-webhwpctrl-v2.yml\""

}

#웹한글기안기 v2 설치 스크립트
main() {

    #module_install.tar.gz 다운로드 및 압축해제
    MODULE_FILE_DOWN

    # auth, nginx cm.yaml수정
    CM_EDIT

    # deploy-webhwpctrl-v2.yml 치환 및 git push
    FILE_REPLACE

    # 라이선스 디렉터리 생성 및 권한 변경
    LICENSE_DIR_CREATE

    # 웹한글기안기 v2 배포 파드 적용
    POD_DEPLOY
}

main

```
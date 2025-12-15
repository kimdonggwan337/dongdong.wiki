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
```
#!/bin/bash

# === 설정 ===
JAR_PATH="./ExecuteKlago.jar"
OLD_ALGO="MD5_DES"
NEW_ALGO="SHA256_AES_128"

# ExecuteKlago.jar
DOWNLOAD_URL="http://adocker.duzon.com/BizboxPatchManage/api/file/download?fSeq=2858873"

# 파일이 있어도 매번 새로 받을지 여부 (true/false)
ALWAYS_FETCH=false

PROP_FILES=(
  "/home/neos/tomcat/bizboxaconf/bizboxa.properties"
  "/home/mobile/tomcat_mobile/bizboxaconf/bizboxa.properties"
  "/home/neos/tomcat/bizboxaconf/maildbpool.properties"
  "/home/neos/neobizmailbox2/bizboxaconf/maildbpool.properties"
)

PROP_FILES_MAIL=(
  "/home/neos/neobizmailbox2/bizboxaconf/MailBoxConfig.xml"
  "/home/neos/neobizmailbox2_1.8/bizboxaconf/MailBoxConfig.xml"
)

# --- JAR 다운로드 유틸: 실패 시 exit 2 ---
download_jar() {
  echo "[download] ${DOWNLOAD_URL}"
  tmp="${JAR_PATH}.downloading"
  # -f: 실패 시 non-zero, -S: 에러메시지, -L: 리다이렉트 추적, --retry: 일시 네트워크 대응
  curl -fSL --retry 3 --retry-delay 2 -o "$tmp" "$DOWNLOAD_URL" || { echo "[download] 실패"; exit 2; }
  # 비어있는 파일 방지
  if [ ! -s "$tmp" ]; then
    echo "[download] 파일이 비어있습니다"
    rm -f "$tmp"
    exit 2
  fi
  mv -f "$tmp" "$JAR_PATH"
  echo "[download] 완료 → $JAR_PATH"
}

# --- JAR 확보(필요시 다운로드) ---
ensure_jar() {
  if $ALWAYS_FETCH; then
    download_jar
  else
    if [ -s "$JAR_PATH" ]; then
      echo "[jar] 기존 파일 사용: $JAR_PATH"
    else
      download_jar
    fi
  fi
}

# ===== 공통 처리 함수 (원래 흐름 최대한 유지) =====
process_file() {
  PROP_FILE="$1"

  if [[ ! -f "$PROP_FILE" ]]; then
    echo "스킵: 파일 없음 → $PROP_FILE"
    return 0
  fi
  
  # 파일별 라벨(로그/임시파일 구분용)
  LABEL="$(echo "$PROP_FILE" | sed 's/[\/.]/_/g')"
  
  BACKUP_FILE="${PROP_FILE}.bak"
  TMP_FILE="${PROP_FILE}.tmp"
  CHANGED_LOG="convert-changed-lines.${LABEL}.log"
  FAILED_LOG="convert-failed-lines.${LABEL}.log"

  # === 선처리: 이미 Sha 키가 존재하면 종료 ===
  ALREADY_DONE=$(grep -E "^[^#]*Sha\s*=\s*ENC\([^)]+\)" "$PROP_FILE" 2>/dev/null)
  if [ -n "$ALREADY_DONE" ]; then
      echo "🔁 변환이 이미 완료된 파일입니다. 작업을 건너뜁니다. → $PROP_FILE"
      return 0
  fi
 
  # === 로그파일, 응답변수 ===
  HAS_ERROR=0
  echo -n "" > "$CHANGED_LOG"
  echo -n "" > "$FAILED_LOG"

  # === 백업 ===
  cp "$PROP_FILE" "$BACKUP_FILE"
  echo "백업 완료 → $BACKUP_FILE"

  # === ENC(...) 라인 필터링 (주석 제외, 줄 번호 포함) ===
  ENC_LINE_DATA=$(grep -nE "^[^#]*ENC\([^)]+\)" "$PROP_FILE")
  if [ -z "$ENC_LINE_DATA" ]; then
      echo "ENC(...) 항목이 없습니다. → $PROP_FILE"
      return 0
  fi

  # === 임시 작업 파일 생성 ===
  cp "$PROP_FILE" "$TMP_FILE"


  # === 줄 번호 높은 순으로 정렬해서 순회 (줄 삽입 시 줄 밀림 방지) ===
  # ex) 12:db.password=ENC(abc123)
  # ex) 27:mail.db.password=ENC(xyz789)
  # (변경점) 파이프 대신 process substitution 사용 → HAS_ERROR 반영 보장
  while IFS=: read -r line_num line_content; do
      echo
      echo "[${PROP_FILE}] [Line $line_num] $line_content"

      key=$(echo "$line_content" | cut -d '=' -f1 | xargs)
      enc_value=$(echo "$line_content" | sed -n 's/.*ENC(\(.*\)).*/\1/p' | xargs)
      echo "기존 암호문: $enc_value"

      # === 복호화 ===
      decrypt_output=$(java -jar "$JAR_PATH" decrypt "$OLD_ALGO" "$enc_value" 2>&1)
      plain_text=$(echo "$decrypt_output" | grep "Decrypted Value" | cut -d "=" -f2 | xargs)

      if [ -z "$plain_text" ]; then
          echo "복호화 실패 (라인 $line_num)"
          echo "FILE=$PROP_FILE | LINE=$line_num | $line_content | 복호화 실패 | $decrypt_output" >> "$FAILED_LOG"
          HAS_ERROR=1
          continue
      fi

      echo "복호화 결과: $plain_text"

      # === 재암호화 ===
      encrypt_output=$(java -jar "$JAR_PATH" encrypt "$NEW_ALGO" "$plain_text" 2>&1)
      new_enc_value=$(echo "$encrypt_output" | grep "Encrypt Value" | cut -d ":" -f2 | xargs)

      if [ -z "$new_enc_value" ]; then
          echo "재암호화 실패 (라인 $line_num)"
          echo "FILE=$PROP_FILE | LINE=$line_num | $line_content | 재암호화 실패 | $encrypt_output" >> "$FAILED_LOG"
          HAS_ERROR=1
          continue
      fi

      echo "새 암호문: $new_enc_value"

      # === 해당 줄 바로 아래에 새로운 키 삽입 ===
      new_key="${key}Sha"
      new_line="${new_key}=ENC(${new_enc_value})"

      # 중복 삽입 방지(같은 키 이미 존재하면 생략)
      if grep -Eq "^[[:space:]]*${new_key}[[:space:]]*=" "$TMP_FILE"; then
        echo "이미 존재하는 키 → 삽입 생략: $new_key"
      else
        sed -i "${line_num}a$new_line" "$TMP_FILE"
        echo "$key → $new_key : ENC(${new_enc_value})" >> "$CHANGED_LOG"
        echo "추가 완료: $new_line"
      fi
  done < <(echo "$ENC_LINE_DATA" | sort -r -n)

  # === 최종 처리 ===
  if [ "$HAS_ERROR" -eq 1 ]; then
      echo
      echo "암호문 변환 중 일부 실패로 인해 변경을 적용하지 않습니다. → $PROP_FILE"
      echo "실패 로그: $FAILED_LOG"
      rm -f "$TMP_FILE"
      return 1
  else
      mv "$TMP_FILE" "$PROP_FILE"
      echo
      echo "전체 암호문 변환 및 Sha 키 삽입 완료 → $PROP_FILE"
      echo "변경 로그: $CHANGED_LOG"
      return 0
  fi
}

# ===== 메일 처리 함수=====
process_file_mail(){
  PROP_FILE_MAIL="$1"

  if [[ ! -f "$PROP_FILE_MAIL" ]]; then
    echo "스킵: 메일 파일 없음 → $PROP_FILE_MAIL"
    return 0
  fi
 
  # 파일별 라벨(로그/임시파일 구분용)
  LABEL="$(echo "$PROP_FILE_MAIL" | sed 's/[\/.]/_/g')"

  BACKUP_FILE="${PROP_FILE_MAIL}.bak"
  TMP_FILE="${PROP_FILE_MAIL}.tmp"
  CHANGED_LOG="convert-changed-lines.${LABEL}.log"
  FAILED_LOG="convert-failed-lines.${LABEL}.log"

  # === 선처리: 이미 Sha 키가 존재하면 종료 ===
  ALREADY_DONE=$(grep -E "<[^>]*Sha[^>]*>ENC\([^)]*\)</[^>]*>" "$PROP_FILE_MAIL" 2>/dev/null)
  if [ -n "$ALREADY_DONE" ]; then
      echo "🔁 변환이 이미 완료된 파일입니다. 작업을 건너뜁니다. → $PROP_FILE_MAIL"
      return 0
  fi
  
  # === 로그파일, 응답변수 ===
  HAS_ERROR=0
  echo -n "" > "$CHANGED_LOG"
  echo -n "" > "$FAILED_LOG"

  # === 백업 ===
  cp "$PROP_FILE_MAIL" "$BACKUP_FILE"
  echo "백업 완료 → $BACKUP_FILE"

  # === ENC(...) 라인 필터링 (주석 제외, 줄 번호 포함) ===
  ENC_LINE_DATA=$(grep -nE "^[^#]*ENC\([^)]+\)" "$PROP_FILE_MAIL")
  if [ -z "$ENC_LINE_DATA" ]; then
      echo "ENC(...) 항목이 없습니다. → $PROP_FILE_MAIL"
      return 0
  fi

  # === 임시 작업 파일 생성 ===
  cp "$PROP_FILE_MAIL" "$TMP_FILE"

  # === 줄 번호 높은 순으로 정렬해서 순회 (줄 삽입 시 줄 밀림 방지) ===
  # (변경점) 파이프 대신 process substitution 사용 → HAS_ERROR 반영 보장
  while IFS=: read -r line_num line_content; do
    echo
    echo "[${PROP_FILE_MAIL}] [Line $line_num] $line_content"

    key=$(echo "$line_content" | cut -d '>' -f1 | cut -d '<' -f2 | xargs)
    enc_value=$(echo "$line_content" | sed -n 's/.*ENC(\(.*\)).*/\1/p' | xargs)
    echo "기존 암호문: $enc_value"

    # === 복호화 ===
    decrypt_output=$(java -jar "$JAR_PATH" decrypt "$OLD_ALGO" "$enc_value" 2>&1)
    plain_text=$(echo "$decrypt_output" | grep "Decrypted Value" | cut -d "=" -f2 | xargs)

    if [ -z "$plain_text" ]; then
       echo "복호화 실패 (라인 $line_num)"
       echo "FILE=$PROP_FILE | LINE=$line_num | $line_content | 복호화 실패 | $decrypt_output" >> "$FAILED_LOG"
       HAS_ERROR=1
       continue
    fi

    echo "복호화 결과: $plain_text"

    # === 재암호화 ===
    encrypt_output=$(java -jar "$JAR_PATH" encrypt "$NEW_ALGO" "$plain_text" 2>&1)
    new_enc_value=$(echo "$encrypt_output" | grep "Encrypt Value" | cut -d ":" -f2 | xargs)

    if [ -z "$new_enc_value" ]; then
        echo "재암호화 실패 (라인 $line_num)"
        echo "FILE=$PROP_FILE | LINE=$line_num | $line_content | 재암호화 실패 | $encrypt_output" >> "$FAILED_LOG"
        HAS_ERROR=1
        continue
    fi

    echo "새 암호문: $new_enc_value"

    # === 해당 줄 바로 아래에 새로운 키 삽입 ===
    new_key="${key}Sha"
    new_line="  <${new_key}>ENC(${new_enc_value})</${new_key}>"

    # 중복 삽입 방지(같은 키 이미 존재하면 생략)
    if grep -q "<${new_key}>" "$TMP_FILE"; then
      echo "이미 존재하는 키 → 삽입 생략: $new_key"
    else
      sed -i "${line_num}a$new_line" "$TMP_FILE"
      echo "$key → $new_key : ENC(${new_enc_value})" >> "$CHANGED_LOG"
      echo "추가 완료: $new_line"
    fi
  done < <(echo "$ENC_LINE_DATA" | sort -r -n)

  # === 최종 처리 ===
  if [ "$HAS_ERROR" -eq 1 ]; then
      echo
      echo "메일 암호문 변환 중 일부 실패로 인해 변경을 적용하지 않습니다. → $PROP_FILE_MAIL"
      echo "실패 로그: $FAILED_LOG"
      rm -f "$TMP_FILE"
      return 1
  else
      mv "$TMP_FILE" "$PROP_FILE_MAIL"
      echo
      echo "메일 전체 암호문 변환 및 Sha 키 삽입 완료 → $PROP_FILE_MAIL"
      echo "변경 로그: $CHANGED_LOG"
      return 0
  fi

}

# ====== 준비: JAR 확보 ======
ensure_jar

# ====== 실행: 두 파일 모두 처리 ======
overall_rc=0
for PROP_FILE in "${PROP_FILES[@]}"; do
  echo
  echo "=============================="
  echo "대상 파일: $PROP_FILE"
  echo "=============================="
  process_file "$PROP_FILE" || overall_rc=1
done

for PROP_FILE_MAIL in "${PROP_FILES_MAIL[@]}"; do
  echo
  echo "=============================="
  echo "메일 파일: $PROP_FILE_MAIL"
  echo "=============================="
  process_file_mail "$PROP_FILE_MAIL" || overall_rc=1
done

exit "$overall_rc"

```

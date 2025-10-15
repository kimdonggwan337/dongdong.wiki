```
[replace.py]
#!/usr/local/bin/python3.10

import re
import os

# 시작 메시지
print(" 여러 개의 텍스트 파일을 변경할 수 있습니다.")
print("    예) /home/user/file1.txt,/home/user/docs/file2.txt")
print("----------------------------------------------------------")

# 사용자 입력
file_input = input(" 수정할 텍스트 파일 경로(여러 개면 쉼표로 구분): ").strip()
target = input(" 찾을 문자(또는 단어): ").strip()
replacement = input("  바꿀 문자(또는 단어): ").strip()

# 변수 선언
raw_paths = [p.strip() for p in file_input.split(",") if p.strip()]
pattern = re.compile(re.escape(target), re.IGNORECASE)

# 경로 유효성 검사 및 치환 횟수 세기
for original in raw_paths:
    file_path = os.path.abspath(os.path.expanduser(original))
    print(f"\n 처리 중: {file_path}")
    if not os.path.isfile(file_path):
        print(f" 잘못된 파일입니다.(경로 또는 디렉터리): {file_path}")
        continue

    # 치환 대상 문자 횟수 세기
    try:
        with open(file_path, 'r', encoding='utf-8') as f:
            text = f.read()
        count = 0
        matches = pattern.findall(text)
        count = len(matches)
        print(f" '{target}'(대소문자 무시) 발견 횟수: {count}개")   
    except Exception as e:
        print(f" 파일 읽기 실패: {file_path} ({e})")
        continue

    if count == 0:
        print(" 치환 대상이 없어 결과 파일을 생성하지 않습니다.")
        continue

    # 치환 및 결과 파일 저장
    try:
        new_text = pattern.sub(replacement, text)
        base, ext = os.path.splitext(file_path)
        output_file = f"{base}_replaced{ext}"
        with open(output_file, 'w', encoding='utf-8') as out_f:
            out_f.write(new_text)
        print(f"'{target}' → '{replacement}' 치환 완료")
        print(f"결과 파일: {output_file}")       
    except Exception as e:
        print(f" 파일 저장 실패: {file_path} ({e})")
        continue

print("\n 모든 파일 처리 완료!")
```

```
[move.py]
#!/usr/local/bin/python3.10

import os, shutil
from datetime import datetime, timedelta

source = input("폴더 경로를 입력하세요.: ").strip()
destination = input("이동 대상 폴더 경로: ").strip()
os.makedirs(destination, exist_ok=True)

if not os.path.isdir(source):
    print("해당 경로가 없거나 폴더가 아닙니다.")
    exit(1)

print("\n[입력 폴더 내 파일 목록]")
for entry in os.listdir(source):
    full_path = os.path.join(source, entry)
    modify_time = datetime.fromtimestamp(os.path.getmtime(full_path))
    cutoff_time = datetime.now() - timedelta(days=10)
    if os.path.isfile(full_path):
        print(f" 파일 - {entry}  ({modify_time.strftime('%Y-%m-%d %H:%M:%S')})")
    if modify_time <= cutoff_time:
        try:
            move_count = 0
            shutil.move(full_path, destination)
            move_count += 1
            print(f" {entry}→ 이동 완료")
        except Exception as e:
            print(f"이동 실패: {entry} ({e})")
            continue

print(f"\n{move_count}개 파일 이동 완료.")
```
```
[replace.py]#!/usr/local/bin/python3.10

import re
import os

print(" 여러 개의 텍스트 파일을 변경할 수 있습니다.")
print("    예) /home/user/file1.txt,/home/user/docs/file2.txt")
print("----------------------------------------------------------")

# 여러 경로 입력받기(쉼표로 구분)
file_input = input(" 수정할 텍스트 파일 경로(여러 개면 쉼표로 구분): ").strip()
raw_paths = [p.strip() for p in file_input.split(",") if p.strip()]

file_paths = []
for original in raw_paths:
    file_path = os.path.abspath(os.path.expanduser(original))
    print(f"\n 처리 중: {file_path}")
    if not os.path.isfile(file_path):
        print(f" 잘못된 파일입니다.(경로 또는 디렉터리): {file_path}")
        exit(1)
    file_paths.append(file_path)

target = input(" 찾을 문자(또는 단어): ").strip()
replacement = input("  바꿀 문자(또는 단어): ").strip()
pattern = re.compile(re.escape(target), re.IGNORECASE)

for file_path in file_paths:
    try:
        with open(file_path, 'r', encoding='utf-8') as f:
            text = f.read()
            matches = pattern.findall(text)
            count = len(matches)
            print(f" '{target}'(대소문자 무시) 발견 횟수: {count}개")
    except Exception as e:
        print(f" 파일 읽기 실패: {file_path} ({e})")
        exit(1)

    if count == 0:
        print(" 치환 대상이 없어 결과 파일을 생성하지 않습니다.")
        continue

    new_text = pattern.sub(replacement, text)
    base, ext = os.path.splitext(file_path)
    output_file = f"{base}_replaced{ext}"

    try:
        with open(output_file, 'w', encoding='utf-8') as f:
            f.write(new_text)
        print(f" '{target}' → '{replacement}' 치환 완료")
        print(f" 결과 파일: {output_file}")
    except Exception as e:
        print(f" 파일 저장 실패: {file_path} ({e})")
        exit(1)

print("\n 모든 파일 처리 완료!")
```

```
[move.py]#!/usr/local/bin/python3.10

import os, shutil
from datetime import datetime, timedelta

# 폴더 경로 입력받기
source = input("폴더 경로를 입력하세요.: ").strip()
if not os.path.isdir(source):
    print("해당 경로가 없거나 폴더가 아닙니다.")
    exit(1)

# os.listdir() -> 해당 폴더 안의 모든 파일 및 디렉터리 목록을 리스트로 반환
entries = os.listdir(source)
print("\n[현재 폴더 내 파일 및 디렉터리 목록]")
for i, entry in enumerate(entries, 1):
    mtime = datetime.fromtimestamp(os.path.getmtime(entry))
    if os.path.isfile(entry):
        print(f"{i:>3}. 파일 - {entry}  ({mtime.strftime('%Y-%m-%d %H:%M:%S')})")
    elif os.path.isdir(entry):
        print(f"{i:>3}. 폴더 - {entry}/ ({mtime.strftime('%Y-%m-%d %H:%M:%S')})")
    else:
        print(f"{i:>3}. 기타 - {entry}")

days = int(input("며칠 이전 파일을 이동할까요? (예: 3): ").strip())
destination = input("이동 대상 폴더 경로: ").strip()
os.makedirs(destination, exist_ok=True)
cutoff = datetime.now() - timedelta(days=days)

move_count = 0
for entry in entries:
    if os.path.isfile(entry):
        mtime = datetime.fromtimestamp(os.path.getmtime(entry))
        if mtime <= cutoff:
            try:
                shutil.move(entry, destination)
                move_count += 1
            except Exception as e:
                print(f"이동 실패: {entry} ({e})")

print(f"\n{move_count}개 파일 이동 완료.")
```
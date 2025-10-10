```
[replace.py]
#!/usr/local/bin/python3.10
import re # 파일 안, 문자열 안에서 특정한 패턴 찾기, 검사, 변경
import os # 리눅스 커멘드 사용

print(" 여러 개의 텍스트 파일을 변경할 수 있습니다.")
print("    예) /home/user/file1.txt,/home/user/docs/file2.txt")
print("----------------------------------------------------------")

# 여러 경로 입력받기(쉼표로 구분)
file_input = input(" 수정할 텍스트 파일 경로(여러 개면 쉼표로 구분): ").strip()
# file_input.split(",") -> 쉼표 기준으로 나누어서 리스트로 만듬 ex) ["/home/a.txt", "/homr/b.txt"]
# p.strip() -> 각 경로의 앞뒤 공백 제거
# if p.strip() -> 공백만 있는 경로는 제외
file_paths = [p.strip() for p in file_input.split(",") if p.strip()]

# 입력받은 파일 경로가 존재하는지 확인
valid_files = []
for path in file_paths:
    if os.path.exists(path):
        valid_files.append(path)
    else:
        print(f"해당 파일 또는 경로가 없습니다: {path}")

# 유효한 파일이 하나도 없을 경우 종료
if not valid_files:
    print("\n유효한 파일이 없습니다. 프로그램을 종료합니다.")
    exit(1)

# 찾을 문자와 치환 문자 입력받기
target = input(" 찾을 문자(또는 단어): ").strip()
replacement = input("  바꿀 문자(또는 단어): ").strip()

# 정규식(대소문자 구분 X)
# re.escape(target) -> 특수문자가 포함된 단어도 그대로 찾기 위함
# re.IGNORECASE -> 대소문자 구분 없이 찾기
# re.compile() -> 패턴을 미리 컴파일하여 성능 향상
pattern = re.compile(re.escape(target), re.IGNORECASE)

# 각 파일별로 처리
for file_path in file_paths:
    print(f"\n 처리 중: {file_path}")

    if not os.path.exists(file_path):
        print(f" 파일을 찾을 수 없습니다: {file_path}")
        continue

    # 파일 읽기
    try:
        with open(file_path, 'r', encoding='utf-8') as f:
            text = f.read()
    except Exception as e:
        print(f" 파일 읽기 실패: {e}")
        continue

    # 개수 세기
    matches = pattern.findall(text)
    count = len(matches)
    print(f" '{target}'(대소문자 무시) 발견 횟수: {count}개")

    # 치환
    new_text = pattern.sub(replacement, text)

    # 결과 저장 (파일명 뒤에 _replaced 붙임)
    base, ext = os.path.splitext(file_path)
    output_file = f"{base}_replaced{ext}"

    try:
        with open(output_file, 'w', encoding='utf-8') as f:
            f.write(new_text)
        print(f" '{target}' → '{replacement}' 치환 완료")
        print(f" 결과 파일: {output_file}")
    except Exception as e:
        print(f" 파일 저장 실패: {e}")

print("\n 모든 파일 처리 완료!")
```

```
[move.py]
#!/usr/local/bin/python3.10
# os 리눅스 커멘드 사용
# shutil 파일 및 디렉터리 복사, 이동, 삭제
import os, shutil
# datetime 날짜 및 시간 처리
# timedelta 두 날짜 사이의 간격
from datetime import datetime, timedelta

# 폴더 경로 입력받기
# os.path.isdir() -> 해당 경로가 존재하고 폴더인지 확인
source = input("폴더 경로를 입력하세요.: ").strip()
if not os.path.isdir(source):
    print("해당 경로가 없거나 폴더가 아닙니다.")
    exit(1)

# 현재 폴더 안의 파일 및 디렉터리만 가져오기
# os.listdir() -> 해당 폴더 안의 모든 파일 및 디렉터리 목록을 리스트로 반환
# os.path.join() -> 폴더 경로와 파일명을 합쳐서 전체 경로 생성 ex) /home/user + file.txt -> /home/user/file.txt
# for e in entries -> entries 리스트의 각 항목에 대해 반복
entries = os.listdir(source)
entries = [os.path.join(source, e) for e in entries]

# i, entry in enumerate(entries, 1) -> entries 리스트의 각 항목에 대해 i와 entry을 반복
# enumerate() -> 리스트의 각 항목에 대해 인덱스와 값을 함께 반환, 두 번째 인자는 인덱스 시작 값 지정
# ex) for i, item in enumerate(["apple", "banana", "cherry"], 1):
# print(i, item) -> 1 apple 2 banana 3 cherry

# os.path.isfile() -> 해당 경로가 존재하고 파일인지 확인
# os.path.getmtime() -> 파일의 마지막 수정 시간을 타임스탬프로 반환
# datetime.fromtimestamp() -> 타임스탬프를 사람이 읽을 수 있는 날짜 및 시간 형식으로 변환
# i:>3 -> i를 오른쪽 정렬하여 최소 3자리로 표시 ex) 1 -> "  1", 10 -> " 10", 100 -> "100"
# mtime.strftime('%Y-%m-%d %H:%M:%S') -> 날짜 및 시간을 'YYYY-MM-DD HH:MM:SS' 형식의 문자열로 변환
print("\n[현재 폴더 내 파일 및 디렉터리 목록]")
for i, entry in enumerate(entries, 1):
    if os.path.isfile(entry):
        mtime = datetime.fromtimestamp(os.path.getmtime(entry))
        print(f"{i:>3}. 파일  - {entry}  ({mtime.strftime('%Y-%m-%d %H:%M:%S')})")
    elif os.path.isdir(entry):
        print(f"{i:>3}. 폴더  - {entry}/")
    else:
        print(f"{i:>3}. 기타  - {entry}")

# datetime.now() -> 현재 날짜 및 시간
# timedelta(days=days) -> days 일수만큼의 시간 간격 생성
# cutoff = datetime.now() - timedelta(days=days) -> 현재 시간에서 days 일수
days = int(input("며칠 이전 파일을 이동할까요? (예: 3): ").strip())
cutoff = datetime.now() - timedelta(days=days)

# os.makedirs() -> 폴더가 없으면 생성, exist_ok=True -> 이미 폴더가 있어도 에러 발생하지 않음
destination = input("이동 대상 폴더 경로: ").strip()
os.makedirs(destination, exist_ok=True)

# 지정 일수 이전의 파일만 이동
# shutil.move() -> 파일 또는 디렉터리를 다른 위치로 이동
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
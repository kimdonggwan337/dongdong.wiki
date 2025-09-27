```
protected-mode yes  > 외부 네트워크 접근 여부 설정
port 16383      > 네트워크 서비스 포트 설정
tcp-backlog 511    > 대기 연결 요청
timeout 0               > 클라이언트 타임아웃 설정
tcp-keepalive 0            > 클라이언트가 죽었을때 redis 서버가 확인해서 클라이언트와의 접속 시간을 제거하는 시간 
daeminize no > 백그라운드 실행 yes, no
pidfile /var/run/redis_6379.pid               > redis pid 파일 경로 설정
loglevel notice        > 로그 레벨 설정
logfile "/home/redis/conf/redis.log"  > 로그 파일 경로
databases 16            > 레디스에서 제공하는 데이터 저장공간, 16개로 분리된 데이터 저장 공간을 사용


set-proc-title yes          >  프로세스 title 업데이트
proc-title-template "{title} {listen-addr} {server-mode}"  > 프로세스 타이틀 템플릿

locale-collate ""       > 문자열 정렬할 때 어떤 언어 규칙, 정렬규칙을 따를지 지정 > 운영체제 기본 로케일
stop-writes-on-bgsave-error yes > Redis 설정에서 백그라운드 RDB 저장 작업 실패 시 모든 쓰기 요청을 거부할지 여부 결정
rdbcompression yes > 메모리에 있는 데이터를 RDB 스냅샷 형태로 디스크에 저장 > LZF 알고리즘 사용 > 매우 빠른 압축/해제
rdbchecksum yes   > RDB 스냅샷 파일이 손상/변조되었는지 검증
dbfilename dump.rdb > RDB 스냅샷 파일 이름

rdb-del-sync-files no    >  동기화에 사용된 RDB 파일을 삭제 유무 설정
dir "/home/redis/conf" > 데이터 파일 저장 디렉터리
masterauth ejwhs@1234 > 마스터 패스워드 설정


replica-serve-stale-data yes  > 레플리카가 마스터와 연결이 끊겼을 때 클라이언트의 요청에 응답
replica-read-only yes         > 레플리카 조회 전용 여부 설정
(복제 서버에 임시 데이터를 저장하는데 사용할 수도 있습니다만, 복제 서버는 마스터와 재동기화를 하면 임시로 저장된 데이터는 지워집니다. 쓰기를 허용했을 경우 잘못된 클라이언트 구성으로 복제 서버를 마스터로 오인하여 쓰기를 할 수 도 있습니다.)



repl-diskless-sync no > 마스터가 RDB 파일을 디스크를 쓰지 않고 레플리카 서버에 소켓으로 전송( no > 디스크 사용)
repl-diskless-sync-delay 5 > 디스크리스 복제(diskless sync)를 시작하기 전에 기다리는 시간
repl-diskless-sync-max-replicas 0 > 디스크리스 복제 동시 지원 최대 레플리카 수 (0= 무제한)
repl-diskless-load disabled > 레플리카는 디스크리스 복제를 사용하지 않고 기존 디스크 기반 RDB 동기화만 허용
repl-disable-tcp-nodelay no > 


replica-priority 100 > 마스터가 다운되었을 때 복제 서버 중 하나를 선택해서 마스터로 승격, 서버 우선순위 지정 설정

requirepass ejwhs@1234          > redis 서버의 외부 네트워크 접근 시 사용 패스워드

maxmemory 100mb                    > 최대 메모리 용량 설정



lazyfree-lazy-eviction no > 
lazyfree-lazy-expire no
lazyfree-lazy-server-del no

replica-lazy-flush no

lazyfree-lazy-user-del no
lazyfree-lazy-user-flush no


disable-thp yes
appendonly no               > AOF 기능 사용 여부 설정

maxmemory-policy volatile-lru > 최대 메모리 도달 시 정책 설정, volatile-lru > 메모리 한도에 도달하면 TTL(time-To-Live) 설정된 키들 중 가장 오랫동안 사용되지 않은 키를 삭제합니다.
# volatile-lru -> 메모리 한도에 도달하면 TTL(Time-To-Live)이 설정된 키들 중 LRU 알고리즘에 의해 가장 오랫동안 사용되지 않은 키를 삭제
# volatile-lfu -> 메모리 한도에 도달하면 TTL(Time-To-Live)이 설정된 키들 중 사용 빈도가 가장 낮은 키를 삭제
# volatile-random -> 메모리 한도에 도달하면 TTL(Time-To-Live)이 설정된 키들 중 무작위로 선택된 키를 삭제
# volatile-ttl -> TTL(Time-To-Live)이 설정된 키들 중 TTL이 가자 ㅇ적게 남은 키를 우선적으로 삭제
# allkeys-lru -> LRU 알고리즘에 의해 키를 골라 삭제
# allkeys-lfu -> Evict any key using approximated LFU.
# allkeys-random -> Remove a random key, any key.
# noeviction -> 메모리 한도에 도달하면 모든 쓰기 요청 거부(기존 데이터 삭제 X)


appendfilename "appendonly.aof"        > AOF 파일명 지정
appenddirname "appendonlydir"         > AOF 디렉터리 지정

appendfsync everysec                > 
no-appendfsync-on-rewrite no

auto-aof-rewrite-percentage 100 > AOF 파일 재 작성하는 최소 크기 퍼센트 설정
auto-aof-rewrite-min-size 64mb  > AOF 파일 재 작성하는 최소 크기 설정

aof-load-truncated yes          > redis 시작 시 aof 파일을 메모리로 로드하는데 로드 중 파일이 깨지거나 잘 못되면,
yes로 설정 시 => 가능한 많은 데이터를 로드하고 관리자에게 알리기 위해 내용을 로그로 올리고 정상적으로 시작한다.
no로 설정 시 => 오류를 남기고 중단한다.

aof-use-rdb-preamble yes          > aof 파일을 재 작성할 때, RDB 파일 형식으로 작성

aof-timestamp-enabled no          > 

slowlog-log-slower-than 10000     > slow log는 실행 시간을 초과하는 쿼리들을 기록에 남긴다.
slowlog-max-len 128               > 설정 만큼 메모리 사용

latency-monitor-threshold 0        > 지연
notify-keyspace-events ""         > redis 키 변경 이벤트 클라이언드에게 알림 유무 설정


hash-max-listpack-entries 512     > 해시 데이터에서 ziplist 인코딩을 사용하여 저장할 데이터 개수를 지정한다. 
이 개수보다 많아지게 되면 hashtable 인코딩이 사용 된다.

hash-max-listpack-value 64

list-max-listpack-size -2
list-compress-depth 0

set-max-intset-entries 512
set-max-listpack-entries 128
set-max-listpack-value 64

zset-max-listpack-entries 128
zset-max-listpack-value 64

hll -sparse-max-bytes 3000


stream-node-max-bytes 4096
stream-node-max-entries 100

activerehashing yes

client-output-buffer-limit normal 0 0 0
client-output-buffer-limit replica 256mb 64mb 60
client-output-buffer-limit pubsub 32mb 8mb 60

hz 10
dynamic-hz yes

aof-rewrite-incremental-fsync yes
rdb-save-incremental-fsync yes

jemalloc-bg-thread yes

user default on #832c4ba99a58e4fb9a8c9816f42c70001ea0de5ab64a29ab92b42ab25e5a815a ~* &* +@all -@admin -flushall +config|get +config|set
user admin on #832c4ba99a58e4fb9a8c9816f42c70001ea0de5ab64a29ab92b42ab25e5a815a ~* &*  +@all


[maxmemory-policy]
라운드 로빈, 순환하면서 차례대로 공평하게 분배하는 알고리즘




```
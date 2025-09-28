```
General | 레디스의 가장 기본적인 설정들인 네트워크, 로그 및 프로세스 관련 설정을 할 수 있다.

port 16383 | 포트 설정
tcp-backlog 511 | 전체 연결 큐 의 크기 설정(클라이언트 연결 요청을 처리할 대기 큐 크기)
timeout 0 | 연결된 클라이언트의 대기 시간 설정을 초 단위로 설정. 해당 시간 동안 송수신이 발생하지 않으면 클라이언트의 연결 해제, 0 : 사용하지 않음
tcp-keepalive 0 | 클라이언트가 죽었을때 레디스 서버가 확인해서 클라이언트와의 접속을 제거하는 시간.
daeminize no | daemon으로 실행 여부
pidfile /var/run/redis.pid | daemon 실행시 pid가 저장될 파일 경로
loglevel notice | 인스턴스 동작 중에 출력하는 로그의 레벨을 지정 함. (debug/verbose,notice,warning 중에 선택 할 수 있음)
logfile "/home/redis/conf/redis.log" | 로그가 저장되는 경로와 파일명을 지정
databases 16 | 레디스에서 제공하는 논리적으로 분리된 데이터 저장공간. 16개로 분리된 데이터 저장 공간을 사용


Snapshotting | 레디스는 메모리의 데이터를 영구 저장하기 위하여 dump.rdb 파일에 메모리의 내용을 기록한다. 스냅샷 이벤트가 발생 하면 메모리의 내용을 dump.rdb에 저장한다.스냅샵 이벤트에 의해서 dump.rdb 파일에 저장 중에 오류(물리적 디스크 오류, 여유공간 부족등) 가 발생하면 레디스는 모든 쓰기 요청을 거부 한다.
save 900 1save 300 10save 60 10000 | 스냅샷 이벤트가 발생 하는 주기를 설정 한다. svae 단위시간(초) 키변경회수 로 저장한다.  save 300 10 (300초 또는 키 변경이 10개 발생하면 스냅샷 이벤트 발생)
stop-writes-on-bgsave-error yes | No : 스냅샷 요청에 의해서 dump.rdb에 내용을 저장하는 중에 쓰기 오류가 발생 할 경우에도, 쓰기 요청을 에러 없이 처리
rdbcompression yes | 스냅샷 파일을 저장할때 파일의 압축 여부를 설정(LZF 알고리즘 사용 > 매우 빠른 압축/해제)
rdbchecksum yes | 스냅 샷 파일을 저장할때 파일의 정합성을 검증하기 위한 체크섬의 사용 여부를 설정
dbfilename "dump.rdb" | 레디스의 dump 파일 이름 지정
dir "/home/redis/conf" | 레디스의 작업 디렉토리를 지정 한다. 레디스가 생성하는 파일의 기본 위치로 사용 됨 dump.rdb, aof 파일, 로그파일 등이 저장된다
Replication | 마스터 노드에서는 requirepass 부분만 설정하면 되고, 아래의 부분은 slave에서 설정 한다.
replica-serve-stale-data yes | 슬레이브 노드에서 마스터 노드에 대한 네트워크 연결이 끊어지거나, 마스터 노드의 전체 데이터를 복제 중일 때 슬레이브 노드로 들어오는 요청을 어떻게 처리 할지 결정yes : 슬레이브 노드에서 읽거나 쓰기 요청을 모두 처리 함no : 에러 메세지를 전달 함
replica-read-only yes | 슬레이브를 read-only로 운영 함. 쓰기 명령만 에러가 발생하고, slaveof나 config 같은 관리자 명령은 여전히 사용할 수 있다.
repl-diskless-sync no | RDB 파일을 디스크에 쓰기않고 직접 소켓으로 전송. 디스크 성능이 좋지 않을 경우 사용하도록 고안
repl-diskless-sync-delay 5 | repl-diskless-sync 설정 한 경우, 해당 값만큼 지연 시간 발생 후 슬레이브 노드에 전송
repl-ping-slave-period 10 | 마스터 서버와 동기화 주기
repl-timeout 60 | 마스터 서버와 복제 서버간에 연결이 끊겼다고 인식하는 시간
repl-disable-tcp-nodelay no |  
replica-priority 100 | 마스터 노드가 다운되었을 때, 슬레이브 노드들 중 다음 마스터의 우선 순위 될지 우선순위를 정함(숫자가 적을수록 우선순위가 높음)
LIMITS |  


maxmemory 100mb | 레디스 인스턴스가 데이터를 저장하기 위하여 사용할 메모리 크기를 지정
maxmemory-policy volatile-lru | 
레디스에서 저장한 데이터가 maxmemory를 넘을 경우, 메모리 정리를 어떻게 할지에 대한 정책 지정

volatile-lru : 만기시각이 설정된 key 들 중에서 LRU algorithm 에 의해 key 를 골라 삭제
allkeys-lru : LRU algorithm 에 의해 key 를 골라 삭제
volatile-random : 만기시각이 설정된 key 들 중에서 랜덤하게 key 를 골라 삭제
allkeys-random : 랜덤하게 key 를 골라 삭제volatile-ttl : 만기시각이 설정된 key 들 중에서 만기시각이 가장 가까운 key 를 골라 삭제
noeviction : 어떤 key도 삭제하지 않고 error on write operations 를 돌려준다.


APPEND ONLY FILE | Redis에서 데이터 영속성을 확보하기 위해 "모든 쓰기 명령을 로그에 기록"하는 방식
appendonly no | AOF 기능의 사용 여부를 설정 한다.
appendfilename "appendonly.aof" | AOF파일명을 지정 함. 필요 시 경로까지 설정해 줄 수 있다.
appendfsync everysec | 데이터를 dump.rdb 또는 AOF 파일에 쓸 때, fsync() 함수를 이용해서 버퍼의 내용을 디스크에 즉시 기록하도록 할지 여부를 결정everysec : 매 초마다 fsync() 함수를 호출, 레디스의 기본 설정no : fsync() 함수를 호출 하지 않음always : 각 명령어를 AOF 파일에 기록하고 나서 항상 fsync()함수를 호출
no-appendfsync-on-rewrite no | appendfsync 값이 always나 everysec으로 되어 있을 경우, 대량의 AOF 또는 스냅샷을 쓸 때, 디스크의 성능에 따라서 몇 초에서 몇 분이 걸려서 성능 이슈가 발생, 이때 fsync() 함수 호출 여부 결정no : 기존대로 fsync()함수를 호출yes :  fsync()를 사용하지 않는다.
auto-aof-rewrite-percentage 100 | AOF 파일의 재 작성 시점을 결정.  auto-aof-rewrite-min-size 값을 넘어서 재 작성 된 후, AOF 파일 크기가 해당값 퍼센트만큼 증가하면 다시쓰기를 함
auto-aof-rewrite-min-size 64mb | AOF 파일 크기가 파라미터에서 설정한 값 이상이 되어야 다시쓰기를 함, 이후 부터 auto-aof-rewrite-percentage 값 적용
aof-load-truncated yes | 레디스 시작 시 AOF 파일을 메모리로 로드할 때 AOF 파일 끝이 잘린 경우yes: 레디스는 가능한 많은 데이터를 로드하고 관리자에게 알리기 위해 관련 내용을 로그에 남김, 레디스는 정상적으로 시작no: 레디스는 오류를 남기고 중단, 이 경우 "redis-check-aof" 유틸리티를 사용하여 AOF 파일을 수정
SLOW LOG | 레디스의 데이터 처리는 모두 레디스 명령어에 기반을 한다. 즉, 레디스에서의 쿼리는 데이터 처리 명령어와 같다. 슬로우 쿼리는 느리게 수행되는 명령어를 뜻한다.
slowlog-log-slower-than 10000 | 슬로우 쿼리 수행 시간을 지정, 단위는 마이크로 초(1/1000000)지정한 시간보다 오래 걸리는 명령들은 slowlog-max-len 설정에 지정된 개수만큼 메모리에 저장, 레디스가 재 기동되면 슬로우 로그는 삭제slowlog-max-len값보다 많은 슬로우 로그가 생성되면 가장 오래된 슬로우 로그를 제거하고 새로운 슬로우 로그를 추가
slowlog-max-len 128 | 슬로우 로그의 최대 개수 지정


LATENCY MONITOR | Latency Monitor : 시간을 millisecond로 설정해서, 레디스 서버에서 실행되는 명령/오퍼레이션의 수행시간이 설정한 시간 이상이면 기록해서 분석할 수 있는 레디스 서버 성능 분석 도구
latency-monitor-threshold 0 | 단위 : millisecond1 이상 : Latency Monitor 활성화0 : Latency Monitor 비활성화


ADVANCED CONFIG | 사용이유 : 메모리를 최대한 적게 사용하기 위해 데이터의 타입이나 길이에 따라 다른 인코딩 방식을 사용한다.
hash-max-listpack-entries 512 | 해시 데이터에서 listpack 인코딩을 사용하여 저장할 데이터 개수를 지정한다. 이 개수보다 많아지게 되면 hashtable 인코딩이 사용 된다.
hash-max-listpack-value 64 | 해시 데이터에서 listpack 인코딩을 사용하여 저장할 데이터의 크기를 지정한다. 이 크기보다 커지게 되면 hashtable 인코딩이 사용(64Byte)
list-max-listpack-size -2 | 리스트 데이터에서 listpack 인코딩을 사용하여 저장할 메모리 크기를 지정, 메모리 크기보다 많아지게 되면 linkedlist인코딩이 사용(-2 = 8KB, -4 = 32KB)
set-max-intset-entries 512 | set 데이터에서 intset 인코딩을 사용하여 저장할 데이터 개수를 지정한다. 이 개수보다 많아지게 되면 hashtable 인코딩이 사용 된다.
set-max-listpack-entries 128 | 정렬된 set 데이터에서 listpack 인코딩을 사용하여 저장할 데이터의 개수를 지정한다. 이 개수보다 커지게 되면 skiplist 인코딩이 사용 된다.
set-max-listpack-value 64 | 정렬된 set 데이터에서 listpack 인코딩을 사용하여 저장할 데이터의 크기를 지정한다. 이 크기보다 커지게 되면 skiplist 인코딩이 사용 된다.
hll-sparse-max-bytes 3000 | HyperLog의 sparse representation 한계. 이 값을 넘으면 dense representation이 적용 됨. dense representation이 더 효율적이 되는 한계점인 16,000 이상의 값 부여는 무의미CPU 사용률보다 메모리 공간 효율성이 더 중요할 경우 10,000정도의 값을 부여할 수 있음
activerehashing yes | no: 레디스 기본 옵션인 lazy rehashing 기능 사용yes: 실시간 요구사항이 존재하고 지속적으로 메모리 자원을 최적화해야 할 경우 사용(1초당 1millisecond의 CPU 타임을 해시 테이블 재계산에 할당)
client-output-buffer-limit normal 0 0 0 | 레디스 인스턴스는 일반 클라이언트와 슬레이브 노드 두개의 종류가 있고, 클라이언트로 데이터를 전송하기 위하여 버퍼를 생성슬레이브 노드는 마스터 노드의 전체 데이터 셋을 네트워크를 통해서 전송하기 위하여 큰 용량의 버퍼가 필요hard limit은 지정한 값 버퍼가 늘어나게 되면 클라이언트 연결을 해제 한다.soft limit은 시간을 보조 인자로 가지게 된다. 크기와 시간을 설정 후 해당 크기 까지 늘어난 후 설정 한 시간을 초과 할 경우 클라이언트 연결을 해제 한다.normal : 레디스 명령을 송수신하기 위한 클라이언트 연결replica : 복제를 위한 슬레이브 연결 또는 monitor 명령을 수행 중인 클라이언트 연결pubsub : 레디스 명령을 송수신 하기 위한 클라이언트 중에서  pub/sub 명령을 수행 중인 연결normal 0 0 0  : 버퍼의 크기에 상관없이 클라이언트 연결을 해제 하지 않는다.
client-output-buffer-limit replica 256mb 64mb 60 | replica 256MB 64MB 60 : 슬레이브 노드를 위한 버퍼 크기가 256M까지 늘어나거나, 64M까지 늘어난 후 60초간 해당 상태가 지속되면 연결을 해제 함.
client-output-buffer-limit pubsub 32mb 8mb 60 | pubsub 32MB 8MB 60 : pub/sub 명령을 위한 버퍼 크기가 32B 까지 늘어나거나, 8M까지 늘어난 후 60초간 상태가 지속되면 연결을 해제 함
hz 10 | Redis 백그라운드 타스크 실행 주기0~500사이의 값을 부여할 수 있음더 높은 숫자는 Redis의 반응 시간을 줄여주지만 CPU를 더 많이 점유하게 됨 (최대 100까지를 권장)
aof-rewrite-incremental-fsync yes | "yes"로 지정 시, AOF 파일 기록을 위한 Redis child 프로세스가 fsync( )를 활용 데이터를 32 MB 단위로 전송 반영 함

```
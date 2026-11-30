# vm-inventory simple v4 (심플 버전)

simple v3 에서 **실행할 때마다 값이 달라지는 수집**과 **같은 내용을 두 번 모으는 수집**을 정리한 Amazon Linux 전용 수집 스크립트입니다.
옵션·모듈·결과 파일 이름은 v3 와 같고 새 기능은 없습니다. 마스킹·해시를 하지 않는 심플판이며, 조회만 합니다.

## 반드시 읽을 주의
- **마스킹·해시를 하지 않습니다. 결과 파일에 비밀번호·키·토큰이 평문으로 남을 수 있습니다.** (cron, systemd 유닛, fstab, 프록시·네트워크 설정(psk 포함), 프로세스 명령줄, docker ps, 사용자 dotfile 등)
- 결과는 0700 폴더 / 0600 압축으로 만듭니다. 회수 후 안전한 곳에 보관하고, 외부에 공유하기 전에 직접 확인하십시오.
- Amazon Linux(2 / 2023) 전용입니다. /etc/os-release 의 ID 가 amzn 이 아니면 rc 1 로 거부합니다.

## 사용법
```
sudo ./run_all_simple_v4.sh [-o 결과경로]                 # 기본 /tmp
sudo ./run_all_simple_v4.sh --only 05,10                  # 고른 모듈만 (00_summary 는 항상 마지막에 실행)
sudo ./run_all_simple_v4.sh --skip 03,08                  # 고른 모듈 제외 (summary 도 뺄 수 있음)
./run_all_simple_v4.sh --list                             # 모듈 목록 (root 불필요)
sudo ./run_all_simple_v4.sh --conn-watch 시간 간격초 -o /var/tmp/inv   # 연결 정보만 주기 누적 (09 모듈 실행)
sudo ./scripts/05_accounts_simple_v4.sh -o /var/tmp/inv   # 모듈 단독
```
옵션: `--with-du --deep --users u1,u2 --users-all --users-max N --home-depth N(1~3) --no-users --module-timeout 초(1~999999) --out-dir 폴더 -h --version`

## 읽기 전용 원칙 (v3 와 같음)
- 조회만 합니다(설치·서비스·설정·cron 변경 없음). 쓰는 곳은 결과 폴더뿐입니다.
- nice 19 / ionice idle, 명령마다 timeout(기본 30초), 모듈당 3600초, 여유 공간 200MB 미만이면 중단.
- /etc/shadow 와 프로세스 환경 변수는 수집하지 않습니다. 사용자 dotfile 은 링크·특수 파일·256KB 초과면 읽지 않습니다(dd iflag=nofollow).

## v3 에서 바꾼 것 (자세한 근거·v9 비교 영향은 검증보고서_simple_v4.md)
**실행마다 달라지는 값 - 수집하지 않음**
- 01 `uptime`(요약의 "가동 시간" 한 줄로 대체), `chronyc -n tracking`(동기 여부는 timedatectl 에 있음)
- 02 `cat /proc/loadavg`(요약의 "부하" 한 줄로 이동), `free -h`(총량은 /proc/meminfo, 현재 사용량은 요약), `vmstat 2 5`(10초 표본), CPU·메모리 상위 20개 프로세스 2개
- 03 `/proc/diskstats`(누적 카운터), `iostat -xz 2 2`(4초 표본)
- 04 `cat /proc/sys/fs/file-max /proc/sys/fs/file-nr`(file-nr 은 순간값, file-max 는 sysctl 과 중복)
- 05 `lastlog`(마지막 로그인 시각)

**중복 수집 - 한 곳으로**
- 리스닝 포트: 08 `ss -tulpn` 만 남김(비교 스크립트 v9 가 사용). 09 단발 수집의 LISTEN 은 뺌(`--conn-watch` 로그에는 시계열이라 그대로 기록)
- OOM 이력: 02 `dmesg` 만 남김(요약의 OOM 건수와 같은 출처). `journalctl -k` 쪽은 뺌
- SELinux: `sestatus` 만 남김(v9 가 사용, Current mode 포함). `getenforce` 는 뺌
- MAC 주소: 07 `ip addr` 에 있으므로 08 `ip -br link` 는 뺌
- tmpfs 용량: 03 `df -hT` 에 있으므로 02 `df -h -t tmpfs` 는 뺌
- sysctl 일부 값: 04_sysctl_all 에 전부 있으므로 02 `sysctl vm.*` 4개, 04 `sysctl net.core.somaxconn …` 은 뺌

**실행 시점 값 표시(라벨)**
- 00_summary 에 "조사 시각·가동 시간·부하·메모리 available·swap used·디스크 사용량·리스닝·OOM 은 실행 시점 값 - 서버 간 비교 대상 아님" 줄을 넣었습니다(현재 상태 점검용 값은 요약에 모음).
- 09 결과 첫 섹션 제목에 `[실행 시점 값]` 표시.

남긴 변동값과 이유: `who -b`(부팅 시각 1줄, 재부팅 전까지 바뀌지 않음), `df -hT`·`df -i`·`/var/log` 용량(용량·inode 고갈 점검), 09 ESTABLISHED·연결 상대(모듈의 목적), 08 `ps --forest`·06 `list-timers`·04 sysctl 전체·02 sar(리더 지시로 유지, v9 가 정규화해 비교).

## 결과
`<경로>/inventory_simple_v4_<호스트>_<시각>/` 와 같은 이름의 .tar.gz. 모듈별 상태는 `00_run_status_simple_v4.txt`. 실패·시간 초과가 있으면 rc 1, 중단하면 rc 130.
02 모듈은 vmstat 를 빼서 약 10초, 03 은 iostat 를 빼서 약 4초 빨라집니다.
사용 후 결과를 회수하고 화면 마지막의 `[정리]` 명령으로 삭제하십시오.

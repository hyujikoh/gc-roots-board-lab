# 04. 4장 진단 도구를 실제로 어디에 썼나

『JVM 밑바닥까지 파헤치기』 4장(가상 머신 성능 모니터링과 문제 해결 도구)의 도구들을 이 실험에서 **실제로 어떤 명령으로 돌렸고, 그 출력이 어떤 관측을 검증했는지** 를 정리한다.
여기 적힌 출력은 모두 `results/` 에 남은 실제 파일에서 옮긴 것이다. 돌리지 않은 도구는 "미사용" 으로 두고, 돌린다면 어떤 명령인지만 적는다.

- 대상: `scripts/run-docker.sh g1` 로 띄운 컨테이너 (`--cpus=2 --memory=2g`, 힙 1GB, Temurin 21.0.12)
- 근거 파일: `results/g1/default/` 의 `machine.txt`, `histogram-mid.txt`, `threads-mid.txt`, `dump-mid.hprof`, `gc.log`, `rec.jfr`

## 한눈에 보기

| 4장 도구 | 이 실험에서 | 실제 명령 | 검증한 것 | 근거 |
|---|---|---|---|---|
| `jps` (4.2.1) | 대체 | `jcmd -l` | 컨테이너 안 JVM PID 식별 (pid=7) | `dump.sh` 출력 |
| `jstat` (4.2.2) | **미사용** | — | (GC 로그로 대체) | — |
| `jinfo` (4.2.3) | 대체 | `java -XshowSettings:system -version`, `java -XX:+PrintFlagsFinal -version` | JVM 이 cgroup 제한(CPU 2, 메모리 2G)을 인식, GC 스레드 수 | `machine.txt` |
| `jmap` (4.2.4) | 대체 | `jcmd <pid> GC.class_histogram`, `jcmd <pid> GC.heap_dump` | 부하 후 `Post` 인스턴스 0개, 힙 상위 = H2 테이블 / **jcmd 가 Full GC 를 강제함** | `histogram-mid.txt`, `dump-mid.hprof`, `gc.log` |
| `jhat` (4.2.5) | 제거됨 (JDK 9) | → Eclipse MAT | 미실행 | — |
| `jstack` (4.2.6) | 대체 | `jcmd <pid> Thread.print` | 톰캣 워커 풀 축소, GC 스레드 CPU 누적 | `threads-mid.txt` |
| GC 로그 (3장·4장 전제) | **주력** | `-Xlog:gc*,safepoint:file=...` + `grep`/`awk` | 모든 정지·주기·할당 대기 수치 | `gc.log`, `summarize-gc.sh` |
| JHSDB / JConsole / VisualVM (4.3) | 미사용 | — | — | — |
| JFR + JMC (4.3.4) | 녹화만 | `-XX:StartFlightRecording:settings=profile,path-to-gc-roots=true` | 미분석 | `rec.jfr` (29MB) |
| HSDIS / JITWatch (4.4) | 해당 없음 | — | — | — |

요약: **책의 개별 도구(jps/jmap/jstack/jinfo)는 전부 `jcmd` 하나로 대체했고, 핵심 관측은 도구가 아니라 GC 로그에서 나왔다.** `jstat` 과 GUI 도구는 쓰지 않았다.

---

## 4.2.1 jps → `jcmd -l`

```bash
docker exec gc-lab jcmd -l          # scripts/dump.sh 안
```
```
[dump] (docker gc-lab) pid=7 -> .../results/g1/default
```

컨테이너 안에서는 JVM 이 PID 1 근처로 뜨고(`--init` 을 썼으므로 7), 호스트의 `jps` 로는 보이지 않는다. **컨테이너 JVM 은 컨테이너 안의 도구로 봐야 한다** — 이미지를 JRE 가 아닌 JDK(`eclipse-temurin:21`)로 고른 이유.

## 4.2.2 jstat — 미사용

GC 로그를 `-Xlog:gc*` 로 전부 남겼기 때문에 쓰지 않았다. 차이는 이렇다.

| | jstat | GC 로그 |
|---|---|---|
| 형태 | N초마다 영역 점유율·누적 GC 횟수/시간 샘플 | GC 한 건마다 원인·단계·전후 크기·시간 |
| 붙이는 시점 | 실행 중 아무 때나 | 기동 옵션으로 미리 |
| 이번 실험에서 필요했던 것 | — | 단계별(`Evacuate Collection Set`), safepoint, Allocation Stall — **jstat 으로는 안 보임** |

실행 중인 서버에 옵션 없이 붙어야 하는 운영 상황이면 jstat 이 먼저다. 돌려볼 명령:

```bash
docker exec gc-lab jstat -gcutil 7 1000        # 1초마다 S0 S1 E O M CCS YGC YGCT FGC FGCT CGC CGCT GCT
docker exec gc-lab jstat -gccause 7 1000       # + 마지막 GC 원인
```

## 4.2.3 jinfo → `-XshowSettings:system`, `-XX:+PrintFlagsFinal`

```bash
docker run --rm --cpus=2 --memory=2g --entrypoint java gc-roots-board-lab -XshowSettings:system -version
docker run --rm --cpus=2 --memory=2g --entrypoint java gc-roots-board-lab -XX:+UseG1GC -XX:+PrintFlagsFinal -version | grep -E 'ParallelGCThreads|ConcGCThreads'
```
```
Provider: cgroupv2
Effective CPU Count: 2
CPU Quota: 200000us
Memory Limit: 2.00G
---
ConcGCThreads=1
ParallelGCThreads=2
```

**검증한 것**: JVM 이 호스트(M4 10코어/32GB)가 아니라 컨테이너 제한을 보고 GC 스레드를 2개(정지 중), 1개(동시)로 잡았다. 이 숫자가 결과 해석의 전제다 — G1 동시 표시 평균 392ms, ZGC Allocation Stall 이 모두 `ConcGCThreads=1` 에서 나온 값이다. 컬렉터마다 다르게 잡힌다는 것도 여기서 확인했다(Shenandoah 는 `ParallelGCThreads=1`).

`jinfo` 는 **떠 있는** JVM 의 플래그를 보는 도구라, 실제 실행 중인 값과 대조하려면:
```bash
docker exec gc-lab jcmd 7 VM.flags          # jinfo -flags 에 해당
docker exec gc-lab jcmd 7 VM.system_properties
```

## 4.2.4 jmap → `jcmd GC.class_histogram`, `jcmd GC.heap_dump`

```bash
docker exec gc-lab jcmd 7 GC.class_histogram > histogram-mid.txt       # jmap -histo:live 에 해당
docker exec gc-lab jcmd 7 GC.heap_dump -all=false /lab/results/g1/default/dump-mid.hprof   # jmap -dump:live
```
```
 num     #instances         #bytes  class name
   1:        267786      225794584  [B
   2:        181935        4366440  java.lang.String
   3:         83398        3338128  [Lorg.h2.value.Value;
   4:         82788        3311520  org.h2.value.ValueClob
   ...
Total       1609212      273792384
---
Heap dump file created [317036059 bytes in 0.334 secs]
```

**검증한 것 1 — 살아있는 힙의 정체**: 살아있는 274MB 중 `[B` 226MB 와 `org.h2.*` 가 대부분. 초기 1만 건 + 부하 중 작성 7.3만 건의 게시글 본문이 H2 인메모리 테이블에 들어 있는 것이다. G1 구세대 262 리전이 "누수" 가 아니라 **원래 오래 살아야 할 데이터**임을 여기서 확인했다 (3회차 토론 질문 1).

**검증한 것 2 — `Post` 엔티티는 남지 않는다**:
```bash
grep -E 'gcroots\.post\.Post( |$)' histogram-mid.txt     # → 결과 없음
grep gcroots histogram-mid.txt                            # → PostService, PostController 등 빈 1개씩만
```
요청 처리 중 수만 개 만들어진 `Post` 가 하나도 없고, 스프링 빈만 1개씩 남아 있다. 가설 2("요청 중 엔티티는 요청이 끝나면 죽는다")의 **정황 증거**. 단, 이 히스토그램은 부하 종료 약 9분 뒤(08:18 UTC, 부하는 08:06~08:09)에 뜬 것이라 "부하 중에 어떤 루트에 매달려 있었나" 는 보여주지 못한다 — 그건 부하 중 덤프 + MAT 의 몫.

**검증한 것 3 — 도구가 GC 를 일으킨다** (이번 실험에서 가장 쓸모 있었던 발견):
```bash
grep -E "Heap Inspection|Heap Dump Initiated|HeapDumper" gc.log
```
```
GC(834) Pause Full (Heap Inspection Initiated GC) 420M->261M(1024M) 165.751ms
Safepoint "GC_HeapInspection" ... At safepoint: 199217583 ns
GC(835) Pause Full (Heap Dump Initiated GC) 261M->261M(1024M) 45.125ms
Safepoint "HeapDumper" ... At safepoint: 330373333 ns
```
`jmap -histo:live` / `-dump:live` 와 같은 동작이라 **살아있는 객체만 세기 위해 먼저 Full GC 를 돌린다.** 히스토그램 한 번에 199ms, 덤프 한 번에 45ms + 330ms 를 세웠다. 이 두 건이 처음엔 G1 의 "최대 정지" 로 잡혀 결과를 오염시켰다. 조치:
- `dump.sh` 를 `GC.class_histogram -all`, `GC.heap_dump -all=true` 로 변경 (Full GC 없이, 쓰레기 포함)
- `summarize-gc.sh` 가 `Heap Inspection/Dump Initiated` 를 별도 집계하고 통계에서 제외
- 운영 체크리스트: 덤프는 STW 이고, 기본 옵션이면 그 앞에 Full GC 가 하나 더 붙는다 (3회차 토론 질문 7)

## 4.2.5 jhat → Eclipse MAT (미실행)

`jhat` 은 JDK 9 에서 제거됐다. `dump-mid.hprof`(317MB)를 MAT 로 열어 볼 것:
- Histogram → `PostService` → Path to GC Roots (exclude weak/soft) — 가설 1 "빈은 루트가 아니다"
- Dominator Tree 상위, Shallow vs Retained — 3회차 토론 질문 3
- 누수 경로는 `leak-static` 부하 중 덤프가 필요 (BACKLOG 2번)

## 4.2.6 jstack → `jcmd Thread.print`

```bash
docker exec gc-lab jcmd 7 Thread.print > threads-mid.txt
grep -c '^"' threads-mid.txt
grep -oE 'java.lang.Thread.State: [A-Z_]+' threads-mid.txt | sort | uniq -c
```
```
38 threads   (그중 VM 내부 스레드 8개는 Java 상태가 없음)
  12 RUNNABLE
   6 TIMED_WAITING
  12 WAITING
---
"http-nio-8080-exec-15" ... cpu=5788.19ms elapsed=752.30s ... WAITING (parking)
"GC Thread#1" ... cpu=2805.57ms elapsed=1338.15s
"G1 Conc#0"   ... cpu=13506.12ms elapsed=1338.15s
```

**검증한 것**:
- 톰캣 워커(`http-nio-8080-exec-*`) 10개만 남았고 전부 `WAITING (parking)` — 작업 큐에서 대기 중. 부하 중 VU 50 에 맞춰 늘었던 풀이 유휴 후 줄어든 것. 각 워커의 `elapsed=752s` 는 JVM 기동 1,338초 중 부하 시작 무렵 생성됐다는 뜻.
- `G1 Conc#0`(동시 표시 스레드, `ConcGCThreads=1`) 가 CPU 13.5초, `GC Thread#1`(정지 중 이주) 이 2.8초를 썼다. 22분 중 부하 3분에 몰렸다고 보면, **2코어 중 상당 부분을 GC 가 앱과 나눠 썼다**. safepoint 도달 대기가 길었던 배경.

**한계**: 1회만 떴다. 스레드가 "막혀 있는지" 는 여러 장을 비교해야 알 수 있다 (3회차 토론 질문 4).
```bash
for i in 1 2 3 4 5; do docker exec gc-lab jcmd 7 Thread.print > threads-$i.txt; sleep 3; done
```

## GC 로그 — 핵심 관측의 출처

4장 도구는 아니지만, README 의 결론은 전부 여기서 나왔다. 기동 옵션:

```
-Xlog:gc*,safepoint:file=results/<c>/<p>/gc.log:time,uptime,level,tags
```

README 의 각 주장과 그걸 뽑은 실제 명령:

| 관측 | 명령 | 결과 |
|---|---|---|
| G1 한 Young GC 의 98% 가 이주 | `grep "GC(300)" gc.log \| grep gc,phases` | `Evacuate Collection Set: 61.84ms` / 총 63.1ms |
| G1 주기가 로그 순서대로 돈다 | `grep -E "GC\(3[0-9]{2}\) Pause" gc.log` | Concurrent Start → Remark → Cleanup → Prepare Mixed → Mixed |
| G1 주기 횟수·동시 표시 시간 | `grep -E "Concurrent Mark Cycle [0-9]" gc.log \| awk ...` | 145회, 평균 392ms |
| 누수 시 G1 구세대 증가 | `grep "Old regions" gc.log \| sed -n '1p;$p'` | 2→2 … 634→635 (default 는 262) |
| 정지 합계·최대·평균 | `scripts/summarize-gc.sh --all` | README 표 |
| safepoint 도달 대기 | `grep "\[safepoint" gc.log \| sed 's/.*Reaching safepoint: \([0-9]*\).*/\1/' \| awk '{s+=$1} END{print s/1e6}'` | Shenandoah 8.2s, ZGC 7.4s, ZGC-gen 17.1s |
| Shenandoah Net vs Gross 정지 | `grep gc,stats gc.log \| tail -80` | Init Update Refs Net 0.16ms / Gross 최대 902ms |
| Shenandoah Pacing | 같은 `[gc,stats]` 의 `Pacing` 줄 | 988s (leak-static 1,364s) |
| ZGC Allocation Stall 합계 | `grep "\] Allocation Stall (" gc.log \| awk '{v=$NF; sub(/ms/,"",v); s+=v} END{print s/1000}'` (`Garbage Collection (Allocation Stall) 680M->492M` 같은 주기 줄이 섞이면 힙 크기까지 더해지므로 제외) | 1,289s (leak-static 1,836s) |
| ZGC 주기 트리거 | `grep "Garbage Collection (" gc.log \| sed ... \| sort \| uniq -c` | 672회 중 Allocation Stall 638 |
| ZGC-gen Minor/Major | `grep -E "(Minor\|Major) Collection \(" gc.log \| ... \| uniq -c` | Minor 631 / Major 35 |
| 도구 유발 Full GC | `grep "Heap Inspection\|Heap Dump Initiated" gc.log` | 위 4.2.4 |

## 4.3 GUI 도구

| 도구 | 상태 | 이 실험에서 쓸 곳 |
|---|---|---|
| JHSDB | 미사용 | 특정 객체가 힙의 어느 리전에 있는지 확인 |
| JConsole / VisualVM | 미사용 | 컨테이너 JMX 포트를 열어야 함. 추이 관찰은 GC 로그로 충분했음 |
| **JFR + JMC** | **녹화만 함** | 모든 실행이 `rec.jfr` 을 남김. `path-to-gc-roots=true` 라 덤프 없이 루트 경로 확인 가능 |

JFR 을 GUI 없이 보는 명령 (JDK 에 포함):
```bash
jfr summary results/g1/leak-static/rec.jfr
jfr print --events jdk.OldObjectSample results/g1/leak-static/rec.jfr | less     # 오래 산 객체 + 루트 경로
jfr print --events jdk.GarbageCollection,jdk.GCPhasePause results/g1/default/rec.jfr
jfr print --events jdk.ZAllocationStall results/zgc/default/rec.jfr
```

## 4.4 HotSpot 플러그인 (HSDIS, JITWatch)

JIT 결과 기계어를 보는 도구라 GC 실험과는 무관. 5장 5.2.8(안전 지점 없는 `int` 카운터 루프)을 재현한다면 여기서 쓸 수 있다.

---

## 아직 검증 안 된 것과 실행할 명령

| 항목 | 명령 | 닫히는 것 |
|---|---|---|
| jstat 로 부하 중 추이 | `docker exec gc-lab jstat -gcutil 7 1000` | 4.2.2 실습 |
| jcmd 가용 명령 | `docker exec gc-lab jcmd 7 help` | 3회차 필수 과제 |
| 실행 중 플래그 | `docker exec gc-lab jcmd 7 VM.flags` | 4.2.3 실습 |
| 힙 밖 메모리 | 기동 옵션 `-XX:NativeMemoryTracking=summary` + `jcmd 7 VM.native_memory summary` | 토론 질문 6 |
| 연속 스레드 덤프 | 위 4.2.6 의 루프 | 토론 질문 4 |
| MAT 루트 경로 | `dump-mid.hprof` 열기 | 가설 1·2, 토론 질문 3 |
| JFR OldObjectSample | 위 4.3 의 `jfr print` | 가설 3 (덤프 없이) |

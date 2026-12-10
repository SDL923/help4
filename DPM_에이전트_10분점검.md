# DPM 운영 에이전트 — 10분 점검

## 1. 개요

| 항목 | 내용 |
|---|---|
| 역할 | 10분마다 Airflow 상태를 확인하고, 새 이상이 있을 때만 에이전트 루프를 호출 |
| 판단 | 전부 규칙(코드). LLM 사용 안 함 |
| 실행 | AIP 노트북, APScheduler (10분 간격) |
| 데이터 | Airflow REST API (`/api/v1/...`) |
| 저장 | 공유 DB (대시보드와 함께 사용) |

대부분의 점검은 "새 이상 없음"으로 끝나며, 이때는 API 조회 몇 건과 점검 기록 한 행 추가만 일어난다.

---

## 2. 한 번의 점검 흐름

```
① 조회        Airflow API에서 필요한 범위만 가져옴
② 규칙 판정    실패 · 재시도 · 시작 안 됨 감지
③ 해소 확인    열려 있는 이벤트가 풀렸는지 확인
④ 중복 확인    이미 처리한 이벤트는 건너뜀
⑤ 호출        새 이벤트마다 에이전트 루프 호출 (원인 조사 + 메일)
⑥ 기록        점검 결과 한 행 추가 (시각, 성공·실패, 감지 이벤트 수)
```

---

## 3. ① 조회

매번 전체 이력을 가져오지 않고 아래 범위만 조회한다.

| 조회 대상 | 용도 |
|---|---|
| 마지막 점검 이후 끝난 task (failed, up_for_retry, success) | 실패·재시도 감지, 해소 확인 |
| DAG별 다음 실행 예정 시각 | 시작 안 됨 감지 |
| 열린 이벤트에 해당하는 run·task의 현재 상태 | 해소 확인 |

- 다음 조회의 기준은 점검 기록 테이블에서 "가장 최근에 성공한 점검의 시각"을 쓴다.
- 예정 시각은 DAG 정보의 다음 실행 생성 시각(`next_dagrun_create_after`)을 기준으로 한다. (실제 필드는 사내 Airflow에서 확인 필요)

---

## 4. ② 규칙 판정

### 4.1 규칙 목록

| 규칙 | 조건 | 알림 |
|---|---|---|
| 최종 실패 | task 상태가 `failed` | 항상 알림 |
| 재시도 | task 상태가 `up_for_retry` | 원인 보고 판단 (4.2) |
| 시작 안 됨 | 예정 시각 + 1시간이 지났는데 run이 없음 | 알림 |

**1차에서 제외**: 너무 오래 걸림. 데이터 양에 따라 원래 오래 걸릴 수 있어서 기준을 정하기 어렵다.

### 4.2 재시도: 원인 보고 판단

재시도가 감지되면 실패한 그 시도의 로그를 판별(5장)하고, 유형에 따라 알릴지 정한다.

| 유형 | 판단 | 이유 |
|---|---|---|
| 메모리 부족 | 지금 알림 | 같은 데이터면 재시도해도 같은 메모리를 씀 |
| 실행 시간 초과 | 지금 알림 | 재시도하면 같은 시간을 또 낭비 |
| 코드·데이터 오류 | 지금 알림 | 코드·데이터가 안 바뀌면 똑같이 실패 |
| 파드 시작 실패 | 지금 알림 | 이미지·설정 문제가 대부분 |
| 미분류 | 지금 알림 | 모르면 사람이 보는 게 안전 |
| 외부 연결 오류 | 대기 | 일시적인 문제가 많음 |
| 축출·노드 문제 | 대기 | 다른 노드에서 성공할 수 있음 |
| 외부 요인 중단 | 대기 | 일시적인 중단 |
| 입력 데이터 없음 | 대기 | 데이터가 늦게 들어오는 경우 |

- "대기"는 알리지 않을 뿐 판별 결과는 저장한다. 재시도가 모두 실패하면 최종 실패로 알림이 간다.
- 유형별 판단은 설정 파일로 관리한다.

---

## 5. 로그 판별

기존 "DPM 종료 사유 판별 로직"을 그대로 쓴다. 점검이 이미 대상 task와 시도 번호를 정해서 넘기므로, 원래 로직의 "1. 대상 시도 고르기"는 건너뛰고 "2. 시도별 로그 가져오기"부터 실행한다.

```
classify(dag_id, run_id, task_id, try_number)
  2. 시도별 로그 가져오기   logs API
  3. 전처리                [base] → 파드 출력 / 나머지 → Airflow 줄
  Q1. 쿠버네티스가 멈췄나?   메모리 부족 / 축출·노드 문제 / 파드 시작 실패
  Q2. Airflow가 멈췄나?     실행 시간 초과 / 외부 요인 중단
  Q3-a. 파이썬 예외?        외부 연결 오류 / 입력 데이터 없음 / 코드·데이터 오류
  Q3-b. 다른 에러 문구?     외부 연결 오류 / 코드·데이터 오류
  미분류                   파드 출력 마지막 줄, 로그 끝 50줄 보관
  → 판별 결과 테이블에 시도당 1행 저장
```

- 이미 판정한 시도는 다시 판정하지 않는다.
- 판별은 에이전트만 하고, 대시보드는 저장된 결과를 읽기만 한다.

### 판별 시점

| 감지 상황 | 판별 대상 |
|---|---|
| 재시도 감지 | 실패한 그 시도 |
| 최종 실패 감지 | 마지막 시도 (이전 시도는 재시도 감지 때 판별됨) |
| 성공했는데 try > 1 이고 이전 시도가 판별 안 됨 | 판별 안 된 이전 시도 전부 (알림 없음) |

세 번째는 에이전트가 꺼져 있던 사이에 재시도 후 성공한 경우를 메우기 위한 것이다. 대시보드에 원인이 빠지지 않게 한다.

---

## 6. ③ 해소 확인

알림을 보낸 이벤트가 정상으로 돌아오면 짧은 해소 메일을 보낸다. LLM 없이 정해진 문구로 보낸다.

| 열린 이벤트 | 해소 조건 | 해소 메일 예시 |
|---|---|---|
| 시작 안 됨 | 해당 run이 생성됨 | [DPM] PBEQ 시작됨 — 예정 09:00, 70분 지연 후 10:10 시작 |
| 재시도 (지금 알림 건) | 이후 시도가 성공 | [DPM] PBEQ M04·rank 재시도 3회차에 성공 |

- 재시도 이벤트가 열린 상태에서 최종 실패하면, 최종 실패 이벤트로 알림이 가므로 재시도 이벤트는 해소 메일 없이 "종료(최종 실패)"로 닫는다.
- 해소된 이벤트는 다시 알리지 않는다.

---

## 7. ④ 중복 확인

실패한 task는 다음 점검에서도 실패 상태이므로, 이벤트 키로 이미 처리했는지 확인한다.

| 이벤트 | 키 |
|---|---|
| 최종 실패 | (dag_id, run_id, task_id, try_number, failed) |
| 재시도 | (dag_id, run_id, task_id, try_number, up_for_retry) |
| 시작 안 됨 | (dag_id, 예정 시각, not_started) |

키가 이벤트 테이블에 있으면 건너뛴다.

---

## 8. ⑤ 에이전트 루프 호출

새 이벤트마다 아래 정보를 넘긴다.

```json
{
  "event": {
    "type": "up_for_retry",
    "dag_id": "PBEQ_pipeline",
    "run_id": "scheduled__2026-12-07",
    "task_id": "M04_rank",
    "try_number": 2,
    "detected_at": "2026-12-09T07:10:00Z"
  },
  "classification": {
    "type": "메모리 부족",
    "reason": "reason=OOMKilled",
    "stage": "Q1",
    "evidence_line": 412
  }
}
```

- 무엇을 더 조사할지는 LLM이 정한다. 시스템 프롬프트에 유형별 조사 힌트를 넣는다.
- 메일 발송까지 성공한 뒤에 이벤트를 저장한다. 중간에 실패하면 저장하지 않아 다음 점검에서 다시 시도한다.

---

## 9. 저장 (공유 DB)

DB 하나에 테이블을 나눠 저장한다. 대시보드는 판별 결과, 이벤트, 에이전트 기록을 읽기만 한다.

| 테이블 | 쓰는 시점 | 주요 내용 | 대시보드 |
|---|---|---|---|
| 점검 기록 | 점검마다 한 행 추가 (30일 보관) | 점검 시각, 성공·실패, 감지 이벤트 수, 소요 시간, 실패 사유 | 마지막 점검 시각·상태 표시 (선택) |
| 이벤트 | 새 이벤트 발생 시 추가, 해소·종료 시 수정 | 키, 유형, 상태(열림·해소·종료·대기), 발생·메일·해소 시각 | 알림 상태, 시작 안 됨 표시 |
| 판별 결과 | 시도를 판별할 때 시도당 1행 | 유형, 사유 한 줄, 판정 단계, 근거 줄 번호·원문 | 실패·재시도 원인 |
| 에이전트 기록 | 에이전트 루프가 끝날 때 | 이벤트 키, tool 호출 순서와 결과, 원인 분석(메일 본문) | 원인 분석 내용 |

- 점검 기록을 쌓아두면 점검이 빠진 시간대(노트북 꺼짐)나 API 조회 실패 빈도를 확인할 수 있다.
- 테이블 사이는 (dag_id, run_id, task_id, try_number)로 연결한다.
- 재시도 "대기" 건도 이벤트 테이블에 상태 "대기"로 남겨, 대시보드에서 "알림 안 함"을 표시할 수 있게 한다.

---

## 10. 운영 안전장치

| 상황 | 동작 |
|---|---|
| 첫 실행 | 현재 시각부터 시작. 과거 실패를 한꺼번에 알리지 않음 |
| 시간대 | 비교는 UTC, 메일·화면 표시는 KST |
| Airflow API 조회 실패 | 그 점검은 건너뛰고 점검 기록에 "실패"로 남김. 다음 조회 기준은 마지막 성공 점검 시각 그대로. 연속 실패 시 "감시 불가" 메일 |
| 메일 발송 실패 | 이벤트를 저장하지 않아 다음 점검에서 다시 시도 |
| 노트북 재시작 | 마지막 성공 점검 시각부터 이어서 조회 |
| 기준값 변경 | 설정 파일만 수정 |

---

## 11. 설정 파일 예시

```yaml
check:
  interval_min: 10
  history_retention_days: 30

rules:
  not_started_grace_min: 60

retry_alert:            # now: 지금 알림 / wait: 대기
  메모리 부족: now
  실행 시간 초과: now
  코드·데이터 오류: now
  파드 시작 실패: now
  미분류: now
  외부 연결 오류: wait
  축출·노드 문제: wait
  외부 요인 중단: wait
  입력 데이터 없음: wait

alert_on_api_failure_count: 3
```

---

## 12. 코드 흐름 (의사코드)

```python
def check_status():
    since = db.get_last_successful_check()
    now = utcnow()

    try:
        finished = airflow.list_finished_tasks(since)
        schedules = airflow.get_schedules()
    except ApiError as e:
        db.add_check(now, status="실패", reason=str(e))
        handle_api_failure()
        return

    # ② 규칙 판정
    events = []
    for ti in finished:
        if ti.state == "failed":
            events.append(failed_event(ti))
        elif ti.state == "up_for_retry":
            result = classify(ti, ti.try_number)
            if config.retry_alert[result.type] == "now":
                events.append(retry_event(ti, result))
            else:
                db.save_event(retry_event(ti, result), status="대기")
        elif ti.state == "success" and ti.try_number > 1:
            classify_missing_tries(ti)          # 알림 없음

    events += detect_not_started(schedules, now, config.rules.not_started_grace_min)

    # ③ 해소 확인
    for ev in db.open_events():
        if is_resolved(ev):
            send_resolved_mail(ev)
            db.resolve(ev)
        elif became_final_failure(ev):
            db.close(ev, reason="최종 실패")

    # ④ 중복 확인 → ⑤ 호출
    for ev in events:
        if db.seen(ev.key):
            continue
        run_agent(ev)                          # 원인 조사 + 메일
        db.save_event(ev, status="열림")

    # ⑥ 기록
    db.add_check(now, status="성공", event_count=len(events))
```

---

## 13. 확인 필요

- [ ] 대시보드와 함께 쓸 사내 DB(PostgreSQL 등)를 쓸 수 있는지
- [ ] AIP 노트북에서 Airflow API에 접근할 수 있는지 (네트워크, 인증)
- [ ] AIP 노트북에서 메일을 보낼 수 있는지 (사내 SMTP 또는 메일 API)
- [ ] 사내 Airflow에서 다음 실행 예정 시각 필드 확인
- [ ] 시작 안 됨 여유 시간 1시간이 제품별로 적절한지 (운영 후 조정)

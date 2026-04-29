# 🐕 dclub-watchdog — Self-Healing Production Monitor

> **FreeLang v11 기반 자체 복구 모니터링 시스템**  
> 9개 dclub 서비스 30초 주기 감시 + 장애 자동 감지 + pm2 자동 복구

---

## 📋 개요

장애 발생 시 자동으로:
1. **감지** — `/health` 엔드포인트 HTTP 체크
2. **분석** — agent-memory AI 분석 요청
3. **복구** — `pm2 restart` 자동 실행

---

## 🎯 감시 서비스 (9개)

| 서비스 | 포트 |
|--------|------|
| dclub-gateway | 30200 |
| dclub-e2e | 30241 |
| agent-memory | 30250 |
| dclub-monitor | 30260 |
| dclub-deployer | 30270 |
| dclub-codegen | 30280 |
| dclub-notes | 30290 |
| dclub-notes-ai | 30310 |
| claude-companion | 30320 |

---

## 🚀 실행

### 개발 (1회)
```bash
node /home/kimjin/freelang-v11/bootstrap.js run watchdog-main.fl
```

### 프로덕션 (PM2 등록)
```bash
pm2 start watchdog-main.fl \
  --name dclub-watchdog \
  --interpreter "node /home/kimjin/freelang-v11/bootstrap.js run"
pm2 save
```

---

## 📁 구조

```
dclub-watchdog/
├── watchdog-main.fl       ← 메인 (통합 모니터링 엔진)
├── watchdog-analyzer.fl   ← AI 분석 모듈
├── watchdog-deployer.fl   ← 패치 배포 모듈
├── logs/
│   ├── failures.log       ← 장애 기록
│   ├── deploy.log         ← 복구 이력
│   └── analysis.log       ← AI 분석 결과
└── patches/               ← 자동 생성 패치
```

---

## 🔄 동작 흐름

```
30초 주기
    ↓
check-all-services  →  http_get /health × 9
    ↓
detect-failures     →  filter + failures.log 기록
    ↓ (장애 있으면)
analyze-failure     →  http_post agent-memory (POST body)
    ↓
auto-recover        →  shell_capture "pm2 restart <name>"
    ↓
sleep_ms 30초 → 반복
```

---

## ⚙️ 설정

**watchdog-main.fl** 상단에서 수정:

```fl
(define CHECK_INTERVAL_MS 30000)   ;; 간격 (ms)

(define SERVICES [
  {:name "서비스명" :port 포트번호}  ;; 서비스 추가
  ...
])
```

---

## 📊 로그 확인

```bash
tail -f logs/failures.log   # 장애 실시간 확인
tail -f logs/deploy.log     # 복구 이력
cat logs/analysis.log       # AI 분석 결과
```

---

## 🛠️ FreeLang v11 핵심 함수

| 기능 | 함수 |
|------|------|
| 루프 | `sleep_ms N` + 재귀 |
| 쉘 실행 | `shell_capture cmd` → `{:stdout :stderr :code}` |
| HTTP GET | `http_get url` |
| HTTP POST | `http_post url body` |
| 시간 | `now_ms`, `now_iso` |

---

**저장소**: https://gogs.dclub.kr/kim/dclub-watchdog  
**작성일**: 2026-04-30

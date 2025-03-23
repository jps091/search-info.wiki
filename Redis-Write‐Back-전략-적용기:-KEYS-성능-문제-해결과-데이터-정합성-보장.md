# 💬 채팅 메시지 저장 방식 개선 및 Redis 최적화

## 📌 개요
익명 채팅방에서는 **퇴장 시 이전 채팅 내역이 보이지 않도록 설계**되었습니다.
기존에는 **RDB에 직접 저장 후 일정 기간이 지나면 삭제**하는 방식이었으나, 비효율적이었습니다.

---

## ⚠️ 문제 파악
### 1️⃣ 비효율적인 RDB 쓰기 작업
- **메시지가 발생할 때마다 RDB에 개별 INSERT 수행** → 성능 저하 📉
- 대량 트래픽 발생 시 **DB 부하 증가** 및 **쿼리 성능 저하** 🚨

### 2️⃣ Redis Write-Back 적용 중 두 가지 문제 발견
1. Redis KEYS 명령어 사용 시 성능 저하 문제 [공식 문서 참고](https://redis.io/docs/latest/commands/keys/?utm_source=chatgpt.com)
<img width="452" alt="image" src="https://github.com/user-attachments/assets/160e437a-ed02-4f38-a160-f2e7450786bb" />

2. 메시지 저장 중 KEYS 조회 시 동시성 문제로 일부 메시지 누락 발생

---

## 🛠️ 해결 과정
### 1️⃣ Redis + 배치 처리를 통한 Write-Back 전략 도입
✅ **브로드캐스팅 후 바로 RDB에 저장하지 않고, Redis에 임시 저장**

✅ `@Scheduled` 배치 작업을 활용해 **자정마다 한 번에 RDB로 동기화**

✅ ✅ **쿼리 호출 빈도 최소화 & 데이터 유실 방지**

📌 **구현 코드** → [Github](https://github.com/jps091/search-info-server/blob/dev/news-api/src/main/kotlin/com/search/domain/chatmessage/service/ChatMessageWriteBackService.kt)

### 2️⃣ Redis 성능 최적화 & 데이터 일관성 유지
✅ **KEYS 대신 List 자료구조 활용 (`LPUSH`, `RPOPLPUSH`, `LREM`)**

✅ **테스트 결과: 10,000건 이상의 데이터에서 KEYS 사용 시 성능 저하 발생** 🚨

✅ **RPOPLPUSH를 활용해 동시성 문제 해결 → 데이터 손실 방지**

📌 **Redis 개선 전후 비교**
```
-- 기존 KEYS 사용 방식 (비효율적)
KEYS chat:*
DEL chat:123

-- 개선된 방식 (효율적 & 안전함)
LPUSH chat_queue message
RPOPLPUSH chat_queue chat_processing
LREM chat_processing 1 message
```

---

## 🎯 성과
✅ **쿼리 호출 빈도를 줄여 RDB 부하 감소** (216TPS → **1000TPS, 4.7배 개선** 🚀)

✅ **Redis의 단일 스레드 모델을 활용해 RDB Lock 없이 데이터 정합성 유지**

✅ **Write-Back 방식 적용으로 실시간 처리 최적화** 🎯

✅ **단, 재고 관리나 금융 데이터처럼 실시간 정합성이 중요한 경우 Write-Back 방식은 적절하지 않음**

<img width="600" alt="image" src="https://github.com/user-attachments/assets/53d64914-6b7c-445f-a974-4712219a8316" />

💡 **이번 개선을 통해 Redis를 활용한 Write-Back 전략과 성능 최적화의 중요성을 실전에서 체감할 수 있었습니다!**
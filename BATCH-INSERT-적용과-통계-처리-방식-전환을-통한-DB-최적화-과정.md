# 🔍 API 성능 최적화 및 저장소 효율 개선

## 📌 개요
사용자가 검색어를 입력하면 **Naver Search API**를 통해 결과를 반환하고, 검색어를 파싱하여 **DB에 저장하는 서비스**입니다.
이 과정에서 사용되는 쿼리는 **저장(INSERT), 통계(조회) 두 가지 패턴**으로 나뉩니다.

---

## ⚠️ 문제 파악
### 1️⃣ JPA 사용으로 인한 성능 저하
- **JPA 사용 시 영속성 컨텍스트 관리로 인한 오버헤드 발생**
- `saveAll()` 메서드를 활용하여 파싱된 검색어를 저장할 때, **각 검색어마다 개별 INSERT 쿼리 실행**됨
- **쿼리 로그 확인 결과 → 단어 개수만큼 INSERT 호출됨** ❌

### 2️⃣ 비효율적인 검색어 저장 구조
- 기존 테이블: **(키워드, 등록일) 형식**으로 설계 → 중복 여부 판단 없이 저장됨
- 통계 쿼리: **GROUP BY를 사용하여 상위 검색어 조회** → 불필요한 저장 공간 사용

<img width="552" alt="image" src="https://github.com/user-attachments/assets/59c4d26c-de9d-4a82-a14e-9dc32e144824" />

---

## 🛠️ 해결 과정
### 1️⃣ JPA → JDBC Template 전환으로 성능 최적화
✅ **JDBC Template의 `batchUpdate()`를 도입**하여 다수의 INSERT 요청을 **배치 처리**
✅ **네트워크 오버헤드 최소화** 및 **대량 데이터 삽입 성능 최적화**
✅ **Latency: JPA(112ms) → JDBC(51ms)로 약 2배 개선!** 🚀

📌 **쿼리 실행 비교**
```
-- JPA 사용 시 INSERT (1개씩 개별 실행)
INSERT INTO search_keyword (keyword, created_at) VALUES ('Java', NOW());
INSERT INTO search_keyword (keyword, created_at) VALUES ('Spring', NOW());
...

-- JDBC batchUpdate 사용 시 (배치 실행)
INSERT INTO search_keyword (keyword, created_at) VALUES ('Java', NOW()), ('Spring', NOW()), ...;
```
<img width="500" alt="image" src="https://github.com/user-attachments/assets/e724051e-f432-4581-b608-81d61ea600e2" />
<img width="600" height="50" alt="image" src="https://github.com/user-attachments/assets/640f0b1d-7705-48ed-aa59-4dda25703150" />

### 2️⃣ ORDER BY 기반 통계 쿼리로 저장 공간 최적화
✅ 새로운 테이블 구조: **(키워드, 등록일, 검색 횟수(count))** 추가
✅ 검색어 존재 여부 확인 후 **UPDATE 실행** → 중복 데이터 최소화
✅ **GROUP BY 대신 ORDER BY 활용**하여 성능과 저장 공간 절충

📌 **두 가지 방식 성능 비교**
- **GROUP BY 방식: 쿼리 속도 빠름 (10% 향상)**
- **ORDER BY 방식: 저장 공간 절약 & 중복 데이터 방지**

👉 최종적으로 **ORDER BY 기반 방식 선택!** 🎯

---

## 🎯 성과
✅ **JDBC batchUpdate 적용으로 INSERT 성능 2배 개선**

✅ **검색어 중복 방지 및 저장 공간 최적화**

✅ **ORM의 영속성 컨텍스트 오버헤드 제거 → 불필요한 트랜잭션 최소화**

✅ **대량 데이터 저장 시 JPA의 BULK INSERT 한계 이해 및 실전 적용 경험 획득**


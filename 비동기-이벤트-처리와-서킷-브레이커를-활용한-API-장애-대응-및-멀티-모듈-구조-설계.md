# 외부 서버 장애 대응 및 가용성 확보

## 1. 📌  개요
- 외부 서버(DB, Naver API)와의 통신 중 장애가 발생할 경우 **서비스 가용성을 유지하는 전략**을 고민하였습니다.

---

## 2. ⚠️  문제 파악
1. **DB 장애 발생 시 응답 불가 문제**
   - 기존 방식: Naver API에서 데이터를 받아 DB에 저장 후 클라이언트에게 응답 반환
   - 문제점: **DB 장애 발생 시 API 응답도 불가능**, 사용자 경험 저하

2. **외부 API 서버(Naver API) 장애 발생 시 대기 시간 증가**
   - API 서버 복구를 기다리는 수밖에 없어 서비스 지연 발생

---

## 3. 🛠️  해결 과정
### 1) **DB 로직과 API 응답 로직 분리**
- **EventListener 도입** → API 응답과 DB 저장을 비동기 처리
- 별도 **Executor 생성하여 메인 스레드와 분리** (IO Bound 특성을 고려한 스레드 풀 설정)
- 스레드 풀 설정값:
  - 기본 스레드 수 = `2`
  - 최대 스레드 수 = `5`
  - 큐 사이즈 = `5`

<img width="800" height="100" alt="image" src="https://github.com/user-attachments/assets/a548e613-df3b-4ea5-8df4-aadb3687d3c7" />

### 2) **멀티 모듈 구조 적용**
- 기존: `external` 모듈 내 `Naver API`만 존재
- 개선: `external` 모듈 내 **`Kakao API` 추가**, 장애 발생 시 백업 역할 수행
- **윈도우 크기 기반 장애 감지 + 서킷 브레이커 도입**
  - Naver API 장애 발생 시 Kakao API로 자동 전환
  
```kotlin
@CircuitBreaker(name = "naver", fallbackMethod = "fallbackSearch")
fun search(query: String): SearchResult {
    return naverClient.search(query)
}

fun fallbackSearch(query: String, ex: Throwable): SearchResult {
    log.warn("Naver API 장애 발생, Kakao API로 전환")
    return kakaoClient.search(query)
}
```
<img width="800" height="100" alt="image" src="https://github.com/user-attachments/assets/9ee9d926-c81d-44ef-acea-3e30cbfc5080" />
</br></br>

### 2.1) **멀티 모듈 구조 상세 COMMON, NEWS-API, EXTERNAL(NAVER, KAKAO)**


```markdown
search
├── common # 공통 모듈
├── external # 외부 API 모듈
│   └── naver-api # 네이버 API 서버 모듈
│   └── kakao-api # 카카오 API 서버 모듈
└── news-api # 검색 서비스 모듈
```


### 2.2) **관련 모듈 의존성 파일**
- common Gradle 파일은 최상위 Gradle 설정을 그대로 가져가기 때문에 존재하지 않음

<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/40e4da0f-e0c5-4557-8072-1d45ae185c8c" />
</br></br>

- subprojects에서 공통 의존성을 통합해 중복을 방지

- implementation project(':common')을 통해 모듈 간 결합도 완화

- bootJar와 jar 설정을 조정해 빌드 아티팩트의 크기를 최적화
---

## 4. 🎯 성과
✅ **비동기 처리로 API 응답 지연 최소화 (EventListener + Executor 활용)**  
✅ **서킷 브레이커를 통한 외부 API 장애 대비 (Naver → Kakao 전환)**  
✅ **멀티 모듈 구조로 API 확장성 향상 및 장애 대응 체계 구축**  
✅ **JVM 메모리 경합 최소화를 위한 스레드 분리 및 향후 Scale Out 대비**


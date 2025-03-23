## 1. 📌 개요
- 서비스 시나리오 요구사항에 따라 1일 평균 27,400건의 API 호출이 발생합니다. 하지만 Naver API의 1일 호출 한도(25,000건)를 초과하는 문제가 발생하였습니다.
- 트래픽 발생량을 고려하여 **효율적인 API 키 관리 방안을 설계**하였습니다.

---

## 2. ⚠️ 문제 파악
1. **API 키 호출 한도 관리**  
   - 기존 방식: API 키별 호출 횟수를 기록하고, 한도 초과 시 추가 발급된 키를 사용하는 방식 도입
   - 문제점: RDB를 이용할 경우 **저장 공간 낭비, 삭제 작업 필요, 호출 속도 저하** 발생

2. **동시성 문제 발생 가능성**  
   - 서로 다른 유저가 동시에 요청하면 **API 키의 호출 횟수 갱신 중 Race Condition 발생 가능**

3. **트래픽 증가 대비 필요**  
   - 현재는 단일 서버 환경에서 최적화가 적절하지만, **서버 증설 시에도 확장 가능한 구조 설계가 필요**
   
---

## 3. 🛠️ 해결 과정
### 1) 캐시 활용한 API 호출 한도 관리
- **TPS 2 수준**의 서비스 요구사항을 고려하여 **Redis 대신 로컬 캐시(Caffeine) 사용**
- **Caffeine의 TTL 기능을 활용**하여 자동으로 데이터 삭제

### 2) 동시성 문제 해결
- Redis는 단일 스레드로 동작하므로 Race Condition 문제가 없지만, **Caffeine은 JVM 기반으로 멀티 스레드 환경에서 동시성 문제 해결 필요**
- **synchronized 키워드를 활용한 모니터 락을 적용**하여 단일 서버 환경에서 안전한 동시성 제어

### 3) 서버 확장성 고려한 설계
- 예상치 못한 트래픽 증가 대비하여 **Redis + 분산락 적용 가능하도록 설계**
- **@Profile을 활용하여 환경에 따라 유연하게 API 키 관리 방식 변경**
- **CICD 프로세스를 통해 기술 전환 방식 적용**

```kotlin
@Component
@Profile("local", "prod")
class NaverApiKeyLocalManager(
    private val apiCallCache: Cache<String, Int>,
    private val naverProperties: NaverProperties
) : NaverApiKeyManagerIfs {
    private val log = LoggerFactory.getLogger(this::class.java)
    private var currentKeyIndex = 0
    private val lock = Any()

    override fun getCurrentApiKey(): NaverProperties.Header {
        return naverProperties.headers[currentKeyIndex]
    }

    override fun recordApiCall() {
        synchronized(lock) {
            val currentKey = getCurrentApiKey()
            val cacheKey = currentKey.clientId
            val currentCount = apiCallCache.getIfPresent(cacheKey) ?: 0

            if (currentCount >= 25000) {
                currentKeyIndex = (currentKeyIndex + 1) % naverProperties.headers.size
                log.info("API 키 변경됨: $currentKeyIndex (${currentKey.clientId})")
            } else {
                apiCallCache.put(cacheKey, currentCount + 1)
                log.info("API 호출 횟수 증가: $currentCount -> ${currentCount + 1}")
            }
        }
    }
}
```

---

## 4. 🎯 성과
✅ **Caffeine 캐시 도입으로 API 호출 Latency 5배 개선** (RDB 247ms → Caffeine 45ms)  

✅ **RDB 사용으로 인한 리소스 낭비 및 성능 저하 방지**  

✅ **단일 서버 환경에 적합한 최적화 설계로 운영 비용 절감**  

✅ **트래픽 증가 대비 Redis + 분산락을 고려한 유연한 확장성 확보**  

✅ **@Profile을 활용한 다형성 설계로 다양한 환경에서 API 키 관리 최적화**




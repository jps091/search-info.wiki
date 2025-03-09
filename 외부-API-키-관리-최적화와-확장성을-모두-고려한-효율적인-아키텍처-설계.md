- **개요**
    - 시나리오 요구사항에 근거하면 1일 호출은 평균 27,400건입니다. 하지만 Naver API의 1일 호출 최대 건수는 25,000으로 제한되어있습니다.
    - 트래픽 발생량에 따른 효과적인 API 키 관리에 대해 고민하였습니다.


***


- **문제 파악**
    1. 기존 API 키의 호출 횟수를 기록하고, 호출 한도가 초과되면 추가로 발급된 키를 사용하는 방식을 도입했습니다. 호출 횟수를 RDB에서 관리하게 된다면 저장 공간 낭비, 별도의 삭제 작업, 호출 속도 저하의 문제가  발생합니다.
    2. 서로 다른 유저가 동시에 요청을 할 경우 API 키의 호출 횟수에 대해 동시성 문제가 발생합니다.
    3. 현재 상황에선 단일 서버 환경에서 최적화 과정이 적절하지만 트래픽 증가로 인한 서버 증설에 대한 대비책을 마련해야 합니다.


***


- **해결 과정**
    1. 캐시 도입을 고민하였습니다. 해당 서비스는 시나리오에 의하면 처리 요구량은 TPS 2 수준입니다. 따라서 별도의 **Redis 도입은 오버 엔지니어링이라고 판단하여 로컬 캐시를 활용**하기로 하였습니다. **Caffeine의 TTL**을 활용하여, 데이터를 삭제하는 방식으로 해당 문제를 해결하였습니다.

    2. 먄약 Redis를 사용했다면, 단일 스레드로 동작하기 때문에 동시성 문제를 걱정할 필요가 없지만, Caffeine은 JVM 기반으로 작동하므로 멀티 스레드 환경에서 **Race Condition**으로 인한 동시성 문제를 해결해야 합니다. 서비스는 단일 서버 환경에서 동작하기 때문에, JVM 수준에서 관리되는 **synchronized** 키워드를 활용한 모니터 락을 통해 동시성 문제를 해결했습니다.

    3. 위에서 언급한 과정은 현시점에서 최적의 솔루션이지만, 서버 확장이 어렵다는 단점이 있습니다. 예상치 못한 트래픽 증가에 대비해 Redis와 분산락을 적용 및 채팅 관련 브로드캐스팅 기법도 Redis(Pub/Sub을 활용할 수 있도록 @Profile을 활용해 유연성을 확보했으며, 아래의 사진 구성 CICD 자동화로 쉽게 배포할 수 있도록 구성했습니다.
        <img width="600" alt="image" src="https://github.com/user-attachments/assets/3ac27c0b-96b5-473a-bbe3-1cc0b7bb7dff" />


        - NaverApiKeyManagerIfs를 인터페이스로 설계하고 해당 구현체를  NaverApiKeyLocalManager, NaverApiKeyGlobalManager 각각 설계하여 다형성, @Profile을 통해 동적으로 스프링빈으로 활용할 수 있게 설계 하였습니다.
            
            ```kotlin
            @Configuration
            class NaverClientConfiguration(
            // 다형성 활용
                    private val naverApiKeyManager: NaverApiKeyManagerIfs
            ) {
                @Bean
                fun requestInterceptor(): RequestInterceptor {
                    return RequestInterceptor { requestTemplate ->
                        val currentApiKey = naverApiKeyManager.getCurrentApiKey()
                        requestTemplate.header("X-Naver-Client-Id", currentApiKey.clientId)
                        requestTemplate.header("X-Naver-Client-Secret", currentApiKey.clientSecret)
                        naverApiKeyManager.recordApiCall() // 호출 횟수 기록
                    }
                }
            
                @Bean
                fun naverErrorDecoder(objectMapper: ObjectMapper) : NaverErrorDecoder {
                    return NaverErrorDecoder(objectMapper)
                }
            }
            ```
            ```kotlin
            @Component
            @Profile("local", "prod")
            class NaverApiKeyLocalManager(
                    private val apiCallCache: Cache<String, Int>,
                    private val naverProperties: NaverProperties // 설정값 주입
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
                            // API 키 변경
                            currentKeyIndex = (currentKeyIndex + 1) % naverProperties.headers.size
                            log.info("API 키 변경됨: $currentKeyIndex (${currentKey.clientId})")
                        } else {
                            // 호출 횟수 증가
                            apiCallCache.put(cacheKey, currentCount + 1)
                            log.info("API 호출 횟수 증가: $currentCount -> ${currentCount + 1}")
                        }
                    }
                }
            }
            ```
            ```kotlin
            @Component
            @Profile("global")
            class NaverApiKeyGlobalManager(
                    private val redisExternalUtils: RedisExternalUtils,
                    private val naverProperties: NaverProperties // 설정값 주입
            ) : NaverApiKeyManagerIfs {
                private val log = LoggerFactory.getLogger(this::class.java)
            
                private var currentKeyIndex = 0
            
                override fun getCurrentApiKey(): NaverProperties.Header {
                    return naverProperties.headers[currentKeyIndex]
                }
            
                override fun recordApiCall() {
                    val currentKey = getCurrentApiKey()
                    val cacheKey = currentKey.clientId
                    val lockKey = "lock:$cacheKey"
            
                    while (!redisExternalUtils.lock(lockKey)) {
                        Thread.sleep(100)
                    }
            
                    try {
                        // 락을 획득한 상태에서 API 호출 횟수를 읽어옴
                        val currentCount = redisExternalUtils.getValue(cacheKey).toInt()
            
                        if (currentCount >= 25000) {
                            // API 키 변경
                            currentKeyIndex = (currentKeyIndex + 1) % naverProperties.headers.size
                            log.info("API 키 변경됨: $currentKeyIndex (${currentKey.clientId})")
                        } else {
                            // 호출 횟수 증가
                            redisExternalUtils.increase(cacheKey)
                            log.info("API 호출 횟수 증가: $currentCount -> ${currentCount + 1}")
                        }
                    } finally {
                        // 반드시 락 해제
                        redisExternalUtils.unlock(lockKey)
                    }
                }
            }
            ```
            

***


- **성과**
    - Caffeine을 도입해 **약 5배의 Latency를 개선**(**RDB 247ms, Caffeine 45ms**)을 **하고**, RDB 사용으로 발생할 수 있는 리소스 문제를 해결했습니다. Redis와 같은 분산 캐시를 도입하지 않고도 **단일 서버 환경**에 적합한 최적화된 설계를 구현함으로써 운영 비용을 절감했습니다. 이를 통해 **TPS 2 수준의 서비스 요구사항을 충족**하면서도 불필요한 데이터 저장소 리소스 낭비를 방지했습니다.

    - 멀티 스레드 환경에서 발생 가능한 Race Condition 문제를 해결하기 위해, **JVM 수준의 동기화**(**synchronized**)를 활용한 **안정적인 동시성 제어 메커니즘**을 도입했습니다. 만약 트래픽이 증가하여, **Scale Out &** **Redis**를 도입하게 된다면 **분산락**을 사용해서 Race Condition 문제를 해결해야 합니다.

    - 평소에는 **단일 서버 기반으로 비용과 성능을 최적화**하면서도, **트래픽 증가에 대비한 확장성을 고려한 설계**를 적용했습니다. 이를 @Profile과 CICD 기반의 유연한 아키텍처로 구현하며, **'현재 최적의 솔루션'**과 **'미래 확장 가능성'**을 동시에 고려하는 설계 역량을 키울 수 있었습니다.

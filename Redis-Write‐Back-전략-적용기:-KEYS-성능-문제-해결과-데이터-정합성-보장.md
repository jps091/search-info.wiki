- **개요**
    - 익명 단체 채팅방이기 때문에 채팅방을 나가면 이전의 채팅 내역은 보여주지 않습니다.
    - 발생된 채팅 메시지는 로그성 데이터로 분류하고, RDB에 저장하고 일정 기간이 지나면 삭제하는 방식으로 관리했었습니다.
    
***

- **문제 파악**
    1. 채팅 메시지가 발생할 때마다 매번 RDB에 쓰기 작업을 하는 것은 매우 비효율적이라고 판단하였습니다.
    2. Redis를 활용해 Write-Back 전략을 도입하는 과정에서 아래와 같은 2가지 문제를 발견했습니다. 
        1. 공식 문서에서 KEYS 명령어는 성능 저하 문제로 인해 사용하지 말라는 내용을 발견하였습니다. [- 공식 문서 링크](https://redis.io/docs/latest/commands/keys/?utm_source=chatgpt.com)
        2.  KEYS를 통해 쌓여있는 메시지를 처리하는 동시에 사용자가 메시지를 입력할 시 해당 메시지는 누락되는 문제를 발견했습니다.
    
***

- **해결 과정**
    1. 메시지를 브로드캐스팅 한 뒤에 RDB에 바로 쓰기 작업을 하지 않고 Redis에 저장하고, @Scheduled를 활용한 배치 처리를 통해 자정마다 RDB에 한 번에 메시지 기록하는 방식으로 문제를 해결했습니다. [- 구현 코드](https://github.com/jps091/search-info-server/blob/dev/news-api/src/main/kotlin/com/search/domain/chatmessage/service/ChatMessageWriteBackService.kt)
    2. 공식 문서에서 경고하는 KEYS의 성능 저하 문제를 파악하기 위해 로컬 환경에서 테스트를 진행하였습니다. 테스트 결과를 토대로 실제 10,000건부터 유의미한 차이가 발생하는 것을 확인했습니다.
    <img width="452" alt="image" src="https://github.com/user-attachments/assets/160e437a-ed02-4f38-a160-f2e7450786bb" />
        
        또한 위에서 언급한 2-b의 상황에서 누락되는 메시지가 발생하기 때문에 Redis에 List LPUSH, RPOPLPUSH, LREM 명령어를 활용하여 데이터 누락 없이 Write-Back 전략으로 메시지를 RDB에 한 번에 동기화하는 방식으로 문제를 해결하였습니다.
        
***

- **성과**
    - Redis와 배치 처리를 결합한 Write-back 전략으로 데이터 유실 없이 효율적으로 동기화를 수행하여, **쿼리 호출 빈도를 최소화하고 216TPS → 1000TPS 4.7배의 처리량 개선**과  함께 안정적인 비즈니스 로직을 구현할 수 있었습니다.
    - Redis의 단일 스레드 모델을 활용하여 Write-Back 방식이 RDB Lock을 대체할 수 있는 방식임을 추가로 확인하였습니다. 다만 ****재고 관리, 돈과 같은 실시간 정합성이 반드시 필요하다면, Write Back 방식은 사용할 수 없으므로 다른 방식을 고려해야 합니다.
    
     <img width="600" alt="image" src="https://github.com/user-attachments/assets/53d64914-6b7c-445f-a974-4712219a8316" />
- **개요**
    - 사용자가 검색어를 입력하면 Naver Search API를 통해 결과를 반환하고 검색어를 파싱 하여 DB에 저장하는 흐름입니다. 이때 사용되는 쿼리가 저장, 통계 2가지 패턴이었습니다.
    
***

- **문제 파악**
    1. 해당 서비스에서 JPA 사용은 영속성 컨텍스트 관리 등으로 인한 오버헤드가 발생한다고 판단하였고, JPA saveAll 메서드를 사용하여 파싱 한 검색어를 저장하는데 쿼리 Log를 확인하니 INSERT 쿼리가 단어의 개수만큼 호출되는 것을 확인하였습니다.
    2. 키워드, 등록일 형식으로 테이블을 설계하고 사용자가 입력한 단어를 중복 여부를 판단하지 않고 저장하여 GROUP BY 구문으로 상위 검색어 통계 쿼리를 작성하였습니다. 이는 DB 저장 공간을 비효율적으로 사용하기 때문에 개선의 필요성을 느꼈습니다.

***

- **해결 과정**
    1. **JPA 대신 JDBC Template을 도입하였습니다. 특히 batchUpdate()를 활용해 다수의 INSERT 요청을 네트워크 오버헤드 없이 한 번의 배치 실행으로 처리하여 약 2배의 Latency 개선(JPA 112ms → JDBC 51ms)을 달성하였습니다.**
        
        <img width="500" alt="image" src="https://github.com/user-attachments/assets/e724051e-f432-4581-b608-81d61ea600e2" />
        
        <img width="600" height="50" alt="image" src="https://github.com/user-attachments/assets/640f0b1d-7705-48ed-aa59-4dda25703150" />
        
    
    1. 키워드, 등록일, 검색 횟수(count) 형식으로 테이블을 설계하고 GROUP BY 대신 ORDER BY를 사용하여 통계 쿼리를 작성하는 경우, 고려해야 할 점이 있습니다. 먼저 키워드가 DB에 존재하는지 확인하는 쿼리 1회와 존재할 경우 UPDATE 쿼리 1회가 추가적으로 발생할 수 있습니다. 두 가지 방법을 테스트한 결과, GROUP BY 방식이 약 10% 정도 더 빠르긴 했지만, **DB 저장 공간 효율성을 고려해 최종적으로 ORDER BY 기반의 방식을 선택했습니다.**
        
        <img width="552" alt="image" src="https://github.com/user-attachments/assets/59c4d26c-de9d-4a82-a14e-9dc32e144824" />
      
***
  
    
- **성과**
    - ORM이 제공하는 복잡한 엔티티 관계 관리와 영속성 컨텍스트 동기화의 장점이 해당 환경에서는 오버헤드로 작용할 수 있다는 점을 파악하였습니다. JPA의 saveAll은 영속성 컨텍스트와 엔티티 상태 동기화를 위해 각 엔티티마다 개별적으로 INSERT 쿼리를 실행하며, 이를 통해 자동 생성된 데이터(ID @GeneratedValue)를 매핑하기 때문에 BULK 처리가 불가능한 것을 알게 되었습니다.
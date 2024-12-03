## Redis를 이용한 메시지 큐 구현

메시지 큐는 투표가 종료된 시점에서, 투표에 참여한 사용자가 얻거나 잃은 오리코인 금액을 DB로 업데이트 할 때 사용

서비스 레이어에서 DB IO 이벤트를 메시지 큐로 전달하고, 비동기적으로 이벤트를 처리하여 DB로 전달하는 방식

### 메시지 큐 구현

![https://images2.imgbox.com/d5/ab/OY3tRPQT_o.png](https://images2.imgbox.com/d5/ab/OY3tRPQT_o.png)

Redis의 List를 활용하여 메시지 큐 구현

### 개선 : 무한 루프

![https://images2.imgbox.com/89/b3/kIRH6vVC_o.png](https://images2.imgbox.com/89/b3/kIRH6vVC_o.png)

기존 방식의 문제점은 메시지 큐가 비어있을 때, Consumer가 무한 루프를 돌면서 메시지 큐를 확인하고 있어야 한다는 점

![https://images2.imgbox.com/d2/1d/DNFvRCQD_o.png](https://images2.imgbox.com/d2/1d/DNFvRCQD_o.png)

따라서 Redis의 Pub/Sub 기능을 활용

Producer가 메시지 생성과 동시에 이벤트를 발행

Consumer는 이벤트를 전달 받고 메시지 큐를 확인하여, 메시지 처리

### 개선 : ACK

![https://images2.imgbox.com/e7/83/shYlvPkg_o.png](https://images2.imgbox.com/e7/83/shYlvPkg_o.png)

만약 Consumer가 메시지를 정상적으로 처리 못한다면 문제가 발생

Redis는 메시지가 소비된 이후로 어떻게 처리되었는지 확인할 방법이 없음

![https://images2.imgbox.com/37/12/5TBOdII6_o.png](https://images2.imgbox.com/37/12/5TBOdII6_o.png)

따라서 대기 큐를 추가함

Consumer는 메시지를 소비하는 동시에 대기 큐에 메시지를 삽입함

1. **메시지가 정상적으로 처리 되었을 경우**
    
    ![https://images2.imgbox.com/f4/8f/t4gMxlZ7_o.png](https://images2.imgbox.com/f4/8f/t4gMxlZ7_o.png)
    
    Consumer는 ACK 응답을 통해 대기 큐에서 메시지를 삭제
    
2. **메시지가 정상적으로 처리 되지 않았을 경우**
    
    ![https://images2.imgbox.com/7f/ae/vwuzBMk4_o.png](https://images2.imgbox.com/7f/ae/vwuzBMk4_o.png)
    
    Consumer는 ACK 응답을 보내지 않게 되고, 대기 큐에는 메시지가 그대로 남게 됨
    
    따라서 대기 큐에는 Consumer가 처리 중이거나, 정상적으로 처리하지 못한 메시지만이 남게 됨
    
    일반적은 메시지 큐 시스템에는 이러한 메시지들을 자동으로 처리하는 로직이 존재
    

### 개선 : ACK Timeout

메시지가 처리될 수 있는 시간에 제한을 두고, 제한 시간을 넘기면 정상적으로 처리하지 못한 메시지로 간주

Redis의 TTL 기능을 사용하여 이를 구현

![https://images2.imgbox.com/b9/11/YWnxQhVe_o.png](https://images2.imgbox.com/b9/11/YWnxQhVe_o.png)

Consumer는 메시지 소비와 동시에 대기 큐에 메시지를 삽입하고, 해당 메시지에 대한 TTL이 지정된 해시 키를 생성

1. **메시지가 정상적으로 처리 되었을 경우**
    
    ![https://images2.imgbox.com/b6/4e/sQxb1SjC_o.png](https://images2.imgbox.com/b6/4e/sQxb1SjC_o.png)
    
    Consumer가 ACK 응답을 통해 대기 큐에서 메시지를 삭제함과 동시에 해시 키 또한 삭제하게 됩니다.
    
2. **메시지가 정상적으로 처리 되지 않았을 경우**
    
    ![https://images2.imgbox.com/d8/17/0pi9iz4Q_o.png](https://images2.imgbox.com/d8/17/0pi9iz4Q_o.png)
    
    Consumer가 ACK 응답을 보내지 않게되고, 대기큐의 메시지와 해시 키가 그대로 존재
    
    ![https://images2.imgbox.com/b5/52/VAXveDW7_o.png](https://images2.imgbox.com/b5/52/VAXveDW7_o.png)
    
    해시 키에는 TTL이 걸려있기 때문에, TTL 끝나는 순간 자동으로 해시 키가 삭제
    
    ![https://images2.imgbox.com/10/07/mr4FLrqV_o.png](https://images2.imgbox.com/10/07/mr4FLrqV_o.png)
    
    그렇게 되면 대기 큐에 메시지만이 남게되고, 메시지 큐를 주기적으로 확인하는 Timeout Scheduler가 메시지를 검증
    
    메시지와 매치되는 해시 키가 존재하지 않는다면, 메시지를 다시 메시지 큐로 보내서 다른 Consumer가 이를 처리할 수 있도록 합니다.
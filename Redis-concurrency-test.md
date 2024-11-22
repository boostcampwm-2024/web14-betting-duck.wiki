# Redis HINCRBY로 동시성 문제 해결: 실시간 베팅 테스트

## 문제 상황

실시간으로 베팅이 이루어지는 서비스이다. "만약 많은 사용자가 동시에 베팅을 진행할 경우, 동시성 문제가 일어나 데이터가 부정확해지는 것은 아닐까?" 고민을 하게 되었다.

<img width="490" alt="스크린샷 2024-11-22 오후 5 35 43" src="https://github.com/user-attachments/assets/54f465f3-3776-49f7-b6b8-a4d1cc449872">



결론부터 이야기하면, 레디스와 레디스의 HINCRBY 명령어를 통해 원자성을 보장할 수 있었다.

HINCRBY 명령어와 가상의 테스트 시나리오를 통해, 어떻게 동시성 문제를 해결했는지 정리해보았다.

<br>

## 레디스의 특징과 Redis HINCRBY 명령
Redis는 단일 스레드 기반으로 동작하여 모든 명령어를 순차적으로 처리한다. 즉 한번에 하나의 요청을 처리한다.
이런 특성 덕분에 Redis는 많은 동시 요청을 처리할 때에도 원자성을 보장할 수 있다.

`HINCRBY` 명령어는 그 자체로 원자성을 가진다. 아래의 메커니즘이 하나의 원자성으로 실행된다.
```
1. 키 조회 및 변경
  지정된 해시 키(hash key)와 필드(field)를 조회한다.

2. 증가 연산
  조회한 값을 메모리에서 바로 증가 연산한다.

3. 변경사항 저장
  증가된 값을 다시 지정된 필드에 저장한다.

4. 응답 반환
```

위 동작이 하나의 명령어로 처리되고, 레디스는 단일 스레드로 동작하기 때문에 다른 명령어가 끼어들거나 같은 키에 대해 동시에 작업하지 못한다.

<img width="443" alt="스크린샷 2024-11-22 오후 5 36 04" src="https://github.com/user-attachments/assets/40dae541-9dc2-41f1-bd48-6c4d5c42f675">



<br>

## 동시성 테스트

### 설계

이것을 확인하기 위해서 실제 레디스에 접근해 테스트를 진행했다.
> 베팅 옵션 업데이트
```ts
  async updateBetOption(roomId: string, option: string, betAmount: number) {
    await Promise.all([
      this.client.hincrby(`test:${roomId}:${option}`, 'currentBets', betAmount),
      this.client.hincrby(`test:${roomId}:${option}`, 'participants', 1),
    ]);
  }
```
베팅을 업데이트하는 메서드는 위와 같다. 이것을 promise all을 통해 병렬에 가깝게 호출하여 테스트를 진행했다.

<br>

> Redis.concurrency.ts
```ts
async function run() {
  
  ... 레디스 초기화

  const option = "option1"
  const betAmount = 10;
  const updatePromises:Promise<void>[] = [];
  const updateCount = 1000000;

  //100만 번 호출
  for (let i = 0; i < updateCount; i++) {
    updatePromises.push(redisManager.updateBetOption(roomID, option, betAmount));
  }
  await Promise.all(updatePromises);

  const result = await redisManager.getChannelData(roomID);
  console.log('Fetching channel data:', result);

  const expectedBets = updateCount * betAmount;
  const expectedParticipants = updateCount;

  if (result && result[option]) {
    const { currentBets, participants } = result[option];

    console.log("Test Result:", {
      expectedBets,
      actualBets: parseInt(currentBets, 10),
      expectedParticipants,
      actualParticipants: parseInt(participants, 10),
    });

    if (
      parseInt(currentBets, 10) === expectedBets &&
      parseInt(participants, 10) === expectedParticipants
    ) {
      console.log("테스트 통과");
      console.log("");
    } else {
      console.error("테스트 실패: 동시성 문제");
    }
  } 
  ... 레디스 삭제 및 종료
}

run().catch(console.error);

```

100만 번의 카운트를 통해 업데이트를 실행하고 결과를 확인했다.

기대 값은 `expectBetAmount = 100,000*10 `, `expectParticipants = 100,000*1` 이다

<br>

### 결과

<img width="600" alt="스크린샷 2024-11-19 오후 7 40 32" src="https://github.com/user-attachments/assets/4293266c-3ff4-4ac7-bed0-7ff61fd4e3cf">


기대값과 일치하는 것을 확인할 수 있다.

<br>







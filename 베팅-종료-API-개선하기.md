# 베팅 종료 API 최적화

## 원인 파악

### 코드 확인

베팅 종료 시 호출되는 서비스 레이어의 `finishBetRoom` 메소드에서 어떤 부분이 성능 이슈를 가질 수 있는 지 분석하였다.

finishBetRoom에서 사용되는 `processBetRoomSettlement`메소드에 베팅에 참여한 모든 사용자들의 오리 코인과 베팅 상태를 업데이트하는 메소드들(`updateBetSettleStatus`, `saveUserDuckCoins`)이 포함되어있음을 확인하였다.

```tsx
// bet-room.service.ts
// processBetRoomSettlement 메소드 일부
private async processBetRoomSettlement(
    roomId: string,
    winningOption: string,
    winningOdds: number,
  ) {
		let cursor = "0";
		
		// redis cursor를 이용한 루프 시작
		do {
      const [nextCursor, keys] = await this.redisManager.client.scan(
        cursor,
        "MATCH",
        `room:${roomId}:user:*`,
        "COUNT",
        20,
      );
      cursor = nextCursor;
      
      // 사용자 아이디(keys)를 순회하며 정보 업데이트
			const userUpdates = keys.map(async (key) => {
				const { userId, owner, betAmount, selectedOption, role } = await this.fetchUserBetData(key);
				...
				if (role === "user") {
				
					// 반복문 내부에서 DB 입출력이 이루어지는 부분
					await this.updateBetSettleStatus(Number(userId), roomId, updatedDuck);
					await this.saveUserDuckCoins(Number(userId), updatedDuck);
				}
```

### 테스트 환경 구성

`finishBetRoom` 의 작동을 위해 필요한 목업데이터는 다음과 같다.

**Redis**

| Key | Description |
| --- | --- |
| user:* | 사용자 정보 |
| room:$room_id:user:* | 베팅에 참여한 사용자 정보 |
| room:$roomId:creator | 베팅 방장 정보 |
| room:$room_id:status | 베팅 진행 상황 |
| room:$room_id:option1 | 배당처리를 위한 정보 |
| room:$room_id:option2 | 배당처리를 위한 정보 |

**DB**

| Table | Description |
| --- | --- |
| users | 사용자 정보 |
| bet_rooms | 베팅방 정보 |
| bets | 베팅에 참가한 사용자 정보 |

위의 목업 데이터 생성을 위해 아래의 스크립트를 구성하였다.

**Redis Mock Data**

```bash
#!/bin/bash
# 테스트를 위한 임시 데이터를 Redis에 저장하는 스크립트입니다.

room_id=2bbf4e10-af77-4714-bdcd-ac33f0dd9f76

redis-cli SET "room:$room_id:creator" "user:2"
redis-cli SET "room:$room_id:status" "active"
redis-cli HSET "room:$room_id:option1" participants 100 currentBets 30000
redis-cli HSET "room:$room_id:option2" participants 100 currentBets 60000

for i in {1..500}
do
  if ! redis-cli HSET "user:$i" nickname "test_nickname_$i" role "user" duck 300; then
    echo "Failed to set data for user:$i" >&2
    exit 1
  fi

  if ! redis-cli HSET "room:$room_id:user:$i" nickname "test_nickname_$i" owner 0 role user betAmount 100 selectedOption option1; then
    echo "Failed to push data to list room:$room_id:user:$i" >&2
    exit 1
  fi
done

echo "Test data has been saved to Redis."
```

**PostgreSQL Mock Data**

```sql
-- 테스트를 위한 임시 데이터를 PostgreSQL에 저장하는 스크립트입니다.
-- 다음과 같이 실행할 수 있습니다.
-- psql -U <username> -d <database_name> -f <sql_file_path>

DO $$
DECLARE
  room_id UUID;
  user_id INTEGER;
BEGIN
  room_id := gen_random_uuid();

  INSERT INTO "bet_rooms" (id, "managerId", title, "defaultBetAmount", option1, option2, status, "joinUrl", timer)
  VALUES (room_id, (SELECT id FROM "users" LIMIT 1), 'test_bet_room_1', 100, 'option1', 'option2', 'active', 'testurl', 1);

  FOR i IN 1..500 LOOP
    INSERT INTO "users" (email, nickname, password, duck)
    VALUES ('test_' || i || '@email.com', 'test_nickname_' || i, 'test-pw', 300)
    RETURNING id INTO user_id;

    INSERT INTO "bets" ("betRoomId", "betAmount", "settledAmount", status, "selectedOption", "userId")
    VALUES (room_id, 100, 100, 'settled', 'option1', user_id);
  END LOOP;
END $$;
```

### API 테스트

위의 내용을 바탕으로 `processBetRoomSettlement` 메소드가 성능에 어느 정도 영향을 주는지 확인해보기로 하였다.

**`processBetRoomSettlement` 메소드 포함**

![https://images2.imgbox.com/07/5f/m7cuWw4Z_o.png](https://images2.imgbox.com/07/5f/m7cuWw4Z_o.png)

**`processBetRoomSettlement` 메소드 미포함**

![https://images2.imgbox.com/35/cd/EhMkZhyp_o.png](https://images2.imgbox.com/35/cd/EhMkZhyp_o.png)

`processBetRoomSettlement` 메소드로 인해 수십배의 성능 차이가 생김을 확인했다.

따라서 `processBetRoomSettlement` 를 위주로 성능 최적화를 진행할 것이다.

### Trouble Shooting

**테스트 환경 구성** 단계에서 PostgreSQL DB에 목업 데이터 생성을 위해 sql 파일을 실행시켰을 때, 다음과 같은 에러가 발생하였다.

```bash
psql:test.sql:11: ERROR:  column "managerid" of relation "bet_rooms" does not exist
LINE 1: INSERT INTO "bet_rooms" (id, managerId, title, "defaultBetAm...
                                     ^
QUERY:  INSERT INTO "bet_rooms" (id, managerId, title, "defaultBetAmount", option1, option2, status, "joinUrl", timer)
  VALUES (room_id, (SELECT id FROM "users" LIMIT 1), 'test_bet_room_1', 100, 'option1', 'option2', 'active', 'testurl', 1)
CONTEXT:  PL/pgSQL function inline_code_block line 8 at SQL statement
```

처음에는 `bet_rooms` 테이블에 `managerId` 필드가 존재하지 않는줄 알았지만 다른 문제였다.

**SQL문에서 쌍따옴표의 역할**

1. 대소문자의 구분
2. SQL 키워드와 동일한 이름의 필드 구분
3. 공백이나 특수 문자가 포함된 경우
4. 숫자로 시작하거나 특수 형식을 사용 시

기본적으로 PostgreSQL에서는 필드명 지정 시, 대소문자를 구분하지 않는다.

하지만 Typeorm에서 다음과 `@Entity()` 및 `@Column()`의 `name` 옵션을 사용할 시, 대소문자를 구분하게 된다.

```tsx
@Entity("bet_rooms")
export class BetRoom extends BaseEntity {
	@ManyToOne(() => User, (user) => user.managedBetRooms)
	managerId: User;
  ...
```

따라서 SQL문을 다음과 같이 수정하여 문제를 해결하였다.

```sql
-- 수정 전
INSERT INTO "bet_rooms" (id, managerId, title, defaultBetAmount, option1, option2, status, joinUrl, timer)

-- 수정 
INSERT INTO "bet_rooms" (id, "managerId", title, "defaultBetAmount", option1, option2, status, "joinUrl", timer)
```

## Message Queue

### 적용

Redis의 List 기능을 활용하여 직접 구현한 메시지 큐를 DB IO에 의한 응답 지연을 줄이기 위해 `processBetRoomSettlement` 에 적용해보기로 하였다.

`processBetRoomSettlement` 에서 실제 DB IO가 발생하는 메소드는 `updateBetSettleStatus`, `saveUserDuckCoins` 이다.

```tsx
private async updateBetSettleStatus(
    userId: number,
    roomId: string,
    updatedDuck: number,
  ){
	  ...
	  // 수정 전 코드
	  // await this.betRepository.update(bet.id, {
    //   status: "settled",
    //   settledAmount: updatedDuck,
    // });
    
    // 수정 후 코드
    await this.dbManager.setBet(bet.id, {
      status: "settled",
      settledAmount: updatedDuck,
    });
    ...
```

```tsx
private async saveUserDuckCoins(userId: number, updateDuck: number) {
		// 수정 전 코드
    // await this.userRepository.update(userId, { duck: updateDuck });
    
    // 수정 후 코드
    await this.dbManager.setUser(userId, { duck: updateDuck });
  }
```

### API 테스트

**메시지 큐 적용 후**

![https://images2.imgbox.com/47/85/xVWxowBK_o.png](https://images2.imgbox.com/47/85/xVWxowBK_o.png)

기존 응답 시간이 1441ms에 비해, 메시지 큐 적용 후 1078ms로 개선되었음을 알 수 있었다.

**DB 입력을 제외한 응답시간**

![https://images2.imgbox.com/8d/c8/CyaDexp1_o.png](https://images2.imgbox.com/8d/c8/CyaDexp1_o.png)

참고로 `updateBetSettleStatus`, `saveUserDuckCoins` 을 주석 처리하고 테스트를 진행했을 때에 응답 시간이 934ms였다는 점을 고려한다면, DB 입력에 대한 성능 문제는 해결되었다고 판단했다.

## Redis Set

### 적용

현재 `processBetRoomSettlement` 에서 가장 큰 오버헤드는 cursor를 이용하여 redis의 모든 key를 탐색하는 과정에 있다. 

이러한 탐색 과정을 통하여 현재 베팅방에 참여한 사용자의 리스트를 만들게 된다.

전체 키 탐색을 제거하기 위해 베팅방마다 참여하고있는 사용자 집합을 redis set을 이용하여 구성하였다.

```tsx
// redis.manager.ts
// setBettingUserOnJoin 일부
async setBettingUserOnJoin({
    userId,
    nickname,
    owner,
    roomId,
    role,
    betAmount,
    selectedOption,
  }: {
	  ...
	  
	  // 유저 리스트에 사용자 추가 
	  await this.client.sadd(
      `room:${roomId}:userlist`,
      `room:${roomId}:user:${userId}`,
    );
```

사용자가 베팅방에 참여할 때, 실행되는 메소드인 `setBettingUserOnJoin`에서 `room:${roomId}:userlist`에 사용자 아이디를 add하는 로직을 추가하였다.

```tsx
// bet-room.service.ts
// processBetRoomSettlement 메소드 일부
private async processBetRoomSettlement(
    roomId: string,
    winningOption: string,
    winningOdds: number,
  ) {
	  ...
	  
	  // redis set에서 사용자 목록 가져오기
	  const keys = await this.redisManager.client.smembers(
      `room:${roomId}:userlist`,
    );

    const userUpdates = keys.map(async (key) => {
```

`processBetRoomSettlement`에서 기존은 cursor를 이용한 키 탐색이 아닌 `smembers`를 통하여 set을 불러와 사용자 아이디를 순회하도록 하였다.

### API 테스트

**테스트 환경 구성 수정**

redis의 목업 데이터에 `room:${roomId}:userlist`를 추가하였다.

```bash
# userlist에 사용자 데이터 추가
if ! redis-cli SADD "room:$room_id:userlist" "room:$room_id:user:$i"; then
    echo "Failed to set data for user:$i" >&2
    exit 1
fi
```

**테스트**

![https://images2.imgbox.com/2e/49/51OtBrdb_o.png](https://images2.imgbox.com/2e/49/51OtBrdb_o.png)

기존의 응답시간인 1078ms에서 333ms로 획기적으로 줄어들었다.

## Redis Pipeline

redis의 파이프라인은 여러 개의 redis 명령을 한 번에 보내어, 네트워크 왕복횟수를 줄이는 기술이다. 

redis 트랜잭션과의 차이는 원자성을 보장하지 않는다는 점이 있다.

현재 상황에서 메시지 큐를 redis를 이용하여 직접 구현했기에, 메시지 큐에 데이터를 전달하는 과정에서 여러 명령이 전송되어 네트워크 오버헤드가 클 것으로 예상하였다.

### 적용

```tsx
// bet-room.service.ts
// processBetRoomSettlement 메소드 일부
private async processBetRoomSettlement(
    roomId: string,
    winningOption: string,
    winningOdds: number,
  ) {
	  // 파이프라인 적용
	  const pipeline = this.redisManager.client.pipeline();
	  ...
	  ...
	  await Promise.all(userUpdates);
    await pipeline.exec();
}
```

### 테스트

![https://images2.imgbox.com/c0/0a/8Iy2wejS_o.png](https://images2.imgbox.com/c0/0a/8Iy2wejS_o.png)

테스트 결과 오차 범위 내에서 사실상 응답 시간 개선이 없는 것으로 보인다.

아마 네트워크 트래픽보다는 Redis의 IO 병목 현상이 응답 시간을 지연시키는 더 큰 이유인 듯 하다.

따라서 실제 배포환경에서 파이프라인 적용을 제외 시켰다.
# Redis Streams

Redis Streams는 Redis에서 데이터를 시계열 형태로 처리하기 위한 데이터 구조이다.

Kafka와 유사하게 데이터를 스트리밍 할 수 있도록 해준다.

## 주요 개념

### Stream

Redis의 리스트와 유사한 연속된 데이터 집합이다.

Stream 별로 고유한 StreamID를 가진다.

### Entry

Stream에 저장된 개별 데이터들을 의미한다.

각 Entry는 고유 ID와 여러 개의 필드를 가진다.

### ID

Entry의 고유 식별자이다.

자동 설정 시, "ms TimeStamp-순번” 형태로 지정된다.

### Producer/Consumer

Producer는 Stream에 Entry를 추가하는 역할,

Consumer는 Stream 데이터를 읽고 처리하는 역할이다.

### Consumer Group

Kafka와 유사하게 하나의 Stream에 여러 Consumer가 동시에 Entry를 처리할 수 있다.

이때 여러 Consumer들은 하나의 Consumer Group에서 관리된다.

## 명령어

### XADD

Stream에 Entry를 추가하는 명령어

```bash
XADD mystreamkey * temperature 25 humidity 60
```

ID를 *로 지정할 경우 자동 생성된다.

### XRANGE

범위 내의 Stream의 Entry를 조회한다.

```bash
XRANGE mystreamkey - +
```

### XREAD

Stream에서 Entry를 읽어온다.

```bash
XREAD COUNT 2 STREAMS mystreamkey 0
```

COUNT를 이용하여 몇 개의 데이터를 읽어올지 지정할 수 있다.

마지막의 0은 Stream의 처음부터 모든 Entry를 읽는다는 의미이다.

0 대신 특정 EntryID를 사용할 수 있다

>로 지정할 경우 아직 소비되지 않은 새로운 Entry를 읽게 된다.

## 직접 구현해보기

### Stream의 구조

가장 먼저 Stream의 구조를 redis의 list와 hash 구조를 사용하여 구현해보기로 하였다.

list에는 EntryID만을 저장하고, hash를 이용하여 Entry의 필드를 저장한다.

따라서 Entry 데이터를 소비할 때는 list의 EntryID를 참조하여 정보를 읽어들일 수 있다.

### XADD와 XREAD

실제 Redis Streams에서는 Entry를 소비하고 난 뒤, ACK 표시를 남겨 소비된 Entry를 확인할 수 있도록 한다.

다만 우선 기능을 구현해보는 것이 목표이기에 단순히 List에 EntryID를 push, pop하여 Entry를 전달하도록 구현할 예정이다.

### XADD

```tsx
async _xadd(streamKey: string, entryID: string, ...dataArr: string[]) {
    if (entryID === "*") entryID = randomUUID();
    if (dataArr.length % 2 !== 0) {
      console.error("Data should be in key-value pairs");
      return;
    }

    const entryKey = `stream:${streamKey}:${entryID}`;

    const data = dataArr.reduce(
      (acc, curr, index) => {
        if (index % 2 === 0) acc[curr as string] = dataArr[index + 1];
        return acc;
      },
      {} as Record<string, string>,
    );

    // TODO: transaction 시작
    await this.client.lpush(streamKey, entryKey);
    await this.client.hset(entryKey, data);
    await this.client.hset(entryKey, {
      event_status: "pending",
      event_retries: 0,
    });
  }
}
```

위의 코드에서는 `streamKey`를 키로 가지는 list에 `entryKey`를 push하고, `entryKey`를 키 값으로 필드 값들인 data를 저장하고 있다.

추가적으로 Entry의 상태를 나타내기 위해 event_status와 event_retries 필드를 추가하였다.

## XREAD

```tsx
async _xread(count: number, streamKey: string) {
    const entries = [];

    for (let i = 0; i <= count; i++) {
      const entryKey = await this.client.lpop(streamKey);
      if (!entryKey) break;

      const fields = await this.client.hgetall(entryKey);
      entries.push([entryKey, fields]);
    }

    return [streamKey, entries];
  }
```

위의 코드에서는 `streamKey` list에서 `entryKey`를 가져오고, 이를 이용하여 Entry의 정보를 가져와 반환한다.

사용자가 `count`를 지정하여 필요한 만큼의 Entry를 가져올 수 있게 한다.

## 적용

현재 xread는 실행되는 순간 Stream list의 Entry가 존재하는지 여부와 상관없이 실행되게 된다.

따라서 다음과 같이 Consumer에서 무한 루프를 이용하여 xread를 상시 실행시키는 상태로 만들어야 한다.

```tsx
// Consumer

setInterval(async () => {
  const result = (await redisManager._xread(1, "test"));
  console.log("Xread Method Test : ", result[1]);
}, 5000);
```

실행결과는 다음과 같이 정상 작동함을 확인했다.

```tsx
// Entry가 없는 경우
Xread Method Test :  []

// Entry가 존재하는 경우
Xread Method Test :  [
  [
    'stream:test:b723c2c6-1f18-4677-b3f7-447daec17ceb',
    { field1: 'value1', event_status: 'pending', event_retries: '0' }
  ]
]
```

## 개선하기: BLOCK

### ioredis의 xread

ioredis 패키지의 xread 메소드에서는 BLOCK 옵션을 제공한다.

BLOCK은 Stream의 Entry가 없으면 지정된 시간 동안 대기하는 기능이다.

또한 BLOCK의 대기 시간을 0으로 설정하면, Stream에 Entry가 추가될 때까지 무한정 기다린다.

따라서 Consumer는 무한 루프를 통해 자원을 낭비하는 일 없이, 비동기적으로 Entry를 기다릴 수 있게 된다.

### BLOCK 옵션의 작동 원리

ioredis 패키지는 redis 서버와의 통신을 위해 TCP 기반 socket 통신을 사용한다.

이때 xread  BLOCK 옵션을 사용하게 되면, Redis 클라이언트는 Redis 서버와의 TCP 소켓 연결을 유지하면서 Entry가 추가될 때까지 대기한다.

Entry가 Stream에 추가되는 순간 xread 메소드는 즉시 이를 처리하게 된다.

정리하자면 Redis 서버와 클라이언트 사이에서 socket을 이용하지만 long polling 방식과 유사하게 작동한다고 보면 된다.

### 구현 방법?

실제로 redis 서버와 socket 연결을 할 수 있으면 좋겠지만 방법을 찾지 못했다.

따라서 redis pub/sub을 이용하여 이벤트 기반으로 이를 유사하게 구현해보기로 하였다.

### 구현

1. **Stream에 Entry가 추가될 때까지 대기**
    
    위 코드의 `for`문에서 Redis Pub/Sub을 이용하여 이벤트를 받을 때까지 대기하는 로직이 필요하다.
    
    Redis에서 발행되는 이벤트는 다음과 같이 사용 가능하다.
    
    ```tsx
    this.consumer.on("message", callBack); // 이벤트 리스너 등록
    this.consumer.off("message", callBack); // 이벤트 리스너 제거
    ```
    
    위의 이벤트 리스너에서 이벤트를 받기까지 대기하기 위해서는 Promise를 사용할 수 있다.
    
    ```tsx
    await new Promise<void>((resolve) => {
    	const callBack(channel: string, message: string) => {
    		this.consumer.off("message", handleMessage);
    		resolve();
    	}
    	this.consumer.on("message", callBack);
    }
    ```
    
    코드에서 `callBack` 에서 이벤트를 받는 순간 `resolve();` 를 호출하기 때문에, 그 전까지는 `await new Promise<void>` 로 인해 다음 코드가 동기적으로 블로킹 되게된다.
    
2. **일정 시간 대기 이후에도 Entry가 추가되지 않으면 종료**
    
    이 또한 Promise를 이용하여 해결 가능하다.
    
    ```tsx
    await new Promise<String>(resolve, reject) => {
    	readStream().then(resolve).catch(reject); // readStream은 Redis에서 Stream을 읽고 반환하는 메소드
    	
    	setTimeout(() => {
    			resolve('Timeout');
    		}, blockTime // blockTime은 제한 시간
    	)
    }
    ```
    
    위의 코드에서 제한시간인 `blockTime` 내에 `readStream` 작업이 끝나지 않으면 `resolve('Timeout');`을 호출하여 Promise를 종료하게 된다.
    
    이때 문제가 생기는데 위 코드의 Promise가 타임아웃으로 종료되더라도, `readStream` 함수의 경우 비동기적으로 실행되기에 백그라운드에서 계속해서 작동한다는 문제가 있다.
    
3. **비동기 작업의 종료 처리**
    
    JavaScript에서 비동기 작업을 강제로 취소하는 기능이 기본적으로는 제공되지 않는다.
    
    따라서 `AbortController`를 이용하여 작업이 취소되도록 구현해야한다.
    
    ```tsx
    const readStream = async(signal: AbortSignal) => {
    	
    	signal.addEventListener('abort' () => {
    		isignal.removeEventListener("abort", abortHandler); // 이벤트 핸들러 제거
    	}
    	
    	while(true){
    		// Stream 읽기 로직
    		
    		if(signal.aborted) return 'Timeout';
    	}
    }
    	
    
    await new Promise<String>(resolve, reject) => {
    	const controller = new AbortController();
    	const { signal } = controller;
    	
    	readStream(signal).then(resolve).catch(reject);
    	
    	setTimeout(() => {
    			controller.abort(); // readStream에게 작업 취소 신호 보내기
    		}, blockTime // blockTime은 제한 시간
    	)
    }
    ```
    
    위 코드에서 `blockTime`이 끝나게 되면 `controller.abort();`를 통해 `readStream`메소드로 abort 이벤트를 발생시킨다.
    
    이를 받은 `readStream` 메소드는 abort 이벤트 핸들러를 제거한다.
    
    `readStream` 메소드 내부에서 `signal.aborted`가 `true`가 됨을 확인하는 순간 `return`을 하게되고, 반환값을 `resolve`로 처리하게 된다.
    

### **코드**

```tsx
async xread(count: number, streamKey: string, blockTime: number) {
    const readStream = async (
      signal: AbortSignal,
      count: number,
      streamKey: string,
    ): Promise<[string, [string, Record<string, string>][]]> => {
      const entries: [string, Record<string, string>][] = [];
      let processedCount = 0;

      while (processedCount < count && !signal.aborted) {
        let entryKey = await this.client.lpop(streamKey);
        
				// entryKey 없는 경우 -> Stream이 비어있는 경우
        if (!entryKey) {
          await new Promise<void>((resolve) => {
            const abortHandler = () => {
              signal.removeEventListener("abort", abortHandler);
              resolve();
            };

            const handleMessage = (
              channel: string,
              messageStreamKey: string,
            ) => {
              if (messageStreamKey === streamKey) {
                this.consumer.off("message", handleMessage);
                signal.removeEventListener("abort", abortHandler);
                resolve();
              }
            };
						
						// Timeout에 대한 이벤트 리스너(AbortController)
            signal.addEventListener("abort", abortHandler);
            // Stream에 대한 이벤트 리스너(Redis pub/sub)
            this.consumer.on("message", handleMessage);
          });
					
					// aborted가 되었음을 확인하면 바로 return
          if (signal.aborted) {
            return [streamKey, entries];
          }

          entryKey = await this.client.lpop(streamKey);
        }
				
				// entryKey가 존재하는 경우 -> Stream에 Entry가 존재하는 경우
        if (entryKey) {
          const fields = await this.client.hgetall(entryKey);
          entries.push([entryKey, fields]);
        }

        processedCount++;
      }

      return [streamKey, entries];
    };

    return new Promise<[string, [string, Record<string, string>][]]>(
      (resolve, reject) => {
        const controller = new AbortController();
        const { signal } = controller;

        readStream(signal, count, streamKey).then(resolve).catch(reject);

        setTimeout(() => {
          controller.abort();
          console.log("Operation timed out");
        }, blockTime);
      },
    );
  }
```

### Trouble Shooting

1. 이벤트 리스너 해제 문제
    
    ```bash
    (node:570) MaxListenersExceededWarning: Possible EventEmitter memory leak detected. 11 message listeners added to [Commander]. MaxListeners is 10. Use emitter.setMaxListeners() to increase limit
    (Use `node --trace-warnings ...` to show where the warning was created)
    ```
    
    위 에러는 이벤트 리스너의 등록이 계속되어 메모리 누수가 일어난다는 경고이다.
    
    실제로 코드의 `abortHandler`에서 `this.consumer`의 리스너를 제거하는 로직이 빠져있었다
    
    따라서 `abortHandler` 콜백을 다음과 같이 수정하였다.
    
    ```tsx
    const abortHandler = () => {
        signal.removeEventListener("abort", abortHandler);
        this.consumer.off("message", handleMessage); // cosumer에 대한 이벤트 리스너 해제
        resolve();
    };
    ```
    
2. publisher와 client가 동일한 때 문제
    
    ```bash
    
    ReplyError: ERR Can't execute 'lpop': only (P|S)SUBSCRIBE / (P|S)UNSUBSCRIBE / PING / QUIT / RESET are allowed in this context
        at parseError (/app/db_proxy/node_modules/.pnpm/redis-parser@3.0.0/node_modules/redis-parser/lib/parser.js:179:12)
        at parseType (/app/db_proxy/node_modules/.pnpm/redis-parser@3.0.0/node_modules/redis-parser/lib/parser.js:302:14) {
      command: { name: 'lpop', args: [ 'stream:users' ] }
    }
    ```
    
    위의 에러는 redis pub/sub을 이용한 이벤트 처리 콜백 내부에서 redis에 대한 정보를 업데이트 하려고 시도할 때, 발생하는 오류이다.
    
    redis를 이용할 때, 하나의 redis client가 command를 실행하는 역할과, publisher/consumer 역할을 동시에 수행할 수 없다.
    
    따라서 client와 consumer의 설정을 분리하였다.
    
    ```tsx
    // redis.config.ts
    
    export const redisConfig = async (
      configService: ConfigService,
    ): Promise<RedisModuleOptions> => {
      const REDIS_HOSTNAME =
        configService.get<string>("REDIS_HOSTNAME") || "localhost";
      const REDIS_PORT = configService.get<number>("REDIS_PORT") || 6379;
    
      return {
        config: [
          {
            namespace: "default", // client
            host: REDIS_HOSTNAME,
            port: REDIS_PORT,
          },
          {
            namespace: "publisher",
            host: REDIS_HOSTNAME,
            port: REDIS_PORT,
          },
          {
            namespace: "consumer",
            host: REDIS_HOSTNAME,
            port: REDIS_PORT,
          },
        ],
      };
    };
    
    ```
    
    위와 같이 default, publisher, consumer를 `namespace`를 이용하여 분리해준다.
    

## 개선하기: ACK

진행하다보니 Redis Streams 보다는 Message Queue에 유사한 방식으로 구현되가고 있다.

이번에 개선할 부분은 메시지 처리에 대한 상태관리이다.

현재 Consumer가 Redis의 Stream에서 Entry를 소비된 이후에는 어떤 처리도 하고있지않다.

이는 즉 Entry 소비되는 동시에 적절히 처리되었다고 판단한다는 의미이다.

하지만 만약 Entry가 소비되었지만 Consumer가 적절히 처리하지 못하였다면 어떻게 해야할까?

이와 관련하여 일반적인 Message Queue에서는 다음 방식을 따른다.

```
// 일반적인 상황
1. Consumer가 Message 소비 
2. Message 처리 이후 ACK 응답 

// Message 처리 실패 시 
1. Consumer가 Message 소비 
2. Message 처리 실패 ACK 응답X
3. ACK Timeout을 넘기게 되면, Message Queue에서 해당 Message를 다시 Queue에 삽입
4. 여러번의 재시도에도 Message가 정상처리되지 않으면 Dead Letter Queue (DLQ)로 이동
```

하지만 Redis Streams에서는 ACK Timeout 된 Entry에 대한, 자동 재시도 로직이 존재하지 않는다.

Consumer가 직접 XPENDING 명령을 통해 ACK되지 않은 Entry를 확인하고, XCLAIM을 통해 재할당해야한다.

### 구현 방법?

위에서 알 수 있듯이 Redis Streams에서는 자동 재시도 로직이 없기에, 일반적인 ACK 메커니즘을 사용하기로 하였다.

여기서 문제는 실제로 Message Queue를 운영하는 서버가 존재하는 것이 아닌, Redis List를 이용하여 구현했기 때문에 ACK Timeout을 수행할 주체가 애매해진다.

**Timeout 처리 방식**

1. Timeout 검사를 위한 스케줄러 방식
    
    consumer의 NestJS 서버에서 스케줄러를 이용하여 주기적으로 Timeout된 Entry 검사를 진행한다.
    
    Timeout된 Entry를 다시 Stream으로 이동시킨다.
    
2. Redis의 TTL과 Lua 스크립트의 활용
    
    Redis는 키에 TTL 설정이 가능하다.
    
    이 기능을 Lua 스크립트와 조합하여 TTL이 만료되었을 때, 해당 Entry를 다시 Stream으로 이동시는 작업이 가능하다.
    

→ 현재 consumer 서버의 수평적 확장을 고려하고 있기에 1번 방식 사용 시, 여러 개의 스케줄러가 동시에 작동될 수 있을 것이라 예상했다. 또한 consumer 서버의 의존성을 최대한 줄이기 위해 2번 방식을 사용하기로 결정하였다.

### 구현

1. xack 구현
    
    가장 먼저 xread에서 consumer가 소비한 Entry를 Pending Entry List(PEL)로 이동하도록 구현하였다.
    
    ```tsx
    // xread 일부분
    if (entryKey) {
    		const fields = await this.client.hgetall(entryKey);
    		if (fields.event_status === "pending") {
    			// PEL에 entry ID 추가
    			await this.client.rpush(pelKey, entryKey);
    			// event_status와 event_retries 업데이트
    			await this.client.hset(entryKey, "event_status", "processing");
    			await this.client.hincrby(entryKey, "event_retries", 1);
    			entries.push([entryKey, fields]);
    			}
    }
    ```
    
    PEL은 Redis List으로 구성했다.
    
    이후 xack 메소드를 구현했다.
    
    ```tsx
    async _xack(streamKey: string, entryKey: string) {
        const pelKey = `${streamKey}:pel`;
        await this.client.lrem(pelKey, 1, entryKey);
        await this.client.hset(entryKey, "event_status", "acknowledged");
      }
    ```
    
    PEL에서 Entry를 제거하고 `event_status` 를 acknowledged로 업데이트 해준다.
    
2. ACK Timeout 구현
    
    xread 시, 해당 Entry에 대해 TTL을 가진 해시키를 Redis에 생성하도록 하였다.
    
    ```tsx
    // xread 일부분
    if (entryKey) {
    		const fields = await this.client.hgetall(entryKey);
    		if (fields.event_status === "pending") {
    				await this.client.rpush(pelKey, entryKey);
    				// TTL 키 설정
            await this.client.set(`${pelKey}:${entryKey}`, "pending", "EX", 60);
    
            await this.client.hset(entryKey, "event_status", "processing");
            await this.client.hincrby(entryKey, "event_retries", 1);
            entries.push([entryKey, fields]);
    		}
    }
    ```
    
    그리고 PEL을 확인하고 TTL을 가진 해시키를 확인하여 `acknowledged` 되지 않은 Entry를 다시 Stream에 넣는 lua 스크립트를 작성하였다.
    
    ```lua
    -- redis timeout scheduler
    local streamKey = 'stream:' .. KEYS[1]
    local pelKey = streamKey .. ':pel'
    
    -- pel 확인 스크립트
    local message = redis.call('LINDEX', pelKey, 0)
    if message then
        if redis.call('EXISTS', pelKey .. message) ~= 1 then
            redis.call('RPOPLPUSH', pelKey, streamKey)
            redis.call("HSET", message, 'event_status', 'pending')
        end
    end
    
    -- EXECUTE COMMAND : redis-cli --eval ./test_key.lua users
    ```
    
    위의 lua 스크립트를 Redis 서버의 crontab을 이용하여 스케줄링한다.
    
    ```bash
    * * * * * /bin/bash -c "redis-cli --eval redis-timeout-scheduler.lua users"
    ```
# Redis에서의 트랜잭션

기본적으로 Redis는 싱글 쓰레드에서 작동한다.

따라서 단일 Redis 클러스터 사용 시에는 동시성 문제가 발생할 확률이 적다.

만약 분산 클러스터 환경에서의 동시성 문제는 분산락 라이브러리인 `redlock`을 고려할 수 있다.

다만 다음과 같은 경우 단일 클러스터에서도 문제가 발생할 수 있다.

## 원자적 명령

여러 개의 명령이 순차적으로 이루어지는 트랜잭션이 필요한 경우에는, 명령의 원자성이 보장되지 않기에 동시성 문제가 발생할 수 있다.

```tsx
const value = await redis.get('key');
await redis.set('key', value + 1);
```

위의 예시는 key의 value를 가져와 1을 더하여 다시 저장하고 있다.

이때 value 값을 가져오는 순간, 다른 클라이언트에서 `value`를 업데이트하게 된다면 동시성 문제가 발생하게 된다.

따라서 위의 두 명령을 하나로 합친 `incr`과 같은 명령을 통해 원자성을 유지해야한다.

하지만 모든 명령 구성을 원자적으로 대체할 수는 없다.

따라서 다음과 같은 방법으로 redis의 트랜잭션을 구성할 수 있다.

## setNX를 이용한 lock

가장 간단한 방법은 변경하고자 하는 key에 lock을 거는 것이다.

redis의 setNX는 key가 이미 존재하면 key 생성에 실패한다.

이를 이용하여 특정 key에 lock을 걸 수 있다.

```tsx
const acquireLock = async (key: string): Promise<boolean> => {
  const result = await redis.set(`lock:${key}`, 'lock', 'PX', 1000, 'NX');
  return result === 'OK';
};

const releaseLock = async (key: string, identifier: string): Promise<void> => {
	redis.del(`lock:${key}`);
};
```

위의 코드에서 특정 key에 대해 `lock:${key}`라는 추가적인 key를 setNX를 이용하여 생성한다.

이때 key 생성에 실패하게 되면, 누군가가 이미 lock을 걸어놓은 상태가 되는 것이다.

lock을 release하는 법은 단순하게 `lock:${key}`를 삭제하면 된다.

## Lua 스크립트

lua 스크립트는 redis 서버에서 실행가능한 스크립트이다.

이를 이용하여 여러 개의 redis를 하나의 lua 스크립트로 모아서 원자적으로 실행할 수 있게한다.

### Lua 스크립트 작성법

Lua 스크립트에서 Redis 명령어는 `redis.call` 또는 `redis.pcall` 로 호출할 수 있다.

```tsx
local val1 = tonumber(redis.call('GET', KEYS[1]))
local val2 = tonumber(redis.call('GET', KEYS[2]))
local result = val1 + val2
redis.call('SET', KEYS[3], result)
return result
```

스크립트 자체 문법에 대해 좀 더 공부할 필요가 있어 보인다.

### ioredis를 이용한 Lua 스크립트 실행

ioredis에서 lua 스크립트 실행은 다음 두 가지 방식을 사용할 수 있다.

**`defineCommand` 메소드**

```tsx
redis.defineCommand('sumKeys', {
  numberOfKeys: 3,
  lua: `
    local val1 = tonumber(redis.call('GET', KEYS[1]))
    local val2 = tonumber(redis.call('GET', KEYS[2]))
    local result = val1 + val2
    redis.call('SET', KEYS[3], result)
    return result
  `
});

const result = await redis.sumKeys('key1', 'key2', 'resultKey');
```

위의 코드에서 `defineCommand`를 통해 `sumKeys`라는 명령을 만들게 된다.

이때 `numberOfKeys`를 통해 파라미터로 받을 key의 개수를 지정할 수 있고, 전달받은 key들은 `KEYS[1]` 형태로 스크립트에서 사용하게된다.

**`eval` 메소드**

```tsx
const luaScript = `
      local val1 = tonumber(redis.call('GET', KEYS[1]))
      local val2 = tonumber(redis.call('GET', KEYS[2]))
      local result = val1 + val2
      redis.call('SET', KEYS[3], result)
      return result
    `;

const result = await redis.eval(luaScript, 3, 'key1', 'key2', 'resultKey');
```

위와 같이 lua 스크립트를 지정하고 eval 메소드를 통해 스크립트와 파라미터를 전달하여 실행하는 방식이다.

## Redis 트랜잭션

Redis에서 트랜잭션을 구현하는 방법은 두 가지가 있다.

### MULTI / EXEC 방식(기본)

`MULTI`로 트랜잭션을 시작하고 여러 명령을 큐에 담는다.

이후 `EXEC`로 트랜잭션을 완료하면서 모든 명령을 실행한다.

```tsx
const results = await redis.multi() // 명령어 담기
      .set('key1', 10)
      .set('key2', 20)
      .incr('key1')
      .incr('key2')
      .exec(); // 모든 명령어를 실행
```

이 경우 여러 명령을 조합하여 실행할 수는 있으나 트랜잭션에 포함되지 않은 명령에 대해 데이터 불일치가 발생할 수 있다.

아래의 **WATCH 포함 방식**의 예시에서 `redis.get`을 통해 값을 가져오고 `newVal1, newVal2`를 생성하는 과정에서 기존 값(`val1, val2`)이 변경되지 않음을 보장할 수 없다는 이야기이다.

### WATCH 포함 방식

**MULTI / EXEC 방식**에서 `WATCH` 명령을 추가적으로 사용한다.

`WATCH` 명령을 이용한 지정된 key를 감시하며, key가 변경될 경우 트랜잭션을 중단한다.

<aside>
💡

**낙관적 잠금(Optimistic Locking)**

데이터 충돌이 드물 것이라고 가정하고, 충돌이 발생했을 때 이를 감지하고 해결하는 방식

</aside>

```tsx
// 감시할 키 설정
await redis.watch('key1', 'key2');

// key1과 key2 값을 가져옴
const val1 = await redis.get('key1');
const val2 = await redis.get('key2');

const newVal1 = parseInt(val1) + 1;
const newVal2 = parseInt(val2) + 1;

// 트랜잭션
const results = await redis.multi()
  .set('key1', newVal1)
  .set('key2', newVal2)
  .exec();
```

위와 같이 감시 key를 설정하게 되고, key의 값이 변경되면 트랜잭션의 `results`값이 `null`이 된다.

## LUA 스크립트 vs Redis 트랜잭션

| **특징** | **Lua 스크립트** | **Redis 트랜잭션**  |
| --- | --- | --- |
| **복잡한 논리 구현** | 스크립트로 구현가능 | 클라이언트에서 구현 필요 |
| **성능** | 한 번에 스크립트 형식으로 전달 가능 | 여러 개의 명령을 예약 후 `EXEC`를 실행하여 처리, 네트워크 왕복 발생 |
| **실패 처리** | 하나의 명령 실패 시, 스크립트 전체가 실패 | 하나의 명령이 실패되더라도 나머지 명령은 실행됨 |
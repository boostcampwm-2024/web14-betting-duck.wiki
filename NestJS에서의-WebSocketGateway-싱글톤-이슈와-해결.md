## NestJS에서의 WebSocketGateway 싱글톤 이슈와 해결 방법

### 문제 상황
NestJS를 사용하여 @WebSocketGateway()를 활용한 WebSocket 서버를 구현하던 중, BetGateway와 같은 서비스가 싱글톤으로 동작하지 않는 문제가 발생

### 에러 상황
socket 테스트 중 하나의 요청에 두 개의 응답이 오는 것을 에러가 발생
<img width="1000" alt="스크린샷 2024-11-18 오후 11 25 04" src="https://github.com/user-attachments/assets/b9bbb05c-ddcd-439e-96da-08419df2901a">

하나의 클라이언트에 소켓이 두 번 열리는 것을 확인

<br>

<img width="341" alt="스크린샷 2024-11-18 오후 11 30 23" src="https://github.com/user-attachments/assets/80838999-1916-468f-b725-be338bcceabd">

<br>

### 원인
@Injectable()을 사용하여 서비스를 싱글톤처럼 만들었지만, 독립적으로 인스턴스화되는 문제가 생김.
> bet.gateway.ts
```ts
@WebSocketGateway({ namespace: "api/betting", cors: true })
@Injectable()
export class BetGateway implements OnGatewayConnection, OnGatewayDisconnect {
  @WebSocketServer()
  server: Server
```


<br>

BetModule, BetRoomModule 등 여러 모듈에서 BetGateway를 사용하면서 싱글톤 패턴이 제대로 적용되지 않은 것을 파악

> bet.module.ts
```ts
@Module({
  imports: [RedisManagerModule],
  providers: [BetGateway],
})
export class BetModule {}
```

> bet-room.module.ts
```ts
@Module({
  imports: [
    TypeOrmModule.forFeature([BetRoom, User, BetResult]),
    RedisManagerModule,
  ],
  controllers: [BetRoomController],
  providers: [
    BetRoomService,
    BetRoomRepository,
    UserRepository,
    BetResultRepository,
    BetGateway,
  ],
})
export class BetRoomModule {}
```


<br>

### 문제 분석
NestJS에서 @Injectable() 데코레이터는 기본적으로 싱글톤 패턴을 따르지만, 서비스가 다른 모듈에서 여러 번 인스턴스화될 경우 싱글톤처럼 동작하지 않는다는 개념을 간과했음.
```ts
@Module({
  providers: [BetGateway], // BetGateway 인스턴스 생성
})
export class ModuleA {}

@Module({
  providers: [BetGateway], // 또 다른 BetGateway 인스턴스 생성
})
export class ModuleB {}
```

각각 독립적인 WebSocket 서버가 생성 되어버림.


#### 모듈의 의존성 주입 스코프
각 모듈 내에서 제공된 서비스는 **모듈 스코프 내에서** 인스턴스화
다른 모듈에서 BetGateway를 다시 import하면 별도의 인스턴스가 생성됨.

#### WebSocketGateway의 특성
@WebSocketGateway()가 붙은 클래스는 WebSocket 연결 관리를 담당하기 때문에, 각 모듈마다 별도의 WebSocket 서버 인스턴스를 생성.


### 해결 방법
#### 공유 모듈로 만들기
 BetGateway를 별도의 공유 모듈로 분리하고, 다른 모듈들이 이를 import하여 동일한 인스턴스를 공유.

> bet.module.ts
```ts
@Module({
  imports: [RedisManagerModule],
  providers: [BetGateway], // 공유 모듈에서 BetGateway 제공
  exports: [BetGateway], // BetGateway를 다른 모듈에서 사용할 수 있도록 exports
})
export class BetGatewayModule {}
```
BetRoomModule에서 BetModule을 import하여 BetGateway를 공유

> bet-room.module.ts
```
@Module({
  imports: [
    TypeOrmModule.forFeature([BetRoom]),
    BetModule,  // BetModule을 import하여 BetGateway 공유
  ],
  controllers: [BetRoomController],
  providers: [BetRoomService, BetRoomRepository],
})
export class BetRoomModule {}
```

#### 루트 모듈에서 한 번만 제공하기

```ts
@Module({
  imports: [RedisManagerModule],
  providers: [BetGateway], // 루트 모듈에서 한 번만 제공
})
export class AppModule {}
```

공유 모듈로 만들어 에러를 해결함.


### 결론
@Injectable()이 붙은 클래스는 기본적으로 싱글톤처럼 동작하지만, 모듈 내에서만 해당 인스턴스를 공유한다. 다른 모듈에 제공되는 경우 인스턴스가 여러 개 생성될 수 있다.


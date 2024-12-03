
### 네트워크 요청 캐싱이 필요해졌다.

저희의 서비스는 기본적으로 모든 페이지가 사용자가 인증을 받고 인가가 가능해져야 페이지를 이용할 수 있게 끔 기능이 제한이 되어 있습니다. 그렇다 보니 모든 페이지에서 사용자가 인증을 받은 사용자인지 확인을 할 필요가 있었고 저희는 이러한 인증을 API 에 요청을 보냈을 경우 해당 요청에 Cookie 값이 포함되어 있는 지 아닌 지를 기준으로 인증을 진행하였습니다.

![auth-network-request](https://github.com/user-attachments/assets/d5cde909-52ac-40e3-9032-08f4cb8ea005)

![auth-network-request-2](https://github.com/user-attachments/assets/48e05ea3-6303-4381-a4c5-66db24f96a36)

하지만 이러한 작업들을 캐싱하기 이전에는 위와 같이 사용자의 상태가 변화되지 않은 상태임에도 불구하고 계속해서 같은 작업을 반복해야 하는 작업을 가져야 했습니다. 

매 페이지 전환마다 새로운 인증 요청이 발생하면서, 사용자의 인증 상태가 변경되지 않았음에도 평균적으로 300ms 정도의 추가 로딩 시간이 발생했습니다. 베팅 서비스의 특성상 사용자들이 빠르게 여러 베팅룸을 오가며 실시간 정보를 확인해야 하는데, 이러한 지연은 사용자 경험을 저해하는 요소였습니다.

그래서 저희는 이 부분을 어떻게 해결할 수 있을 지에 대해서 고민하였습니다. 그래서 저희는 인증 상태가 갖는 특징에 대해서 생각 하였고 인증 상태는 보통 세션이 유지되는 동안 변경되지 않는 정보라고 판단 했습니다.

그렇기 때문에 저희는 `tanstack query`를 활용하여 캐싱을 진행해야 겠다고 판단 했습니다. 사용자의 상태가 변화되지 않았을 경우 새로운 네트워크 요청은 불필요하기 때문에  를 활용하여 캐싱을 진행하는 것이 좋을 것이라고 판단하였습니다. 또한 불필요한 인증 요청을 줄이면서도 필요할 때 (예: 로그아웃, 세션 만료 등) 자동으로 캐시를 무효화하는 방법을 이용하여 성능을 개선 시키고자 하였습니다.

### 잠깐 여기서 localStorage나 sessionStorage를 활용하면 안될까?

저희의 이번 프로젝트의 목적은 기본에 충실하기 였습니다. 그래서 최소한으로 패키지를 사용하는 것을 목적으로 하였기 때문에 단순히 요청에 대한 캐싱을 진행하기 위해서는 localStorage나 sessionStorage를 활용하면 안되는 지에 대해서 잠깐 고민해보았습니다.

하지만 이러한 부분에 대해서는 다음 글(링크) 에 localStorage를 sessionStorage 활용하는 것의 장단점에 대해서 다루었으니 참고해주시면 감사하겠습니다!

### 결과적으로 캐싱을 성공했다.

![after-using-tanstack-query](https://github.com/user-attachments/assets/737c2b48-02f1-41f0-8e82-47ca789b0e5d)

![after-using-tanstack-query2](https://github.com/user-attachments/assets/974a566c-f543-4fc9-8ef8-251ddc362e4b)
]

tanstack query의 어떤 것을 활용하여 캐싱을 진행하였는지에 대해서 자세하게 다루기 이전에 캐싱을 진행한 결과는 확실 했습니다.

사용자의 상태가 이전 상태와 변화가 없을 경우에는 추가적인 네트워크 요청을 요청하지 않았고 사용자의 상태의 변화가 필요할 경우에는 캐싱되어 있는 데이터를 무효화한 후 다시 데이터를 업데이트하고 캐싱하는 과정을 거쳐서 성능을 개선하는데 성공 했습니다. 이제부터 tanstack query 가 어떤 작업을 해주었기 때문에 문제를 해결할 수 있었는지 살펴보겠습니다.

### tanstack query

```
- Caching... (possibly the hardest thing to do in programming)
- Deduping multiple requests for the same data into a single request
- Updating "out of date" data in the background
- Knowing when data is "out of date"
- Reflecting updates to data as quickly as possible
- Performance optimizations like pagination and lazy loading data
- Managing memory and garbage collection of server state
- Memoizing query results with structural sharing
```

위의 글은 tanstack query 에서 이야기하는 장점에 대한 이야기 입니다. 저희는 이 중 1번, 5번, 6번, 8번의 문제를 해결하지 못했고 이러한 문제를 해결하기 위하여 tanstack query 를 사용하였습니다.

```js
const result = await context.queryClient.ensureQueryData(authQueries);
const parsedResult = AuthStatusTypeSchema.safeParse(result);
if (!parsedResult.success) {
  return {
    isAuthenticated: false,
    userInfo: {
      message: "로그인이 필요합니다.",
      role: "guest",
      nickname: "",
      duck: 0,
    },
  };
}
```

이번 글이 tanstack query 의 사용법에 대해서 이야기하는 글이 아니기 때문에 어떤 방법을 사용하였고 이 방법이 어떻게 문제를 해결하는지에 대한 것을 중심으로 이야기 하겠습니다. 저희는 우선 가장 먼저 패키지를 실행하여 root 파일이 실행될 경우 해당 쿼리문을 실행 시켜주었습니다.

```jsx
component: () => (
  <QueryClientProvider client={queryClient}>
    <LayoutProvider>
        <RootLayout>
          <RootHeader />
          <RootSideBar />
          <Outlet />
        </RootLayout>
    </LayoutProvider>
  </QueryClientProvider>
)
```

Tanstack Query는 `QueryClient` 라는 중앙 관리자가 존재합니다. 해당 중앙 관리자는 `QueryCache` 라는 특별한 저장소를 생성하여 데이터를 관리합니다.

![queryclient](https://github.com/user-attachments/assets/44f0a9ae-e0e5-4736-87c7-ec2a0071eab6)

위의 간단한 그림과 코드를 보면 알 수 있듯이 tanstack query에서 핵심이 되는 것은 `QueryClient` 입니다. 쿼리문 내에서의 모든 작업들은 `QueryClient` 를 중심으로 작업이 이루어지고 있다는 것을 알 수 있습니다.

tanstack query는 크게 3가지의 캐싱 카테고리로 캐싱 전략을 구분해볼 수 있습니다. 선언적 캐싱은 useQuery와 같은 훅을 사용하는 방식입니다. 컴포넌트 내에서 데이터를 가져오고 캐시를 관리하는 방법에 해당합니다.

```jsx
function RootHeader() {
  const { data: authData } = useQuery({
    queryKey: authQueries.queryKey,
    queryFn: authQueries.queryFn,
    initialData: authQueries.initialData,
  });
}
```


```js
const authQueries: EnsureQueryDataOptions = {
  queryKey: ["auth"],
  queryFn: checkAuthStatus,
  staleTime: 5 * 60 * 1000,
};

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      retry: false,
      refetchOnWindowFocus: false,
    },
  },
});
```


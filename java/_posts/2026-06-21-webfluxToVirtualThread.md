---
layout: post
title: "[JAVA] WebFlux를 가상 스레드로 바꾸고 40% 빨라졌다 : 정말 가상 스레드 덕분일까?"
description: "WebFlux 서비스를 가상 스레드로 전환해 응답시간을 40% 줄인 뒤, 무엇이 빨라지게 했는지 로컬에서 하나씩 나눠서 확인해본 기록"
tags: [JAVA, Redis, Thread]
categories: [java]
comments: true
---

작년에 [가상 스레드로 바꿨더니 느려졌던 이야기](/java/2025-02-05-virtualThread/)를 쓴 적이 있다.

그 글의 결론은 "여전히 webflux 보다는 성능이 좋지는 않다" 였다.

그 뒤에 WebFlux로 돌던 다른 서비스 하나를 가상 스레드로 옮겼는데, 이번에는 결과가 반대로 나왔다.

평균, P50부터 P99까지 **전 구간의 응답시간이 40% 안팎으로 줄었다.**

기분은 좋은데 찜찜했다. 저번엔 느렸는데 이번엔 왜 빠를까?

-----

## 애초에 빨라지려고 바꾼 건 아니었다

전환한 이유는 성능보다 개발 생산성이었다.

WebFlux는 코드를 읽기도 어렵고, 디버깅도 어렵고, 중간에 블로킹 코드가 하나만 섞여도 문제가 된다.

가상 스레드는 그냥 위에서 아래로 읽히는 코드를 쓰면 된다.

옮기면서 바뀐 건 크게 세 가지

1. WebFlux → 가상 스레드

2. 일부 API의 레디스 조회를 GET 여러 번에서 MGET 한 번으로 변경

3. 안 쓰는 소스 정리

레디스 조회에는 WebFlux 때도, 가상 스레드로 옮긴 뒤에도 똑같이 redisTemplate을 썼다.

한꺼번에 바꿨으니 "가상 스레드로 바꿔서 40% 빨라졌다"고 말하기엔 섞인 게 너무 많다.

당시에는 "WebFlux에서 reactiveRedisTemplate이 아닌 redisTemplate을 쓴 게 병목이었는데 해소됐다" 정도로만 정리하고 넘어갔다.

그래서 이번에 로컬에서 하나씩 나눠서 돌려봤다.

-----

## WebFlux에서 redisTemplate을 쓰면

WebFlux는 보통 CPU 코어 수만큼의 이벤트 루프 스레드로 모든 요청을 처리한다.

redisTemplate은 결과가 올 때까지 스레드를 붙잡고 기다리는 블로킹 방식이다. 몇 개 없는 스레드가 레디스 응답을 기다리느라 멈춰버린다.

레디스는 워낙 빠르니까 괜찮지 않을까? 돌려봤다.

- WebFlux가 쓰는 Reactor Netty로 작은 서버를 띄움 (이벤트 루프 스레드 10개)
- 요청 하나당 700바이트 정도의 JSON 30개를 조회, 동시 요청 100개
- 레디스 응답을 일부러 1ms, 5ms씩 늦춰봄
- 레디스를 아예 안 쓰는 요청도 같이 보내봄

평균 응답시간 (ms)

| 레디스 지연 | WebFlux + redisTemplate | 가상 스레드 + redisTemplate |
|---|---|---|
| 없음 | 4.78 | 3.24 |
| 1ms | 16.39 | 3.87 |
| 5ms | 81.08 | 7.29 |

(세 번씩 돌린 중간값)

레디스가 고작 1ms 늦어졌는데 WebFlux는 12ms 가까이 느려졌다. 가상 스레드는 거의 그대로.

더 심각한 건 **레디스를 쓰지도 않는 요청**이다.

| 레디스 지연 | WebFlux + redisTemplate | 가상 스레드 + redisTemplate |
|---|---|---|
| 없음 | 4.42 | 0.52 |
| 1ms | 14.41 | 0.32 |
| 5ms | 69.54 | 0.27 |

아무 상관 없는 요청까지 같이 기다렸다. 스레드가 전부 레디스를 기다리고 있으니 받아줄 스레드가 없는 것이다.

가상 스레드도 redisTemplate을 쓰면 멈추는 건 똑같다. 하지만 기다리는 동안 실제 스레드(플랫폼 스레드)를 반납하니까 그 사이에 다른 요청이 돌 수 있다.

같은 redisTemplate인데 어디서 돌리느냐에 따라 이렇게 달라진다.

-----

## 그럼 reactiveRedisTemplate으로 바꿨으면 됐을까

WebFlux에는 원래 짝이 되는 reactiveRedisTemplate이 있다. 조회를 던져놓고 스레드를 바로 돌려주니 이벤트 루프가 멈추지 않는다.

그런데 이것도 돌려보니 생각만큼 빠르지 않았다.

레디스에서 값을 가져오면 바이트를 객체로 바꾸는 작업(역직렬화)을 해야 한다. 값이 JSON이면 파싱하는 데 CPU를 꽤 쓴다.

이 작업을 **어떤 스레드가 하는지** 찍어봤다.

```java
static class PrintSerializer extends StringRedisSerializer {
    @Override
    public String deserialize(byte[] bytes) {
        System.out.println(Thread.currentThread());
        return super.deserialize(bytes);
    }
}
```

동시에 3번씩 조회한 결과

```text
// reactiveRedisTemplate
Thread[#32,lettuce-nioEventLoop-4-2,5,main]
Thread[#32,lettuce-nioEventLoop-4-2,5,main]
Thread[#32,lettuce-nioEventLoop-4-2,5,main]

// 가상 스레드에서 redisTemplate
VirtualThread[#33]/runnable@ForkJoinPool-1-worker-1
VirtualThread[#36]/runnable@ForkJoinPool-1-worker-3
VirtualThread[#35]/runnable@ForkJoinPool-1-worker-2
```

reactiveRedisTemplate은 세 번 다 같은 스레드다.

Lettuce는 기본적으로 커넥션 하나를 같이 쓰고, 커넥션 하나는 이벤트 루프 스레드 하나가 담당한다.

그 스레드가 레디스에서 데이터를 받는 일도 하고 **JSON 파싱까지 혼자 다 한다.** CPU 코어가 아무리 많아도 여기는 한 줄 서기다.

redisTemplate은 이벤트 루프가 바이트만 넘겨주고, 파싱은 조회를 요청한 스레드가 각자 한다.

![redis_decode_thread](/assets/img/20260621/redis_decode_thread.svg)

### 얼마나 차이가 날까

이번에는 서버 없이 레디스 조회만 떼어놓고 쟀다. 똑같이 700바이트 정도의 JSON을 요청 하나당 30개씩 MGET으로 조회했다.

평균 응답시간 (ms)

| 동시 요청 | reactiveRedisTemplate | redisTemplate + 가상 스레드 |
|---|---|---|
| 1 | 0.14 | 0.18 |
| 20 | 1.67 | 0.56 |
| 100 | 8.39 | 3.65 |

(세 번씩 돌린 중간값, CPU 10코어)

한가할 때는 차이가 없다. 오히려 리액티브가 아주 조금 빠르다.

그런데 요청이 몰리면 2~3배까지 벌어진다.

동시 요청이 20에서 100으로 5배가 되니 리액티브의 응답시간도 5배가 됐다. 초당 처리량은 12,000건 정도에서 더 늘지 않았다.

스레드 하나가 할 수 있는 만큼은 이미 다 하고 있었던 것이다.

-----

## 그럼 가상 스레드 덕분인가?

여기까지만 보면 "역시 가상 스레드" 하고 끝낼 수 있는데, 하나 더 돌려봤다.

Lettuce에는 결과를 이벤트 루프가 아닌 다른 스레드들에게 넘겨주는 옵션이 있다.

```java
LettuceClientConfiguration.builder()
    .clientOptions(ClientOptions.builder()
        .publishOnScheduler(true)   // 기본값은 false
        .build())
    .build();
```

reactiveRedisTemplate 코드는 그대로 두고 이 옵션만 켰다.

| 동시 요청 | 리액티브 (기본) | 리액티브 + publishOnScheduler | 가상 스레드 |
|---|---|---|---|
| 1 | 0.14 | 0.15 | 0.18 |
| 20 | 1.67 | 0.57 | 0.56 |
| 100 | 8.39 | 2.67 | 3.65 |

...가상 스레드랑 비슷하다.

정리하면 이렇다.

| | 레디스를 기다리는 동안 | JSON 파싱 |
|---|---|---|
| WebFlux + redisTemplate | **몇 개 없는 스레드가 멈춤** | 각자 |
| WebFlux + reactiveRedisTemplate | 안 멈춤 | **스레드 하나가 전부** |
| WebFlux + reactiveRedisTemplate + publishOnScheduler | 안 멈춤 | 여러 스레드가 나눠서 |
| 가상 스레드 + redisTemplate | 멈춰도 부담 없음 | 각자 |

우리는 첫 번째 줄에서 마지막 줄로 옮겨온 것이다.

그러니까 가상 스레드가 특별히 빨라서가 아니라, **레디스를 기다리느라 몇 개 없는 스레드가 멈추는 일이 없어져서** 빨라진 것이다.

WebFlux를 그대로 두고 reactiveRedisTemplate으로 바꾼 다음 옵션 하나만 켰어도 이 부분은 해결됐을지도 모른다. 조금 허무하다.

-----

## MGET 효과도 따로 있었다

기존에 상품 가격을 조회하는 API 하나는 상품마다 가상 스레드를 하나씩 띄워서 GET을 호출하고 있었다.

예전에 [레디스 조회를 병렬로 바꿔서 효과를 봤던 글](/java/2024-11-06-Unknownredisexception/)과 같은 방식이다.

새 API에서는 MGET으로 한 번에 가져오도록 바꿨다.

```java
// 기존 : 상품마다 GET
try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (String key : keys) {
        executor.submit(() -> redisTemplate.opsForValue().get(key));
    }
}

// 변경 : 한 번에 MGET
List<Item> items = redisTemplate.opsForValue().multiGet(keys);
```

이것도 30개씩 조회하는 걸로 돌려봤다. 평균 응답시간 (ms)

| 동시 요청 | GET 하나씩 순서대로 | GET 병렬 (가상 스레드) | MGET |
|---|---|---|---|
| 1 | 1.71 | 0.31 | 0.17 |
| 20 | 5.16 | 3.81 | 0.64 |
| 100 | 19.85 | 20.00 | 2.53 |

(MGET은 위의 가상 스레드와 같은 조건인데, 따로 잰 결과라 값이 조금 다르다)

동시 요청이 1일 때는 병렬 처리 효과가 확실하다. 예전 글에서 효과를 본 것도 틀린 건 아니었다.

그런데 요청이 100개 몰리면 순서대로 하는 거나 병렬로 하는 거나 똑같다.

병렬로 던져도 레디스가 받는 명령은 30개 그대로다. 기다리는 동안 노는 시간을 줄여줄 뿐, 일 자체가 줄어드는 게 아니다.

MGET은 명령 30개를 1개로 줄인다. 그래서 몰릴 때 더 차이가 난다.

실제로도 기존 API와 비교했을 때 평균은 절반으로, P50은 90% 넘게 줄었다.

다만 P90, P95는 15% 정도만 줄었다. 캐시에 없는 상품은 어차피 원본을 다시 조회해야 하니, 느린 요청은 레디스와 상관없는 곳에서 느렸던 게 아닐까 추측한다.

> 주의 : MGET에 키를 너무 많이 넣으면 레디스가 그걸 처리하는 동안 다른 명령이 기다린다. 많으면 나눠서 조회하자.

-----

## 그래서 가상 스레드는 필요 없었나

그렇지는 않다.

redisTemplate을 계속 썼는데도 병목이 사라진 건 가상 스레드 덕분이 맞다.

가상 스레드라서 블로킹 방식을 마음 편하게 쓸 수 있었고, reactiveRedisTemplate처럼 파싱이 한 스레드에 몰릴 걱정도 없다.

publishOnScheduler 같은 옵션을 몰라도 평범하게 쓴 코드가 알아서 잘 돌아간 셈이다.

원래 목적이었던 읽기 쉬운 코드도 얻었으니 전환 자체는 만족스럽다.

-----

## 정리

1. WebFlux에서 redisTemplate을 쓰면 이벤트 루프가 멈춰서 레디스와 상관없는 요청까지 느려진다

2. reactiveRedisTemplate은 멈추지 않는 대신, 기본 설정에서 역직렬화를 이벤트 루프 스레드 하나가 전부 한다

3. 값이 크고 요청이 몰리면 거기가 병목이 된다. 리액티브를 계속 쓴다면 publishOnScheduler를 확인해보자

4. 가상 스레드에서는 redisTemplate을 그대로 써도 둘 다 문제가 안 된다

5. 여러 건 조회는 병렬 GET보다 MGET. 병렬은 기다리는 시간만 줄이고, MGET은 일을 줄인다

6. 한꺼번에 여러 개를 바꾸고 빨라졌다면, 무엇 때문에 빨라졌는지는 따로 확인해야 한다

로컬에서 레디스 조회만 놓고 잰 결과라 실제 서비스의 40% 중에 각각 얼마씩인지는 모른다.

그래도 "가상 스레드로 바꿔서 빨라졌습니다" 하고 끝낼 뻔했는데, 돌려보길 잘했다.

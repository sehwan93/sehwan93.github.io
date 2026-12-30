---
layout: post
title: "[JAVA] Executors.newVirtualThreadPerTaskExecutor() 명시적 선언"
description: "가상 스레드로 바꾼 뒤 응답이 느려진 원인과 CompletableFuture에 실행기를 넘겨 개선한 과정"
tags: [JAVA]
categories: [java]
comments: true
---

웹플럭스로 작성되어있던 소스를 가상스레드로 컨버팅 하는 작업 중이였다.

사실 병렬처리로 인해 성능상 차이가 발생할 만큼의 API가 많이 존재하지 않기에 대부분 이슈가 없었으나

하나의 API에서 문제가 발생.

API 자체도 호출량이 많은데 해당 API 호출 시 20개정도의 API를 병렬로 호출해서 가공해서 데이터를 내려주는 API였다.

호출량이 많아지니까 레이턴시가 웹플럭스보다 2배가량 느려지기 시작. 원인을 찾아 헤맸다

-----

## 기존 소스

```java
    try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
        CompletableFuture<responseDto> firstApiResponse = CompletableFuture.supplyAsync(() ->
             service.getApi(reqDto));

        try {
            CompletableFuture<Void> allOfFuture = CompletableFuture.allOf(
                firstApiResponse
            );
            
            반복

            allOfFuture.get(5000, TimeUnit.MILLISECONDS);

            response.setResponse(firstApiResponse.get());
            반복
        } catch (Exception e ) {
            return response;
        } finally {
            executor.shutdown();
        }
    }
```

newVirtualThreadPerTaskExecutor를 만들지만 CompletableFuture 에다가 전달을 하지 않고있었다.

supplyAsync를 사용하면 기본적으로 ForkJoinPool.commonPool을 사용.

java 21이라고 해도 commonPool의 워커는 가상스레드가 아니라 플랫폼 스레드이고, 개수도 기본적으로 CPU 코어 개수를 기반으로 제한된다.


위의 소스에서 Thread.currentThread() 를 그대로 출력 할 경우

Thread[#107,ForkJoinPool.commonPool-worker-1,5,VirtualThreads]

위와 같이 나온다.

마지막의 VirtualThreads만 보고 버츄얼스레드로 돌고 있다고 착각.

(Thread.isVirtual()을 호출 할 경우 false가 나오긴 하더라.. 제대로 확인 안한 내 잘못이다)


### VirtualThreads는 왜 붙어있을까?

> 처음 글을 쓸 때는 챗GPT의 답변을 그대로 옮겨 적었는데, java 21에서 직접 돌려보니 틀린 내용이라 바로잡는다.

플랫폼 스레드를 출력하면 Thread[#번호,이름,우선순위,스레드 그룹] 형식으로 나온다.

즉 마지막 값인 VirtualThreads는 스레드의 종류가 아니라 **스레드 그룹의 이름**이다.

예제 코드로 확인해보자

```java
import java.util.concurrent.CompletableFuture;

public class CommonPoolExample {
    public static void main(String[] args) throws Exception {
        Runnable task = () -> {
            Thread current = Thread.currentThread();
            System.out.println(current);
            System.out.println("getName : " + current.getName());
            System.out.println("isVirtual : " + current.isVirtual());
        };

        if (args.length > 0) {
            // 가상스레드에서 supplyAsync, runAsync를 호출하는 경우
            Thread.ofVirtual().start(() -> CompletableFuture.runAsync(task).join()).join();
        } else {
            // 일반 스레드(main)에서 호출하는 경우
            CompletableFuture.runAsync(task).join();
        }
    }
}
```

워커 스레드는 한번 만들어지면 재사용되기 때문에 두 경우를 따로 실행해야 차이가 보인다. (스레드 번호는 실행 환경마다 다르다)

```text
// 가상스레드에서 호출 : java CommonPoolExample.java virtual
Thread[#30,ForkJoinPool.commonPool-worker-1,5,VirtualThreads]
getName : ForkJoinPool.commonPool-worker-1
isVirtual : false

// 일반 스레드에서 호출 : java CommonPoolExample.java
Thread[#28,ForkJoinPool.commonPool-worker-1,5,main]
getName : ForkJoinPool.commonPool-worker-1
isVirtual : false
```

워커 스레드를 만들게 한 쪽이 가상스레드면 VirtualThreads, main 스레드면 main이 붙는다. 어느 쪽이든 isVirtual()은 false.

그리고 가상스레드를 실행해주는 스케줄러도 ForkJoinPool이긴 하지만 commonPool과는 별개의 풀이다.

진짜 가상스레드를 출력하면 VirtualThread[#31]/runnable@ForkJoinPool-1-worker-1 처럼 앞부분부터 다르게 나온다.

결론 : 출력된 이름으로 판단하지 말고 isVirtual()로 확인하자.


-----

## 변경 소스

```java
    try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
        CompletableFuture<responseDto> firstApiResponse = CompletableFuture.supplyAsync(() ->
             service.getApi(reqDto), executor); // 명시적으로 가상 스레드 전달

        try {
            CompletableFuture<Void> allOfFuture = CompletableFuture.allOf(
                firstApiResponse
            );
            
            반복

            allOfFuture.get(5000, TimeUnit.MILLISECONDS);

            response.setResponse(firstApiResponse.get());
            반복
        } catch (Exception e ) {
            return response;
        } finally {
            executor.shutdown();
        }
    }
```

위와 같이 명시적으로 가상스레드를 전달하도록 수정하니 성능 개선 완료. 하지만 여전히 webflux 보다는 성능이 좋지는 않다.

thread pin 현상 때문일 것으로 추측 중. 

> 주의 : 위의 변경 소스는 5초 타임아웃이 걸려도 5초만에 응답이 나가지 않는다.

try 블록이 끝날 때 executor의 close()가 호출되는데, close()는 남아있는 작업이 전부 끝날 때까지 기다린다.

(기존 소스는 executor에 맡긴 작업이 없어서 바로 끝났다)

타임아웃 시 바로 응답하려면 finally에서 shutdown() 대신 shutdownNow()를 호출해서 남은 작업에 인터럽트를 걸어줘야 한다.

```java
        } finally {
            executor.shutdownNow();
        }
```

참고 : <https://waterfogsw.tistory.com/72>

참고 : <https://wedul.tistory.com/726>


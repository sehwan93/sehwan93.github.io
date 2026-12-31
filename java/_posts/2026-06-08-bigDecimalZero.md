---
layout: post
title: "[JAVA] BigDecimal 0원 비교 : ==도 틀리고 equals도 틀린다"
description: "BigDecimal이 0인지 비교할 때 ==는 물론 equals도 부족한 이유와, compareTo로 비교해야 하는 이유"
tags: [JAVA]
categories: [java]
comments: true
---

예전에 [수수료가 1원씩 어긋났던 글](/java/2021-01-08-javaDouble/)에서 돈 계산은 double 말고 BigDecimal을 쓰자고 했다.

이번에는 그 BigDecimal을 **비교하는 방법**에 대한 이야기.

객체를 ==로 비교하면 안 된다는 건 다들 안다. 그럼 equals로 바꾸면 끝일까?

String이라면 맞는데 **BigDecimal은 equals로도 부족하다.**

그리고 더 재미있는 건, ==로 비교해도 멀쩡하게 돌아갈 때가 있다는 것이다.

-----

## ==가 맞을 때도 있다

객체를 ==로 비교했으니 항상 false가 나와야 할 것 같은데, 그렇지도 않다.

```java
BigDecimal.ZERO == BigDecimal.valueOf(0)             // true
BigDecimal.valueOf(10) == BigDecimal.valueOf(10)     // true
BigDecimal.valueOf(11) == BigDecimal.valueOf(11)     // false
```

BigDecimal은 0부터 10까지를 미리 만들어두고 재사용한다. Integer가 -128부터 127까지 캐싱하는 것과 같은 이야기다.

그렇다고 0부터 10까지는 안심해도 되는 것도 아니다. new로 만들면 무조건 새 객체라서 0끼리 비교해도 false가 나온다.

```java
new BigDecimal("0") == BigDecimal.valueOf(0)         // false
```

문제는 테스트 코드다. 보통 BigDecimal.ZERO를 넣어서 테스트하는데, 이러면 **==로 비교해도 통과한다.**

테스트가 초록불이라고 안심할 수 없는 이유다.

-----

## 그럼 equals는?

가격은 보통 다른 API에서 JSON으로 받아온다. 0원이 어떤 모양으로 오느냐에 따라 결과가 달라지는지 돌려봤다.

| 0원이 들어온 모양 | == | equals | compareTo |
|---|---|---|---|
| BigDecimal.ZERO | O | O | O |
| JSON 숫자 0 | O | O | O |
| JSON 문자열 "0" | **X** | O | O |
| JSON 숫자 0.0 | **X** | **X** | O |
| JSON 숫자 0.00 | **X** | **X** | O |

(O는 0원으로 인식, X는 인식 못함. java 21, Jackson으로 파싱)

숫자 0으로 오면 ==도 맞는데, 따옴표 하나 붙었다고 틀린다.

==는 상대방이 JSON을 어떻게 만들어주느냐에 따라 맞기도 하고 틀리기도 하는 코드였다. 제일 찾기 힘든 종류의 버그다.

그리고 equals는 0.0과 0.00을 0원으로 보지 않는다.

BigDecimal의 equals는 값뿐만 아니라 **소수점 자릿수(scale)까지 같아야** 같다고 본다. 0은 자릿수가 0이고 0.00은 2라서 서로 다른 값이다.

### 0.00이 올 일이 있나?

원화만 쓰는데 0.00이 왜 나오나 싶지만, 계산하다 보면 쉽게 나온다.

```java
new BigDecimal("1000.00").subtract(new BigDecimal("1000.00"))   // 0.00
BigDecimal.valueOf(1000).multiply(new BigDecimal("0.0"))        // 0.0
BigDecimal.valueOf(0.0)                                         // 0.0
```

셋 다 equals(BigDecimal.ZERO)는 false다.

할인율을 곱하거나 소수점이 있는 금액끼리 빼기만 해도 equals로는 못 잡는 0원이 만들어진다.

-----

## compareTo로 비교하자

compareTo는 자릿수를 무시하고 값의 크기만 비교한다. 같으면 0이 나온다.

```java
static boolean isZero(BigDecimal value) {
    return value != null && value.compareTo(BigDecimal.ZERO) == 0;
}
```

주의할 점은 null

Objects.equals는 null이 들어와도 false를 돌려주지만, compareTo는 value가 null이면 NullPointerException이 난다.

equals를 compareTo로 바꾸기만 하면 멀쩡하던 코드에서 에러가 날 수 있으니 null 체크를 같이 넣어야 한다.

0인지만 확인할 거면 부호를 알려주는 signum()을 써도 된다. 0이면 0이 나온다.

```java
value.signum() == 0
```

### Set에 넣을 때도 조심

equals를 쓰는 곳은 전부 같은 문제가 있다.

```java
List<BigDecimal> prices = List.of(new BigDecimal("1.0"), new BigDecimal("1.00"));

new HashSet<>(prices).size();   // 2 (equals로 비교)
new TreeSet<>(prices).size();   // 1 (compareTo로 비교)
```

중복을 제거하려고 HashSet에 넣었는데 1.0과 1.00이 둘 다 남는다. List의 contains도 마찬가지.

-----

## 정리

1. ==는 같은 객체인지 비교한다. valueOf로 만든 0부터 10까지는 캐싱되어 있어서 우연히 맞기도 한다

2. equals는 소수점 자릿수까지 비교한다. 0과 0.00은 다르다

3. 값을 비교할 때는 compareTo, null 체크는 꼭 같이

돈 계산은 BigDecimal로 해야 한다는 건 다들 아는데, 비교하는 방법은 은근히 놓치기 쉽다.

코드 리뷰에서 BigDecimal 옆에 ==나 equals가 보이면 한 번 더 들여다보자.

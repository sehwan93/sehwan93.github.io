---
layout: post
title: "[Redis] Redis Enterprise 전환기 : 모든 키에 prefix 붙이기, 그리고 메모리 범인 찾기"
description: "계정마다 쓸 수 있는 키가 정해진 레디스로 옮기면서 서비스 코드를 고치지 않고 모든 키에 prefix를 붙인 방법과, 메모리를 많이 쓰는 서비스를 찾아낸 과정"
tags: [JAVA, Redis]
categories: [java]
comments: true
---

쓰고 있던 레디스(OSS)를 Redis Enterprise로 옮기게 됐다.

레디스를 준비하는 건 인프라팀이 했고, 나는 우리 팀 서비스들을 옮기는 걸 맡았다.

접속 정보만 바꾸면 되는 작업처럼 보이지만, 옮기기 전에 꼭 챙겨야 하는 게 하나 있었다.

-----

## 계정마다 쓸 수 있는 키가 정해져 있다

새 레디스는 계정에 **키 prefix 권한**이 걸려있었다. 정해진 prefix로 시작하는 키만 읽고 쓸 수 있다.

여러 팀이 같이 쓰더라도 남의 키를 실수로 덮어쓰거나 지울 일이 없으니 좋은 구조다.

레디스의 ACL 기능이라 로컬에서도 똑같이 만들어볼 수 있다. (prefix와 계정은 예제)

```text
// redis-cli에서 실행. shop: 으로 시작하는 키만 쓸 수 있는 계정
> ACL SETUSER shop on >local-test ~shop:* +@all
```

이 계정으로 접속해서 써보면

```text
> SET item:1 v
NOPERM No permissions to access a key

> SET shop:item:1 v
OK
```

prefix가 없으면 바로 에러가 난다. 쓰기뿐만 아니라 읽기도 안 된다.

즉 옮기기 전에 **모든 서비스의 모든 키**에 prefix가 붙어있어야 한다.

-----

## 키를 만드는 곳이 한두 군데가 아니다

서비스는 여러 개고, 키를 만드는 코드는 여기저기 흩어져 있다.

하나씩 찾아서 고치면 언젠가 하나는 빠뜨린다. 그리고 빠뜨린 건 운영에서 NOPERM으로 만나게 된다.

그래서 서비스 코드는 건드리지 않고, 팀에서 같이 쓰는 공통 라이브러리에서 한 번에 붙이기로 했다.

### 첫 번째 방법 : 캐시 어노테이션에서 붙이기

메서드에 어노테이션을 붙이면 결과를 캐싱해주는 기능이 있는데, 여기서 키를 만들 때 앞에 prefix를 넣는 방법이다.

수정은 한 줄이면 끝나지만, **redisTemplate을 직접 쓰는 코드에는 적용되지 않는다.**

이 방법은 하루 만에 폐기했다.

### 두 번째 방법 : 직렬화할 때 붙이기

redisTemplate은 키를 레디스로 보내기 전에 반드시 문자열을 바이트로 바꾼다(직렬화).

모든 키가 지나가는 길목이니 여기서 붙이면 빠질 수가 없다.

```java
public class PrefixKeySerializer extends StringRedisSerializer {

    private final String prefix;

    public PrefixKeySerializer(String prefix) {
        this.prefix = prefix;
    }

    @Override
    public byte[] serialize(String key) {
        return key == null ? null : super.serialize(prefix + key);
    }

    @Override
    public String deserialize(byte[] bytes) {
        String key = super.deserialize(bytes);
        return key != null && key.startsWith(prefix) ? key.substring(prefix.length()) : key;
    }
}
```

```java
redisTemplate.setKeySerializer(new PrefixKeySerializer("shop:"));
```

보낼 때 붙이고, 받을 때 떼어준다. 서비스 코드는 prefix가 있는지도 모른다.

```java
redisTemplate.opsForValue().set("item:2", "v2");   // 레디스에는 shop:item:2
redisTemplate.opsForValue().get("item:2");         // v2
redisTemplate.keys("item:*");                      // [item:1, item:2]
```

각 서비스는 라이브러리 버전만 올리면 된다.

-----

## 그래도 빠지는 곳이 있다

길목을 막았는데도 옆으로 새는 길이 몇 개 있다. 로컬에서 하나씩 확인해봤다.

### StringRedisTemplate

StringRedisTemplate은 만들어질 때 자기만의 직렬화 설정을 가지고 나온다.

redisTemplate에만 설정하면 여기는 그대로 NOPERM이 난다. 따로 넣어줘야 한다.

```java
StringRedisTemplate stringRedisTemplate = new StringRedisTemplate(connectionFactory);
stringRedisTemplate.setKeySerializer(new PrefixKeySerializer("shop:"));
```

우리도 redisTemplate을 먼저 적용하고 StringRedisTemplate은 다음 버전에서 추가했다.

### 바이트를 직접 넘기는 코드

파이프라인처럼 커넥션을 직접 쓰는 코드는 직렬화를 거치지 않는다.

```java
RedisSerializer<String> keySerializer = (RedisSerializer<String>) redisTemplate.getKeySerializer();

redisTemplate.executePipelined((RedisCallback<Object>) connection -> {
    // connection.stringCommands().set("item:9".getBytes(), value);         // prefix가 안 붙어서 NOPERM
    connection.stringCommands().set(keySerializer.serialize("item:9"), value);   // shop:item:9
    return null;
});
```

템플릿에 설정해둔 직렬화를 꺼내서 키를 만들면 된다.

### scan

keys()는 패턴에도 prefix를 붙여주지만 scan()은 안 붙여준다.

| 호출 | 결과 |
|---|---|
| keys("item:*") | [item:1, item:2] |
| scan, match "item:*" | [] |
| scan, match "shop:item:*" | [item:1, item:2] |

에러도 안 나고 조용히 빈 결과가 나온다. 캐시를 지우는 코드에서 scan을 쓰고 있다면 **안 지워지는데 지워진 줄 알게 된다.**

### 해시의 필드 이름

해시를 쓸 때 setHashKeySerializer에도 같은 걸 넣으면 필드 이름에까지 prefix가 붙는다.

```text
shop:h:1 → { shop:price : 10 }
```

권한은 키에만 걸리니 필드 이름에는 붙일 필요가 없다. 메모리만 더 쓴다.

-----

## 메모리 범인 찾기

서비스들을 옮기고 나니 생각보다 메모리를 많이 쓰고 있었다.

여러 서비스가 레디스 하나를 같이 쓰니까 전체 사용량만 봐서는 누가 많이 쓰는지 알 수가 없다.

그래서 하나씩 빼보기로 했다. 전부 Enterprise로 옮겨둔 상태에서, 서비스를 하나씩 원래 레디스로 돌려보내면서 메모리를 지켜봤다.

```text
A  B  C  D     전부 Enterprise
   B  C  D     A를 돌려보냄 → 그대로
      C  D     B를 돌려보냄 → 뚝 떨어짐 = 범인
```

단순하지만 확실하다. 유독 많이 쓰는 서비스가 하나 있었다.

원래 레디스를 바로 없애지 않고 남겨둔 덕분에 가능한 방법이기도 하다. 옮길 때는 돌아갈 곳을 남겨두자.

### prefix에 서비스 이름까지 넣어두면

키에 서비스 이름이 들어있으면 빼보지 않고도 바로 알 수 있다.

```bash
redis-cli --scan --pattern 'shop:review:*' \
  | sed 's/^/MEMORY USAGE /' \
  | redis-cli \
  | awk '{ sum += $1; n++ } END { printf "%d개 %.1fMB\n", n, sum/1024/1024 }'
```

로컬에 데이터를 만들어서 돌려본 결과

| prefix | 키 개수 | 메모리 |
|---|---|---|
| shop:item: | 20,000 | 7.0MB |
| shop:price: | 20,000 | 3.1MB |
| shop:review: | **5,000** | **39.3MB** |

키 개수가 제일 적은 쪽이 메모리는 제일 많이 쓴다. 값 하나하나가 크기 때문이다. 키 개수만 세어보면 범인을 잘못 짚는다.

### 운영에서 돌려도 될까?

KEYS처럼 레디스를 멈추게 하는 명령은 아니다. scan은 조금씩 나눠서 가져오기 때문이다.

키 50만개를 넣어두고, 명령이 도는 동안 다른 요청이 최대 얼마나 기다리는지 재봤다.

| 실행한 명령 | 다른 요청의 최대 대기 시간 |
|---|---|
| KEYS | **78ms** |
| scan + MEMORY USAGE | 3ms |

그렇다고 공짜는 아니다. **키 하나마다 명령을 하나씩** 보내기 때문에, 50만개를 확인하는 19초 동안 초당 3만건 가까운 명령이 추가로 들어갔다.

이미 바쁜 레디스라면 부담이 된다. 운영에서는 전부 보지 말고 1,000개만 뽑아서 평균 크기를 보자. 로컬에서는 0.1초 만에 끝났다. (찾는 키가 드물면 더 걸린다)

```bash
redis-cli --scan --pattern 'shop:review:*' \
  | head -n 1000 \
  | sed 's/^/MEMORY USAGE /' \
  | redis-cli \
  | awk '{ sum += $1; n++ } END { printf "키 하나당 평균 %.0f bytes\n", sum/n }'
```

유난히 큰 곳이 있으면 거기부터 의심하면 된다. 다만 하나하나는 작아도 개수가 많은 경우는 평균만으로 알 수 없다. 전체를 봐야 한다면 복제본(replica)에서 돌리는 게 안전하다.

어느 쪽이든 prefix로 서비스를 구분할 수 있어야 가능한 방법이다.

권한 때문에 붙이기 시작한 prefix지만, 이왕 붙이는 거 **팀 이름:서비스 이름:** 까지 넣어두면 이럴 때 써먹을 수 있다.

-----

## 정리

1. 레디스 계정에 키 권한이 걸려있으면 prefix 없는 키는 읽기도 쓰기도 안 된다

2. prefix는 키를 만드는 곳마다 붙이지 말고, 모든 키가 지나가는 직렬화 단계에서 붙이자

3. StringRedisTemplate, 바이트를 직접 넘기는 코드, scan은 따로 확인해야 한다

4. 메모리를 누가 쓰는지 모르겠으면 하나씩 빼보면 된다. prefix에 서비스 이름이 있으면 더 쉽다

옮기는 작업 자체보다 옮기기 전에 준비하는 게 일이었다. 대신 준비를 해두니 실제 전환은 서비스별로 나눠서 할 수 있었다.

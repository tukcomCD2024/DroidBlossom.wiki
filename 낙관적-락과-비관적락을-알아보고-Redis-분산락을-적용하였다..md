> 현재 교내에서 진행중인 프로젝트에서 동시성 문제를 락을 통해 해결해야 할 필요가 생겼습니다.


## 락이 필요한 상황

- 그룹장은 그룹에 그룹원들을 초대할 수 있습니다. 그룹의 최대 인원은 30명입니다.
- 그룹 요청을 받은 사용자들은 그룹 요청 수락을 하여, 그룹에 추가가 될 수 있습니다.
- 따라서 사용자들이 그룹 요청 수락을 하는 행위에서, 그룹원이 25명인 상태에서 10명이 요청 수락을 할 수 도 있고, 29명인 상태에서 2명이 요청 수락을 할 수 있습니다. 이때, 동시성을 제어해 그룹 최대 인원을 지켜야만 합니다.

해당 로직의 테이블은 다음과 같습니다. 
![](https://velog.velcdn.com/images/junsu1222/post/9636c88c-1978-4f9b-b213-dec8636642b3/image.png)


다음은 락이 필요한 코드입니다.

```java
    public GroupAcceptNotificationDto acceptGroupInvite(final Long memberId, final Long groupId) {
        final Long totalGroupMemberCount = groupRepository.getTotalGroupMemberCount(groupId)
            .orElseThrow(GroupNotFoundException::new);

        final Long groupOwnerId = memberGroupRepository.findGroupOwnerId(groupId)
            .orElseThrow(GroupNotFoundException::new);

        if (totalGroupMemberCount == 30) {
            deleteGroupInvite(memberId, groupId, groupOwnerId);
            throw new GroupMemberCountLimitException();
        }

        final Member groupMember = memberRepository.findMemberById(memberId)
            .orElseThrow(MemberNotFoundException::new);
        final Group group = groupRepository.findGroupById(groupId)
            .orElseThrow(GroupNotFoundException::new);

        transactionTemplate.executeWithoutResult(status -> {
            deleteGroupInvite(memberId, groupId, groupOwnerId);
            memberGroupRepository.save(MemberGroup.createGroupMember(groupMember, group));
        });

        return new GroupAcceptNotificationDto(groupMember.getNickname(), groupOwnerId);
    }

    private void deleteGroupInvite(final Long memberId, final Long groupId, final Long groupOwnerId) {
        final int isDenyRequest = groupInviteRepository.deleteGroupInviteByGroupIdAndGroupOwnerIdAndGroupMemberId(
            groupId, groupOwnerId, memberId);
        if (isDenyRequest != 1) {
            throw new GroupInviteNotFoundException();
        }
    }
```

- 해당 코드를 순차적으로 설명하자면
1. 그룹의 총 그룹원 수와 그룹장 Id를 조회합니다. 만약 이미 30명이라면 그룹 초대 테이블의 레코드를 삭제하고 예외를 던집니다.
2. 정상적으로 수락을 하게 된다면 멤버, 그룹, 그룹장의 Id를 가지고, 그룹 초대 테이블의 레코드를 삭제하고, MemberGroup을 저장하여 해당 그룹의 그룹원으로 등록이 됩니다.
   - transactionTemplate을 이용해 트랜잭션이 필요한 쿼리에만 적용을 하였습니다.
4. 이후 그룹 초대 알림에 필요한 데이터를 반환해 줍니다.

이제 락에 대해 알아 보겠습니다. 

저희는 Mysql 8.X를 사용하고 있기에 Mysql 8.0 InnoDB Locking에 대해 찾아보았습니다. 다음 게시글에 정리해 두웠습니다. 

[내가 정리한 MySQL 8.0 InnoDB Locking](https://velog.io/@junsu1222/MySQL-8.0-InnoDB-Locking) 자세한 내용은 하단의 MySQL 8.0 InnoDB Locking 공식문서를 확인하시면 됩니다.!

## 낙관적 락

- 낙관적 락은 version 등의 구분 컬럼을 이용한 것 입니다.
- DB에서 제공해주는 특징을 이용하는 것이 아닌, Application 수준에서 잡아주는 Lock입니다.
![](https://velog.velcdn.com/images/junsu1222/post/595af105-1cc1-4591-bff1-da37989d802e/image.png)


- 낙관적 락이 발생하는 경우 `ObjectOptimisticLockingFailureException`가 발생하고 Application에서 처리해줘야 합니다.
- JPA에서는 @Version 어노테이션을 통해 낙관적 락을 사용할 수 있습니다.
- 즉 낙관적 락은 자원에 락을 걸지 않고, 동시성 문제가 발생하면 그때 처리합니다.

```java
@Entity
public class SampleEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String name;

    @Version
    private Long version;
}
```

## 비관적 락

- Repeatable Read 또는 Serializable 정도의 격리성 수준을 제공합니다.
- 트랜잭션이 시작될 때 공유 락(Shared Lock) 또는 배타적 락(Exclusive Lock)을 걸고 시작합니다.

![](https://velog.velcdn.com/images/junsu1222/post/df009d23-1292-4ae8-a678-d12037062cf5/image.png)


- JPA에서는 PESSIMISTIC_READ(읽기 Lock 사용) , PESSIMISTIC_WRITE(쓰기 Lock 사용), PESSIMISTIC_FORCE_INCREMENT(버전 정보 강제 증가) 를 통해 비관적 락을 사용할 수 있습니다.
- **비관적 락 데드락 발생 경우입니다.**
1. **트랜잭션 T1 :**  X테이블의 1번 데이터 row에 Lock을 건다.
2. **트랜잭션 T2 :** Y테이블의 1번 데이터 row에 Lock을 건다.
3. **트랜잭션 T1 :**  Y테이블의 1번 데이터 row에 접근한다.
    
     → 트랜잭션 T2가 이미 Lock을 걸어놔서 대기한다.
    
4. **트랜잭션 T2 :**  X테이블의 1번 데이터 row에 접근한다.
    
    → 트랜잭션 T1가 이미 Lock을 걸어놔서 대기한다.
    

### 낙관적 락 VS 비관적 락

- 낙관적 락은 데이터를 업데이트 하기 전의 조회하면서 애플리케이션 수준에서 락을 잡아주기에 성능적으로 비관적 락보다 더 좋습니다. 또한 낙관적 락은 트랜잭션을 필요로 하지 않습니다. 그러나 충돌이 났다고 한다면, 개발자가 수동으로 롤백처리를 해줘야 합니다.
- 반면 비관적 락은 충돌 발생을 미연에 방지하고 데이터의 일관성을 유지합니다. 하지만 동시 처리 성능 저하가 발생할 수 있으며, 데드락이 발생할 수 있습니다.

**비관적 락을 사용하면 좋은 경우** 

- 데이터의 무결성이 중요하다.
- 데이터 충돌이 많이 발생할 것 으로 예상한다.

**낙관적 락을 사용하면 좋은 경우** 

- 데이터 충돌이 자주 일어나지 않을 것이라고 예상한다.
- 조회 작업이 많아 동시 접근 성능이 중요하다.

낙관적 락과 비관적 락에 대해 알아보았으니, 이제 다시 위의 락이 필요한 코드에서 각각 어떻게 적용을 하면 좋을 지 생각해보았습니다.

### 낙관적 락 적용시

- 해당 코드에는 MemberGroup을 조회하여 수정하는 로직이 없기에 사실상 낙관적 락을 사용하지 못합니다. Member, Group 역시 조회는 하지만 수정을 하지 않습니다.
- 따라서 낙관적 락을 적용하여 문제를 해결 할 수 없어 보입니다.

### 비관적 락 적용시

- `groupRepository.getTotalGroupMemberCount(groupId)`  그룹의 그룹멤버들의 총 수를 조회하는 쿼리에 비관적 락을 적용할 수 있습니다.
- 이때, 다른 트랜잭션에서 읽기 부터 막아야 하기에 PESSIMISTIC_WRITE을 해야합니다.

```java
public Optional<Long> getTotalGroupMemberCount(final Long groupId) {
        return Optional.ofNullable(jpaQueryFactory
            .select(memberGroup.count())
            .from(memberGroup)
            .where(memberGroup.group.id.eq(groupId))
            .setLockMode(LockModeType.PESSIMISTIC_WRITE)
            .fetchOne()
        );
    }
```

- 그러나 where 조건에 맞는 행들에 락이 걸리기 때문에, 다른 트랜잭션에서 해당 행들에 읽기, 쓰기 연산이 락이 풀리기 전에는 수행하지 못합니다. 그룹원은 최대 30명 까지이기에, 최대 30 행에 Lock이 걸리게 되는 것 입니다. 현재 memberGroup 테이블에 읽기, 쓰기 연산이 있는 로직들이 다른 기능에서도 많이 사용되기에, 이는 동시 처리에 성능에 저하가 발생할 수 밖에 없습니다.
- 따라서 비관적 락을 이용한 동시성 문제 해결은 좋은 방법으로 보이지 않습니다.

### Redis 분산 락

분산 락 : 분산된 서버 또는 데이터베이스 환경에서도 동시성을 제어할 수 있는 방법

- 반드시 Redis를 활용해서 분산 락을 구현할 필요는 없고, MySQL에서도 네임드 락을 활용하여 구현할 수 있습니다. 그러나 Redis 분산 락을 선택한 이유는 기본적으로 디스크를 사용하는 데이터베이스보다 메모리를 사용하는 Redis가 더 빠르게 락을 획득 및 해제 할 수 있기 때문에 Redis로 동시성을 제어하려고 합니다. 또한 이미 해당 프로젝트에서는 Redis를 사용하고 있기 때문에(인프라 환경 구축이 이미 있음), 더욱 Redis를 사용하면 좋을 것 같다고 생각이 들었습니다.

### Lettuce VS Redisson

- Redis에서 분산 락을 사용하는 방법에는 Lettuce와 Redisson이 있습니다.
- Lettuce로 분산 락을 구현할 경우, 몇가지 단점이 있습니다.
    - Lettuce 분산락 구현시 반드시 스판락을 사용해야 하는데, 스핀락은 락을 획득하기 위해 SETNX라는 명령어로 계속해서 Redis에 락 획득 요청을 보내야 하는 구조 입니다. 따라서 Redis에 많은 부하를 가하게 됩니다.  반면 `Redisson`은 Pub/Sub 방식을 이용하기에 락이 해제되면 락을 subscribe 하는 클라이언트는 락이 해제되었다는 신호를 받고 락 획득을 시도하게 됩니다.
    - Lettuce를 사용할 경우, 자체적인 타임아웃 구현이 존재하지 않아 락을 영원히 반환히 않다던가, 락을 획득하지 못해 무한 루프를 돈다는가 하는 문제를 해소하려면 애플리케이션 수준에서 타임아웃을 직접 구현해야 합니다. 반면 `Redisson` 은 별도의 `Lock interface` 에서, 타임아웃과 같은 설정을 지원하기에 락을 보다 안전하게 사용할 수 있습니다.
- 따라서 Redisson 을 이용한 분산락을 사용하기로 정하였습니다.

## 구현

### Build.gradle

```java
 implementation 'org.redisson:redisson-spring-boot-starter:3.30.0'
```

### RedisProperites

```java
@ConfigurationProperties(prefix = "spring.data.redis")
public record RedisProperties(
    String host,
    int port
) {

}
```

### RedissonConfig

```java
@Configuration
@RequiredArgsConstructor
public class RedissonConfig {

    private static final String REDISSON_HOST_PREFIX = "redis://";
    private static final String DIVISION = ":";
    private final RedisProperties redisProperties;

    @Bean
    public RedissonClient redissonClient() {
        Config config = new Config();
        config.useSingleServer().setAddress(
            REDISSON_HOST_PREFIX + redisProperties.host() + DIVISION + redisProperties.port());
        return Redisson.create(config);
    }
}
```

### RedissonLock

```java
@Target({ElementType.METHOD, ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@Documented
public @interface RedissonLock {

    String value();

    long waitTime() default 5000L;

    long leaseTime() default 3000L;
}

```

### ReidssonLockAspect

```java
@Slf4j
@Aspect
@Component
@RequiredArgsConstructor
public class RedissonLockAspect {

    private static final String DIVISION = ":";
    private final RedissonClient redissonClient;

    @Around("@annotation(RedissonLock)")
    public Object redissonLock(ProceedingJoinPoint joinPoint) throws Throwable {
        MethodSignature signature = (MethodSignature) joinPoint.getSignature();
        Method method = signature.getMethod();
        RedissonLock redissonLock = method.getAnnotation(RedissonLock.class);

        String lockKey =
            method.getName() + DIVISION + RedisLockSpELParser.getLockKey(signature.getParameterNames(),
                joinPoint.getArgs(), redissonLock.value());

        long waitTime = redissonLock.waitTime();
        long leaseTime = redissonLock.leaseTime();

        RLock lock = redissonClient.getLock(lockKey);
        boolean isLocked = false;

        try {
            isLocked = lock.tryLock(waitTime, leaseTime, MILLISECONDS);
            if (isLocked) {
                log.info("락을 얻는데 성공하였습니다. (락 키 : {})", lockKey);
                return joinPoint.proceed();
            } else {
                log.error("락을 얻는데 실패하였습니다. (락 키 : {})", lockKey);
                throw new RedisLockException(ErrorCode.REDIS_FAILED_GET_LOCK_ERROR);
            }
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            log.error("락을 얻는데 인터럽트가 발생하였습니다. (락 키 : {})", lockKey);
            throw new RedisLockException(ErrorCode.REDIS_INTERRUPT_ERROR);
        } finally {
            if (isLocked) {
                lock.unlock();
                log.info("락을 해제하는데 성공하였습니다. (락 키 : {})", lockKey);
            }
        }
    }

}
```

### RedisLockSpELParser

```java
public final class RedisLockSpELParser {

    public static Object getLockKey(String[] parameterNames, Object[] args, String key) {
        SpelExpressionParser parser = new SpelExpressionParser();
        StandardEvaluationContext context = new StandardEvaluationContext();

        for (int i = 0; i < parameterNames.length; i++) {
            context.setVariable(parameterNames[i], args[i]);
        }

        return parser.parseExpression(key).getValue(context, Object.class);
    }

}
```

`acceptGroupInvite` 메서드에서는 `@RedissonLock(value = "#groupId")` 만 달아 주었습니다.

### 주의점

- 다음 같이 redis 분산 락을 사용할 때는 반드시 트랜잭션 이후 락이 해제되게끔 처리해야합니다.
- 그 이유는 Client 1이 락을 획득 중이고, Client 2가 락 획득을 대기중인 상태에서는, Client2가 Client 1의 트랜잭션이 커밋되기 전, 락을 획득 할 수 있기 때문에, 데이터의 정합성이 깨질 수 있기 때문입니다.
-> 현재 상태는 transactionTemplate을 통해 트랜잭션을 관리하고 있기에, 해당 블록이 끝나면 commit이 되고 데이터를 반환한 후 lock이 해제가 됩니다.

- ### memberGroupFacade
```java
@Component
@RequiredArgsConstructor
public class MemberGroupFacade {

    private final MemberGroupCommandService memberGroupCommandService;
    private final SocialNotificationManager socialNotificationManager;

    public void acceptGroupInvite(final Long memberId, final Long groupId) {
        final GroupAcceptNotificationDto groupAcceptNotificationDto = memberGroupCommandService.acceptGroupInvite(
            memberId, groupId);
        socialNotificationManager.sendGroupAcceptMessage(
            groupAcceptNotificationDto.groupMemberNickname(),
            groupAcceptNotificationDto.groupOwnerId())
        ;
    }

}
```
FCM 알림 메시지를 보내는 행위에는 네트워크 요청이 필요하기에 이 부분까지 Lock이 걸릴 필요는 없습니다. 따라서 facade 층을 하나 더 두어, 그룹을 초대 수락하는 로직(Lock 검)과 알림을 보내는 로직(Lock 안 검)을 분리하여 설계하였습니다.

## 테스트

- 현재 저희 프로젝트에서 MySQL 테스트 컨테이너를 통해 쿼리 테스트를 진행하고 있기에, 동시성 테스트 역시 Redis 테스트 컨테이너를 띄워 테스트를 해보겠습니다.

### build.gradle

```java
testImplementation 'org.testcontainers:testcontainers:1.19.1'
testImplementation 'org.testcontainers:junit-jupiter:1.19.1'
testImplementation 'com.redis:testcontainers-redis:2.2.2'
```

### RedissonTestContainer

```java
public abstract class RedissonTestContainer {

    private static final String REDIS_IMAGE = "redis:alpine";
    private static final int REDIS_PORT = 6379;
    private static final RedisContainer REDIS_CONTAINER;

    static {
        REDIS_CONTAINER = new RedisContainer(
            DockerImageName.parse(REDIS_IMAGE)).withExposedPorts(REDIS_PORT);
        REDIS_CONTAINER.start();
    }

    @DynamicPropertySource
    private static void registerRedisProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.data.redis.host", REDIS_CONTAINER::getHost);
        registry.add("spring.data.redis.port", () -> REDIS_CONTAINER.getMappedPort(REDIS_PORT)
            .toString());
    }
}
```

### RedissonTest

```java
@DataRedisTest
public abstract class RedissonTest extends RedissonTestContainer {

}
```

### RedisConcurrencyTest

```java
@TestConstructor(autowireMode = AutowireMode.ALL)
class RedisConcurrencyTest extends RedissonTest {

    private static final int MAX_THREADS_COUNT = 10;

    private final MemberRepository memberRepository = mock(MemberRepository.class);
    private final GroupRepository groupRepository = mock(GroupRepository.class);
    private final MemberGroupRepository memberGroupRepository = mock(MemberGroupRepository.class);
    private final GroupInviteRepository groupInviteRepository = mock(GroupInviteRepository.class);
    private final SocialNotificationManager socialNotificationManager = mock(
        SocialNotificationManager.class);

    private final MemberGroupCommandService groupMemberCommandService = spy(
        new MemberGroupCommandService(
            memberRepository,
            groupRepository,
            memberGroupRepository,
            groupInviteRepository,
            TestTransactionTemplate.spied(),
            socialNotificationManager)
    );

    private final MemberGroupFacade memberGroupFacade = spy(
        new MemberGroupFacade(groupMemberCommandService, socialNotificationManager)
    );


    @Test
    void 사용자는_그룹_초대_요청을_수락할_때_레디스_분산락을_통해_동기적으로_처리한다() throws InterruptedException {
        //given
        ExecutorService executorService = Executors.newFixedThreadPool(MAX_THREADS_COUNT);
        CountDownLatch latch = new CountDownLatch(MAX_THREADS_COUNT);
        AtomicInteger countCheck = new AtomicInteger(MAX_THREADS_COUNT);

        Long memberId = 1L;
        Long groupId = 1L;

        Member groupMember = MemberFixture.member(1);

        given(groupRepository.getTotalGroupMemberCount(groupId))
            .willReturn(Optional.of(10L));
        given(memberRepository.findMemberById(memberId))
            .willReturn(Optional.of(groupMember));
        given(groupRepository.findGroupById(groupId)).willReturn(
            Optional.of(GroupFixture.group()));
        given(memberGroupRepository.findGroupOwnerId(groupId))
            .willReturn(Optional.of(2L));

        given(groupInviteRepository.deleteGroupInviteByGroupIdAndGroupOwnerIdAndGroupMemberId(
            groupId, 2L, memberId)).willReturn(1);

        //when
        for (int i = 0; i < MAX_THREADS_COUNT; i++) {
            executorService.submit(() -> {
                try {
                    memberGroupFacade.acceptGroupInvite(memberId, groupId);
                } finally {
                    latch.countDown();
                    int expectedCount = countCheck.decrementAndGet();
                    assertThat(expectedCount).isEqualTo(latch.getCount());
                }
            });
        }

        latch.await();
        executorService.shutdown();

        //then
        verify(groupInviteRepository,
            times(MAX_THREADS_COUNT)).deleteGroupInviteByGroupIdAndGroupOwnerIdAndGroupMemberId(
            anyLong(), anyLong(), anyLong());
        verify(memberGroupRepository, times(MAX_THREADS_COUNT)).save(any());
    }
```

- 최대 스레드 개수를 지정하고 락이 발생하여 순차적 실행되는지 간단하게 테스트 해보았습니다.

## 느낀점
지금까지 서비스를 구축해보면서 Lock이 필요한 경우는 처음이었습니다. 저의 지식과 경험으로는, 데이터베이스 수준에서 락을 거는 것을 맨 처음에 생각을 했었기에 mysql에서 lock 종류와 비관적 락, 낙관적 락을 공부해보았습니다. 그러나 데이터베이스 수준에서 락을 거는 것을 적합하지 않다고 판단하여 redis를 적용 중이므로 redis 분산락을 통해 문제를 해결하게 되었습니다. 
물론, java 언어 (애플리케이션 수준) 에서 `ReentrantLock` 로도 쓰레드를 Lock 걸 수 있습니다. 지금의 문제는 java 언어로도 lock을 걸어 해결 할 수 있던 것 입니다. 애플리케이션 인스턴스도 하나 뿐이기 때문에 오히려 더 적합했을 수도 있습니다. 따라서 만약 인스턴스가 다수였을 때, 앞 단의 Redis로 분산락을 거는 것이 오히려 더 적합하지 않을까? 라는 생각이 들었습니다. 안 좋게 보면 지금은 인스턴스가 하나 뿐인데 Redis 분산락을 적용한 기술 남용으로도 볼 수 있다고 생각했습니다. 그럼에도 불구하고 분산락을 유지하는 이유는, Redis를 이미 토큰 저장소로 사용중이고, Redis에서 제공하는 Lock 메커니즘을 도입하여 활용성을 더 높일 수 있을 것 같단느 생각이 들었습니다. 또한 분산 서비스로 구축이 될 때 `ReentrantLock`으로는 문제를 해결 할 수 없기 때문에, 분산 시스템에서의 동시성 이슈를 고려한 점이 가장 큽니다. 현재 적용 사례가 정답이라고는 생각 안하지만 제 지식과 경험을 바탕으로 오답으로는 생각 들지 않았습니다^^ 만약 사용자 수를 모니터링 후 Redis 분산락까지 필요 없다면 ReentrantLock을 사용하여 Lock을 걸어도 좋아보입니다.

### Reference

[내가 정리한 MySQL 8.0 InnoDB Locking](https://velog.io/@junsu1222/MySQL-8.0-InnoDB-Locking)
[MySQL 8.0 InnoDB Locking 공식 문서](https://dev.mysql.com/doc/refman/8.0/en/innodb-locking.html)

[[database] 낙관적 락(Optimistic Lock)과 비관적 락(Pessimistic Lock)](https://sabarada.tistory.com/175)

[풀필먼트 입고 서비스팀에서 분산락을 사용하는 방법 - Spring Redisson](https://helloworld.kurly.com/blog/distributed-redisson-lock/)

[redisson 공식 깃허브](https://github.com/redisson/redisson)

[A Guide to Redis with Redisson | Baeldung](https://www.baeldung.com/redis-redisson)

[Spring Boot – Testing Redis With Testcontainers | Baeldung](https://www.baeldung.com/spring-boot-redis-testcontainers)
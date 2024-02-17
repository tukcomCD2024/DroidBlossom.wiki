## 문제 상황

사용자의 추억이 담긴 ‘capsule’ 엔티티의 세부 정보를 조회해야한다. ‘capsule’ 엔티티는 ‘image’ 엔티티와 ‘video’ 엔티티 각각 1대N 관계를 가지고 있다. capsule 하나의 세부 정보를 조회할 때는 capsule 테이블의 속성들은 물론 capsule 과 연관된 image와 video URL들도 가져와야 한다. N+1문제가 발생해서는 안되고 쿼리를 한 방으로 데이터를 조회하고 싶다. 이때 image URL과 video URL은 있을 수도 있고 없을 수도 있다. 있을 경우 image URL의 개수는 최대 5개이고 video URL은 일단 최대 1개로 두었다.(개수 추가는 아직 고려사항이다.)

## 문제 고민

- **첫 번째 해결 방법에 대한 생각**

1대N 관계에 있어서 JPA에서는 fetch Join을 2번 사용하면 될 것이라고 생각을 하였다. N+1 문제 역시 발생하지 않을 것이라 생각했다. 

<img width="861" alt="image" src="https://github.com/tukcomCD2024/DroidBlossom/assets/97604953/d5cb6d78-292f-40e4-84e0-8c273a63b47f">

그러나 toMany에서 fetch join을 2번 사용하게 되면 `MultipleBagFetchException` 이 발생하게 된다. 따라서 fetch Join을 2번 사용하는 방법은 문제를 해결하지 못한다. (toOne에서는 fetch join을 여러번 사용해도 문제가 없다.)

- **2 번째 해결 방법에 대한 생각**

capsule 테이블과 image 테이블을 left join 하고 capsule 테이블과 video 테이블을 left join 하여 총 2번 left join을 하면 문제가 해결 될 것이라고 생각을 하였다.  

```java
select
        c1_0.`capsule_id`,
        c2_0.`image_url`,
        c1_0.`due_date`,
        m1_0.`nickname`,
        m1_0.`profile_url`,
        c1_0.`created_at`,
        c1_0.`full_road_address_name`,
        c1_0.`title`,
        c1_0.`content`,
        i1_0.`image_url`,
        v1_0.`video_url`,
        c1_0.`is_opened`,
        c1_0.`type` 
    from
        `capsule` c1_0 
    join
        `member` m1_0 
            on c1_0.`member_id`=m1_0.`member_id` 
    join
        `capsule_skin` c2_0 
            on c1_0.`capsule_skin_id`=c2_0.`capsule_skin_id` 
    left join
        `image` i1_0 
            on c1_0.`capsule_id`=i1_0.`capsule_id` 
    left join
        `video` v1_0 
            on c1_0.`capsule_id`=v1_0.`capsule_id` 
    where
        c1_0.`capsule_id`=? 
        and c1_0.`member_id`=? 
        and c1_0.`type`=? limit ?
```

이때의 쿼리는 이렇게 나가게 된다. 그러나 left join을 2번 사용했을 때의 문제점은 image URL들과 video URL들이 `카테시안 곱`을 하여 데이터가 조회가 되는 것이다. 

<img width="862" alt="image" src="https://github.com/tukcomCD2024/DroidBlossom/assets/97604953/613efa79-8867-4cde-b167-e656f5f2cb12">

image1,2,3,4,5와 video1을 생성했는데 조회된 데이터에서는 (image1, video1)… (image5, video1) 인 것이다. 따라서 left join을 2번만 사용해서는 문제를 해결 할 수가 없었다. left join을 2번 사용할 경우 주의해야겠다. 

- **3 번째 해결 방법에 대한 생각**

capsule 하나의 세부 사항을 조회할 때 image URL들 과 video URL들이 연관된 개수 만큼만 데이터를 가져오면 된다.  left join을  2번 해서 문제점은 연관된 데이터는 조회가 잘 되지만 `카테시안 곱` 형태로 가져온다는 것이다. 즉, 카테시안 곱만 해결하면 문제를 해결 할 수 있다. Mysql에서는 특정 조건에서 조회된 데이터들을 하나로 문자열로 묶는 함수인 `group_concat`이 있다. 

## 문제 해결

```java
select
        c1_0.`capsule_id`,
        c2_0.`image_url`,
        c1_0.`due_date`,
        m1_0.`nickname`,
        m1_0.`profile_url`,
        c1_0.`created_at`,
        c1_0.`full_road_address_name`,
        c1_0.`title`,
        c1_0.`content`,
        group_concat(distinct i1_0.`image_url`),
        group_concat(distinct v1_0.`video_url`),
        c1_0.`is_opened`,
        c1_0.`type` 
    from
        `capsule` c1_0 
    join
        `member` m1_0 
            on c1_0.`member_id`=m1_0.`member_id` 
    join
        `capsule_skin` c2_0 
            on c1_0.`capsule_skin_id`=c2_0.`capsule_skin_id` 
    left join
        `image` i1_0 
            on c1_0.`capsule_id`=i1_0.`capsule_id` 
    left join
        `video` v1_0 
            on c1_0.`capsule_id`=v1_0.`capsule_id` 
    where
        c1_0.`capsule_id`=? 
        and c1_0.`member_id`=? 
        and c1_0.`type`=? limit ?
```

실행되는 쿼리는 다음과 같다. 그저 group_concat이 추가가 된 것일 뿐이다. 
<img width="863" alt="image" src="https://github.com/tukcomCD2024/DroidBlossom/assets/97604953/7d65fa75-f1c8-46aa-ba98-78688792f42c">

실행 결과를 보았을 때 연관된 image URL데이터가 쉼표(,)로 하나의 문자열로 데이터를 가져오는 것을 확인할 수 있다. 클라이언트에 데이터를 보내줄 때에는 쉼표(,)를 기준으로 문자열을 파싱하여 전달해 주었다. 

<img width="864" alt="image" src="https://github.com/tukcomCD2024/DroidBlossom/assets/97604953/ed2ddb86-8741-40db-885b-f63bb93b62cd">
그렇다면 이렇게 성공적이다!

### 정리

1대N 연관관계에 있어서 ‘1’인 엔티티의 ‘N’인 엔티티의 데이터까지 가지고 올 때 N+1문제를 조심해야 하는데, fetch join을 2번 사용은 예외가 발생한다. 또한 left join을 2번 사용했을 시에 카테시안 곱 문제를 주의해야하는데 Mysql의 group_concat 함수를 이용하여 쿼리 한 방으로 문제를 해결 할 수 있었다. 

물론 조회 쿼리를 여러 번 나눠서 문제를 해결 할 수도 있을 것이다. → 하지만 나는 한방으로 쿼리를 작성하고 싶었기에.. ^^;

[지연로딩 & 즉시로딩 리마인드](https://velog.io/@junsu1222/%EC%A7%80%EC%97%B0%EB%A1%9C%EB%94%A9-%EC%A6%89%EC%8B%9C%EB%A1%9C%EB%94%A9-%EB%A6%AC%EB%A7%88%EC%9D%B8%EB%93%9C),

[N+1 문제와 해결 방법](https://velog.io/@junsu1222/N1-%EB%AC%B8%EC%A0%9C%EC%99%80-%ED%95%B4%EA%B2%B0-%EB%B0%A9%EB%B2%95),

[Spring Data JPA에서 FetchJoin 주의사항](https://velog.io/@junsu1222/Spring-Data-JPA%EC%97%90%EC%84%9C-FetchJoin-%EC%A3%BC%EC%9D%98-%EC%82%AC%ED%95%AD),

이 문제를 해결하면서 지연로딩-즉시로딩을 다시 한번 상기할 수 있었고 N+1 문제가 왜 발생하는지, 어떻게 해결 할 수 있는지 공부하였다. 또한 Spring Data JPA에서 Fetch Join을 사용했을 때의 주의점, Inner Join의 주의점도 얻을 수 있었다. 위의 블로그는 내가 공부하면서 정리한 것이다.

## 쿼리 실행 순서

그러면 이제 저 쿼리가 어떻게 실행되는 쿼리인지 확인을 해야할 것 같다. 쿼리 실행 계획을 분석하기 전에 먼저 SQL 쿼리 실행 순서를 알고 갈려 한다. 

<img width="594" alt="image" src="https://github.com/tukcomCD2024/DroidBlossom/assets/97604953/1f59fa58-fa47-41c8-92e8-a096a13e4ef4">

- FROM and JOIN → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT 순으로 순서가 진행이 된다.

### 비밀 캡슐 상세 조회 쿼리

```java
explain select
    c1_0.`capsule_id`,
    c2_0.`image_url`,
    c1_0.`due_date`,
    m1_0.`nickname`,
    m1_0.`profile_url`,
    c1_0.`created_at`,
    c1_0.`full_road_address_name`,
    c1_0.`title`,
    c1_0.`content`,
    group_concat(distinct i1_0.`image_url`),
    group_concat(distinct v1_0.`video_url`),
    c1_0.`is_opened`,
    c1_0.`type`
from
    `capsule` c1_0
        join
    `member` m1_0
    on c1_0.`member_id`=m1_0.`member_id`
        join
    `capsule_skin` c2_0
    on c1_0.`capsule_skin_id`=c2_0.`capsule_skin_id`
        left join
    `image` i1_0
    on c1_0.`capsule_id`=i1_0.`capsule_id`
        left join
    `video` v1_0
    on c1_0.`capsule_id`=v1_0.`capsule_id`
where
        c1_0.`capsule_id`=? 
        and c1_0.`member_id`=? 
        and c1_0.`type`=? limit ?
```

- 최종 쿼리에 explain을 붙여서 쿼리 실행 계획를 확인해보겠다.

<img width="862" alt="image" src="https://github.com/tukcomCD2024/DroidBlossom/assets/97604953/266ac804-5b6f-4be8-afcc-014ab1e19480">
모두 PK와 FK 인덱스를 이용하여 데이터를 조회한다.

- 쿼리 실행 계획 트리 형태

> 우선 capsule 테이블에는 100만, capsule_skin, member, image, video 테이블 50만 데이터가 각각 들어 있다. 이때 capule 테이블에서 상세조회를 할 때 연관된 image URL의 개수가 5개, video URL 개수가 1개인 capsule 엔티티를 조회한 쿼리 실행 계획 분석이다.
> 

```java
-> Limit: 1 row(s)  (cost=5.4 rows=1) (actual time=0.332..0.332 rows=1 loops=1)
    -> Aggregate: group_concat(distinct i1_0.image_url separator ','), group_concat(distinct v1_0.video_url separator ',')  (cost=5.4 rows=1) (actual time=0.331..0.331 rows=1 loops=1)
        -> Nested loop left join  (cost=4.9 rows=5) (actual time=0.0488..0.309 rows=5 loops=1)
            -> Nested loop left join  (cost=3.15 rows=5) (actual time=0.0342..0.0374 rows=5 loops=1)
                -> Rows fetched before execution  (cost=0..0 rows=1) (actual time=84e-6..126e-6 rows=1 loops=1)
                -> Index lookup on i1_0 using fk_image_capsule_id (capsule_id=2)  (cost=3.15 rows=5) (actual time=0.033..0.0358 rows=5 loops=1)
            -> Index lookup on v1_0 using fk_video_capsule_id (capsule_id=2)  (cost=0.27 rows=1) (actual time=0.0527..0.0538 rows=1 loops=5)
```

<img width="635" alt="image" src="https://github.com/tukcomCD2024/DroidBlossom/assets/97604953/02dcbc0d-e08c-401c-889b-0be9e43f13bc">

- 설명
1. **`Limit 절`**
    - 결과 집합이 한 행만 반환되어야 한다는 것을 나타내는데, QueryDSL에서 `**.fetchFirst()**`를  사용하였기에 limit 이 발생한 것이다.
2. **`Aggregate 절`** 
    - 이 단계는 결과를 집계하는 단계이다. **`group_concat`** 함수를 사용하여 이미지 URL과 비디오 URL을 각각 그룹화하고, 중복된 값들을 제외하고 쉼표(,)로 구분하여 합치는 작업을 수행한다.
3. **`Nested loop left join (중첩된 루프 왼쪽 조인) 절`** 
    - 이 단계는 왼쪽 조인을 수행하는데, 중첩된 루프 방식으로 동작한다. 외부 루프에는 내부 루프가 중첩되어 있으므로 외부 루프에서 가져온 각 행마다 내부 루프가 실행된다. 또한 outer table에 먼저 접근하고 inner table에 대해 중첩 loop 로직이 들어가는데, outer table과 inner table의 위치 설정은 상관이 없다. 왜냐하면, optimizer가 최적의 outer table과 inner table을 찾아서 선택하기 때문이다.
4. **`Index lookup (인덱스 조회) 절`:**
    - 이 단계는 특정 인덱스를 사용하여 행을 가져오는 단계이다.
    - 첫 번째 인덱스 조회는 이미지 테이블에서 실행된다. **`fk_image_capsule_id`** 인덱스를 사용하여 **`capsule_id`**가 2인 image URL 5개(row)와 capsule 데이터를 가져온다. 이때 반복은 1번 돈다.
        - **`Rows fetched before execution (실행 전 행 가져오기) 절`** 에서는 실행 전에 이미 행을 가져온 것을 나타내는데 1행만 가져왔다.
    - 두 번째 인덱스 조회는 비디오 테이블에서 실행된다. **`fk_video_capsule_id`** 인덱스를 사용하여 **`capsule_id`**가 2인 video URL과 capsule 데이터를 가져온다. 1행만 처리되지만 image URL이 5개이므로 loop를 5번 돈다.

### 실행 순서

1. 처음 left join을 통해 capsule_id가 2인 image URL 5개를 포함한 capsule을 가져온다. 
2. 두 번째 left join을 통해 capsule_id가 2인 video URL 1개을 포함한 capsule을 가져온다.
3. 집계 함수를 통해 image URL과  video URL을 그룹화 시킨다.
4. 결과 집합에서 한 행만 반환을 한다. 

### 정리

현재는 쿼리 실행 계획에서 PK, FK를 이용하여 const, ref type 이여서 해당 쿼리는 아주 좋아 보인다. 그러나 image URL의 최대 개수를 5개로 한정하고 video URL의 최대 개수를 1개로 지정해서 video 인덱스 부분에서 5번 loop를 돌지만 image URL 개수와 video URL 개수를 추후 더 늘리게 된다면 capsule과 image 엔티티는 fetch join을 통해 가져오고 video 엔티티는 조회 쿼리를 한 번 더 사용하여 가져오는 것도 좋을 것 같다고 생각이 든다.

### 참고 자료

[[SQL - SELECT 쿼리 실행 순서 정리!](https://jaehoney.tistory.com/191)](https://jaehoney.tistory.com/191)

[[[SQL] Nested Loop Join](https://gibles-deepmind.tistory.com/70)](https://gibles-deepmind.tistory.com/70)
# 트러블슈팅 기록

<details>
<summary><strong>김관희</strong></summary>

<br>

<details>
<summary><strong>좋아요 토글 버그 - @Modifying(clearAutomatically = true) + save() 충돌</strong></summary>

<br>

**문제 상황**

좋아요가 정상적으로 토글되지 않고 누를 때마다 좋아요 수가 증가했다.

페이지를 새로고침하거나 다시 조회하면 좋아요 수가 초기화되는 현상을 확인했고, DB에 데이터가 저장되지 않는 문제임을 파악했다.

**원인**

- `ReviewLike` 엔티티를 `save()`로 저장한 직후 `incrementLikeCount()`를 호출
- `incrementLikeCount()`에 적용된 `@Modifying(clearAutomatically = true)`가 영속성 컨텍스트를 초기화
- 아직 Flush 되지 않은 `ReviewLike` INSERT가 함께 제거되어 DB에 저장되지 않음
- 결과적으로 `existsByReviewIdAndUserId()`가 항상 false를 반환하여 좋아요 등록 로직만 반복 수행
- 추가적으로 `UUID.randomUUID()`를 이용한 ID 수동 생성으로 인해 Spring Data JPA가 엔티티를 기존 엔티티로 판단하여 `merge()`를 수행하는 문제도 존재했다.

**해결 방법**

- `save()` → `saveAndFlush()` 변경
- `@GeneratedValue(strategy = GenerationType.UUID)` 적용
- 영속성 컨텍스트 초기화 전에 INSERT가 DB에 반영되도록 수정

</details>

<details>
<summary><strong>N+1 쿼리 문제 개선</strong></summary>

<br>

**문제 상황**

인기 리뷰 50건 조회 시 약 151개의 쿼리가 실행되었다.

**원인**

반복문 내부에서 `findById()`를 호출하면서 리뷰 수만큼 추가 조회가 발생하였다.

**해결 방법**

- `findAllById()`를 사용하여 필요한 데이터를 일괄 조회
- 조회 결과를 `Map`으로 변환하여 O(1) 조회 수행

**개선 결과**

- 개선 전: `3N + 1` 쿼리
- 개선 후: 고정 3~4회 수준의 쿼리

추가적으로 리뷰 상세 조회 시 `LEFT JOIN` + `CASE WHEN` Projection을 사용하여 여러 조회 쿼리를 단일 쿼리로 통합하였다.

</details>

<details>
<summary><strong>BigDecimal 테스트 실패</strong></summary>

<br>

**문제 상황**

평균 평점 계산 결과가 동일함에도 테스트가 실패하였다.

**원인**

`BigDecimal.equals()`는 값뿐 아니라 scale(소수점 자릿수)까지 비교한다.

예를 들어 `"4.00"`과 `"4.0"`은 수학적으로 같지만 `equals()` 비교 시 서로 다른 값으로 판단된다.

**해결 방법**

- `isEqualTo()` 대신 `isEqualByComparingTo()` 사용
- Mock 검증 시 scale을 맞춘 `BigDecimal` 사용

</details>

<details>
<summary><strong>Mockito @InjectMocks 주입 실패</strong></summary>

<br>

**문제 상황**

BatchScheduler 테스트 수행 시 `ArgumentsAreDifferent` 오류가 발생하였다.

**원인**

Mockito의 `@InjectMocks`는 타입 기반으로 의존성을 주입한다.

BatchScheduler 내부에 `Job` 타입 필드가 여러 개 존재하여 Mockito가 정확한 주입 대상을 구분하지 못하였다.

**해결 방법**

- `@InjectMocks` 제거
- `@BeforeEach`에서 생성자를 통해 직접 의존성 주입

**결과**

- 테스트 안정성 향상
- Mock 주입 대상 명확화
- 테스트 실패 원인 파악 용이

</details>

</details>

---

<details>
<summary><strong>정재현</strong></summary>

<br>

<details>
<summary><strong>동일 createdAt 경계에서의 레코드 누락/중복</strong></summary>

<br>

**문제 상황**

`createdAt`만을 커서로 사용할 경우, 동일 `createdAt`을 가진 댓글이 페이지 경계에 걸치면 일부가 누락되거나 중복 조회될 수 있었다.

**원인**

단일 컬럼(`createdAt`) 기반 커서는 동일 값이 존재할 때 정렬 순서가 결정되지 않아 페이지 분기 시 레코드를 놓치거나 중복 포함할 수 있다.

**해결 방법**

- `(createdAt, id)` 복합키를 정렬·비교 조건에 모두 포함하는 `findNextPageDesc` / `findNextPageAsc` 구현
- `CommentRepositoryTest`의 `same-createdAt boundary` 테스트(ASC/DESC 양방향)로 경계 케이스에서도 레코드 누락/중복이 없음을 검증

</details>

<details>
<summary><strong>부수 작업 실패 시 데이터 불일치</strong></summary>

<br>

**문제 상황**

댓글은 저장되었지만 `commentCount` 증가나 알림 생성이 실패하면, 댓글은 존재하지만 카운트나 알림이 누락된 불일치 상태가 발생할 수 있었다.

**원인**

댓글 생성, `commentCount` 증가, 알림 생성이 각각 별개의 처리 단계로 분리되어 있어 중간 실패 시 이전 단계의 결과가 롤백되지 않았다.

**해결 방법**

- 댓글 생성, `commentCount` 증가, 알림 생성을 단일 트랜잭션으로 묶어 부수 작업 실패 시 댓글 생성 자체를 롤백하도록 변경
- `CommentServiceTest`의 `notification 생성 실패 시 롤백`, `commentCount 증가 실패 시 롤백` 테스트로 검증

</details>

<details>
<summary><strong>댓글 삭제 시 이력 손실 위험</strong></summary>

<br>

**문제 상황**

댓글을 먼저 삭제한 뒤 이력 테이블에 저장하면, 두 작업 사이에 오류가 발생할 경우 삭제 이력이 손실될 수 있었다.

**원인**

삭제 → 이력 저장 순서로 구현하여 삭제는 완료되었지만 이력이 남지 않는 상태가 가능했다.

**해결 방법**

- `DeletedComment.from(comment)`로 이력을 `deleted_comment` 테이블에 먼저 저장한 뒤, 이후 `comment` 테이블에서 원본을 삭제하는 순서로 구현
- `CommentServiceTest`의 `InOrder` 검증으로 실행 순서를 보장

</details>
<details>
<summary><strong>테스트 환경에서의 deleted_book 테이블 제약조건 충돌</strong></summary>

<br>

**문제 상황**

`DeleteOrphanReviewJobConfigTest`에서 H2(PostgreSQL 모드)로 `deleted_book` 테이블을 Hibernate DDL 자동 생성으로 만들 경우, `book` 테이블의 `uk_book_isbn` 유니크 제약조건 이름과 충돌하여 스키마 생성이 실패하는 문제가 있었다.

**원인**

Hibernate DDL 자동 생성 시 제약조건 이름을 테이블 간 독립적으로 보장하지 않아, 동일한 이름의 제약조건이 중복 생성을 시도하면서 충돌이 발생했다.

**해결 방법**

- `@BeforeEach`에서 `CREATE TABLE IF NOT EXISTS deleted_book(...)`을 명시적으로 실행하여 DDL 자동 생성과의 제약조건 이름 충돌을 회피
- `normalReview_withBookInDeletedBookTable_isNotDeleted`, `normalReview_withUserInDeletedUserTable_isNotDeleted` 등의 테스트로 소프트 삭제 이력 테이블을 참조하는 정상 케이스가 고아로 잘못 삭제되지 않음을 검증

</details>
</details>


---
<details>
<summary><strong>최정윤</strong></summary>

<br>

<details>
<summary><strong>[커스텀 메트릭 & 배치] INSERT 배치 처리로 랭킹 산출 23초 → 3초 (약 10배 개선)</strong></summary>

<br>

**발견** — 커스텀 메트릭으로 배치를 모니터링하던 중, `batch.execution.duration`에서 인기 리뷰 랭킹 잡이 비정상적으로 느린 걸 포착. 1만 건 처리에 평균 23초, 최대 31초. 다른 잡(8초대)과 확연히 차이 나서 병목으로 의심.

**진단** — 처음엔 N+1(읽기) 문제를 의심했으나, SQL 로그를 켜고 확인하니 `insert ... values (?, ?, ...)`가 **한 행씩 수천번 반복**되고 있었음. 원인은 `saveAll()`을 써도 Hibernate의 JDBC batch insert가 비활성 상태라, 매 건마다 DB와 왕복(round-trip)하고 있던 것.

**해결** — 세 가지를 함께 적용해야 실제로 묶임:

- `hibernate.jdbc.batch_size: 1000` — insert를 1000건씩 묶어 전송
- `hibernate.order_inserts: true` — 같은 테이블 insert끼리 정렬해 묶임 효율 향상
- datasource URL의 `reWriteBatchedInserts=true` — **PostgreSQL 필수 옵션.** 이게 없으면 드라이버가 batch를 받아도 한 줄씩 풀어서 전송함. 이 옵션이 있어야 `INSERT ... VALUES (...), (...), (...)` 한 번으로 합쳐짐.

핵심 통찰: `batch_size`만으론 효과가 없고, PostgreSQL에선 드라이버 레벨 옵션까지 맞춰야 비로소 동작한다는 점.

**입증** — 동일 메트릭(`batch.execution.duration`)으로 개선 전후를 수치 비교: 평균 23초 → 3초, 최대 31초 → 3.3초. 약 10배 단축. SQL 로그에서도 건별 insert 반복이 사라진 것을 확인.

**의의** — 커스텀 메트릭이 단순 모니터링을 넘어 **성능 병목을 실제로 탐지하고, 개선 효과를 정량적으로 입증하는 도구**로 작동한 사례. 메트릭 도입의 실효성을 보여줌.

</details>

<details>
<summary><strong>[Jackson & 빌드설정] 외부 API 파싱 전면 장애 — parameters 사이드 이펙트</strong></summary>

<br>

**발견** — 네이버 책 검색 API가 갑자기 `UnrecognizedPropertyException`으로 전부 실패. OCR Space API도 동시에 같은 예외로 죽음. 코드·DTO·키를 바꾼 적 없어, 개별 DTO가 아닌 공통 지점의 변화를 의심.

**진단** — 응답 스펙 변경·DTO 변경·키 만료를 차례로 배제(`git diff`로 `.java`·DTO 무변경 확인). *서로 다른 두 API가 같은 예외로 동시에 죽는다*는 점이 결정적 단서. 공통 분모를 추적하니 `build.gradle`에 추가된 한 줄이 범인.

```gradle
options.compilerArgs << '-parameters'
```

이 옵션은 생성자 파라미터 이름을 바이트코드에 보존 → Jackson이 **이름 기반 엄격 바인딩**으로 전환 → DTO에 없는 필드(`link`, `lastBuildDate`, `TextOverlay`)에서 예외. 이전엔 이름이 없어 느슨하게 매핑되며 unknown 필드를 무시했기에 "예전엔 됐던" 것.

**근본 원인** — 이 옵션은 6월 12일 **Redis record 직렬화를 고치려 의도적으로 추가**한 것. 한 곳(Redis)을 고친 변경이 외부 API 파싱을 깨뜨린 사이드 이펙트. → 끄면 Redis가 다시 깨지므로 제거 불가.

**해결** — `-parameters`는 유지하고 외부 API DTO에 `@JsonIgnoreProperties(ignoreUnknown = true)` 적용. 함정 둘:

- **계층마다 막힘** — 안쪽 DTO만 고치면 바깥(`NaverApiResponse`)·중첩 클래스(`OcrSpaceDto$ParsedResult`)에서 다시 터짐. 응답의 **모든 계층(중첩 포함)**에 붙여야 함. (예외 메시지의 `(class ...)`가 실제 터진 클래스, `$`는 중첩.)
- **전역 설정이 안 먹음** — `spring.jackson...fail-on-unknown-properties: false`는 외부 API용 `RestClient`의 별도 ObjectMapper엔 적용 안 됨.

**의의** — *여러 컴포넌트가 동시에 같은 방식으로 실패하면 공통 지점(빌드 옵션·전역 동작)을 의심하라*. "코드 안 바꿨다"의 사각지대는 `build.gradle`·`application.yml`이며, 영향 범위 넓은 컴파일 옵션은 도입 이유를 기록해 함부로 제거되지 않게 해야 한다.

</details>

<details>
<summary><strong>[도서관리 & DB] 도서 제목(title) 정렬만 깨지는 버그</strong></summary>

<br>

**발견** — 평점·리뷰 수·출판일 정렬은 정상인데 **제목 정렬만** 순서가 깨짐. 제목 DESC 결과가 리눅스(ㄹ) → 사피엔스(ㅅ) → 예시(ㅇ) → 모비딕(ㅁ)으로, 가나다 역순이 전혀 아님.

**진단** — 처음엔 코드(QueryDSL·커서 페이징)에서 원인을 찾으려다 시간 소요. DB에서 직접 쿼리하니 동일하게 깨짐 → 코드가 아닌 **DB 문제**로 분리.

```sql
SELECT id, title FROM book ORDER BY title DESC;  -- 애플리케이션 없이도 동일하게 깨짐
```

collation 확인 결과 `en_US.UTF-8` → 한글을 가나다순이 아닌 **유니코드 코드포인트 순**으로 정렬하고 있었음.

**해결** — 한국어 ICU collation을 컬럼에 직접 적용. 코드 수정 0줄, NOT NULL 제약 유지, 정상 정렬 확인.

```sql
ALTER TABLE book
  ALTER COLUMN title TYPE VARCHAR(255) COLLATE "ko-KR-x-icu";
```

**의의** — 숫자·날짜는 collation 영향을 받지 않아 문자열 정렬에서만 문제가 드러남. 정렬 이상은 코드보다 **DB collation을 먼저 의심**하고, DB 직접 쿼리로 애플리케이션 vs DB 문제를 빠르게 분리할 것. 다국어 정렬은 처음부터 collation 설계를 고려해야 함.

</details>

</details>

---

<details>
<summary><strong>김지성</strong></summary>

<br>

<details>
<summary><strong>랭킹 및 목록 조회 시 N+1 쿼리 발생</strong></summary>

<br>

**문제 상황**

도서 랭킹이나 리뷰 목록을 조회할 때, 리스트에 포함된 유저의 수(N)만큼 유저 닉네임이나 추가 연관 데이터를 가져오기 위한 단건 SELECT 쿼리가 반복적으로 발생하여 데이터베이스 부하가 증가함.

**원인**

엔티티 간의 연관관계를 순회할 때, 리스트의 각 항목마다 개별적으로 연관 데이터를 조회하는 JPA의 지연 로딩(Lazy Loading) 특성으로 인해 추가 쿼리가 파생됨.

**해결 방법**

- IN 절을 활용한 일괄 조회(Batch Fetching) 방식을 도입하여 쿼리 로직 리팩토링
- 다건의 데이터를 단 1번의 쿼리로 가져온 뒤 애플리케이션 메모리 단에서 매핑하도록 변경하여 전체 쿼리 발생 횟수를 1회로 단축

</details>

<details>
<summary><strong>부모 데이터 삭제 시 FK 제약조건 위반 (500 에러)</strong></summary>

<br>

**문제 상황**

도서나 유저 등 원본(부모) 데이터를 삭제하려고 할 때, 인기 랭킹이나 리뷰 같은 하위 연관 데이터가 남아있어 외래키(FK) 제약조건 위반 예외가 발생하고 500 내부 서버 에러로 처리됨.

**원인**

DB 무결성을 위해 하위 자식 레코드가 존재하는 상태에서는 부모 레코드를 지울 수 없도록 설정되어 있으나, 애플리케이션 레벨에서 자식 데이터를 먼저 정리하는 연쇄 삭제 로직이 누락됨.

**해결 방법**

- 원본 데이터 삭제 트랜잭션 진행 시 스프링 이벤트(EventPublisher, ex: BookDeletedEvent)를 발행하도록 구조 개선
- 이벤트 리스너를 통해 얽혀있는 하위 연관 데이터들을 먼저 안전하게 지워내는 '선행 연쇄 삭제' 로직을 구현하여 DB 무결성 유지 및 에러 방지

</details>

</details>


---

<details>
<summary><strong>이경신</strong></summary>
<br>
<details>
<summary><strong>수정 전 썸네일 이미지 고아파일</strong></summary>
<br>

**문제 상황**<br>
도서 정보 수정 시 새로운 썸네일이 업로드될 때, 기존 스토리지에 있던 이미지 파일이 삭제되지 않고 누적되어 고아 파일이 생기는 문제 인식

**해결 과정**<br>
실시간 API 요청 사이클 안에서 외부 스토리지 삭제 로직까지 동기적으로 처리하면 응답 속도 저하 및 트랜잭션 롤백 시 불일치 위험이 존재함

**결과**<br>
고아 파일 처리 로직을 메인 비즈니스 로직에서 분리하여, Spring Batch를 활용해 유휴 시간대에 비동기/일괄 처리하도록 아키텍처 개선
이를 통해 API 응답 성능을 방어하고 스토리지 비용 누수를 차단함

</details>

<details>
<summary><strong>R&R 충돌</strong></summary>
<br>

**문제 상황**<br>
프로젝트 진행 중 팀원 간의 역할 분담이 모호해져, 두 명이 동일한 API 개발 진행
해당 API는 다른 팀원 분이 거의 완성하신 상태라 개발하던 작업을 중단해야 하는 사건 발생

**해결 과정**<br>
단순한 업무 분담 조정을 넘어, 프로젝트 완성도를 높이기 위해 아무도 맡지 않았던 '비기능적 요구사항'인 성능 및 부하 테스트 영역으로 시야를 넓힘
오픈소스 부하 테스트 툴인 k6를 도입하여 핵심 API의 성능 병목 구간을 탐색

**결과**<br>
R&R 충돌을 주도적으로 회피함과 동시에, 팀 내 성능 테스트 환경을 구축하고 객관적인 지표를 바탕으로 백엔드 시스템의 안정성을 검증하는 기여를 함


</details>

<details>
<summary><strong>영속성 계층 분리</strong></summary>
<br>

**문제 상황**<br>
하나의 트랜잭션에서 DB저장과 S3 업로드가 묶여 파일이 업로드 되는 동안 DB 커넥션 풀에 장애 발생 가능성 인지

**해결 과정**<br>
BookPersistence라는 중간 계층 컴포넌트를 분리
S3 업로드 로직과 DB 저장 로직을 분리하여 S3 업로드는 트랜잭션 밖에서 이뤄지도록 함

**결과**<br>
DB저장이 S3와 독립적으로 이뤄질 수 있도록 구성하여 DB 커넥션 풀 고갈 문제 방지

</details>

</details>
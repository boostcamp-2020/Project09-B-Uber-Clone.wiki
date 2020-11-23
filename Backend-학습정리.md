<details>
<summary>1. Mongoose</summary>

# # Mongoose

- MongoDB를 이용한 객체 모델링을 제공하는 NPM 모듈 및 ODM (Object Document Modeling/Mapping)
- promise, callback 을 자유자재로 전환할 수 있다. (?)
- 자체 검증(validation)과 타입 변환이 가능

### schema

- MongoDB는 테이블이 없기 때문에 아무 데이터나 넣어도 에러가 나지 않기 때문에 문제가 생길 수 있다.
- 이러한 문제를 막기 위해 몽구스는 스키마를 도입했다.
- 스키마를 기준으로 DB에 데이터를 넣기 전에 먼저 검사한다. → 스키마에 어긋나면 에러 발생
- 작성된 스키마를 독립적인 모델로 관리할 수 있다.
- 스키마 수정이 쉽다.

### vs Graphql의 schema

- 데이터 타입을 정의 → 가져올 데이터의 형태
- mongoose의 스키마와 비슷한 구조
- 쿼리가 실행될 때마다 타입 시스템에 기초하여 쿼리가 유효한지 검사한다.
</details>
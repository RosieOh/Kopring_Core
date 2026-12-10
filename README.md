# Kopring_Core

Kotlin + Spring Boot로 만든 **선착순 쿠폰 발급 시스템**이자, 그 실제 코드로 배우는 교재입니다.
관리자가 "100장 한정 5천원 할인" 같은 이벤트를 만들면, 회원이 시작 시각에 몰려와 쿠폰을 받습니다.
동시에 몰려도 수량이 넘치지 않게 하고, 몰림이 다른 기능을 막지 않게 하는 것이 핵심 주제입니다.

> 코드를 따라 배우고 싶다면 [교재(docs/README.md)](docs/README.md)부터 보세요.
> 브라우저에서 책처럼 읽으려면 [docs/book/index.html](docs/book/index.html)을 여세요.

## 주요 기능

- **쿠폰 이벤트**: 관리자가 이벤트를 만들고 수정·삭제·조회
- **두 가지 발급 방식**

  | 방식 | 흐름 | 특징 |
  |---|---|---|
  | 즉시 발급 `DIRECT` | 요청 → 사전 검사 → DB 발급 → 응답 | 결과를 바로 알지만, 몰리면 DB 커넥션이 먼저 찹니다 |
  | 대기열 `QUEUE` | 요청 → Redis 대기열 → 202 응답 → 워커가 차례로 발급 | DB 부하가 워커 속도로 고정되고, 결과는 조회나 SSE로 받습니다 |

- **동시성 제어**: 원자적 UPDATE(기본) 또는 Redis 분산락, 동시 실행 제한(벌크헤드)
- **인증**: JWT 액세스·리프레시 토큰, 재발급, 로그아웃(블랙리스트)
- **알림 신뢰성**: 발급 알림을 outbox 테이블로 "반드시 한 번은" 보냄
- **관측**: Micrometer, Prometheus, Grafana 대시보드
- **부하 테스트**: k6로 두 방식을 비교 ([load-test](load-test/README.md))

## 기술 스택

| 구분 | 사용 기술 |
|---|---|
| 언어 / 빌드 | Kotlin 2.1, Java 21 (가상 스레드), Gradle (Kotlin DSL) |
| 프레임워크 | Spring Boot 3.4 (Web, Data JPA, Security, Validation, Actuator, AOP) |
| 데이터 | MySQL 8.4 (Flyway 마이그레이션), Redis 7.4 (Redisson) |
| 인증 | JWT (jjwt), Spring Security |
| 문서 | springdoc OpenAPI (Swagger UI) |
| 알림 | Solapi(알림톡) 연동 |
| 관측 | Micrometer, Prometheus, Grafana |
| 테스트 | JUnit, MockK, Testcontainers(MySQL·Redis), ktlint |

## 구조

```
src/main/kotlin/com/site
├─ presentation     컨트롤러와 DTO (admin, auth, coupon, member)
├─ domain           비즈니스 규칙 (auth, coupon, member, notification)
├─ infrastructure   외부 연동 (redis, security/jwt, biztalk, async, database, swagger)
└─ independent      어느 계층에도 속하지 않는 공통 코드 (config, error, lock, response, util)
```

계층 간 의존 방향은 테스트(`LayerDependencyTest`)로 검증합니다.
DB 스키마는 `src/main/resources/db/migration`의 Flyway 스크립트가 관리합니다.

## 빠른 시작

필요한 것: JDK 21, Docker.

```bash
docker compose up -d        # MySQL(3306), Redis(6380)
./gradlew bootRun           # local 프로필로 실행
```

모니터링까지 함께 띄우려면:

```bash
docker compose --profile monitoring up -d   # + Prometheus(9090), Grafana(3000)
```

## 테스트

```bash
./gradlew ktlintCheck       # 코드 스타일
./gradlew test              # Testcontainers가 Docker로 MySQL·Redis를 띄웁니다
```

CI(GitHub Actions)는 PR과 `main`·`develop` 푸시마다 ktlint, 테스트, 교재(Markdown ↔ HTML 일치 여부)를 확인합니다.

## API

| 경로 | 설명 |
|---|---|
| `POST /api/members`, `GET /api/members/me` | 회원 가입, 내 정보 |
| `POST /api/auth/login`, `/reissue`, `/logout` | 로그인, 토큰 재발급, 로그아웃 |
| `GET /api/coupon-events` | 쿠폰 이벤트 목록 |
| `POST /api/coupon-events/{id}/issue` | 즉시 발급 |
| `POST /api/coupon-events/{id}/queue` | 대기열 진입 |
| `GET /api/coupon-events/{id}/queue/me`, `/queue/me/stream` | 내 순번·결과 조회, SSE 스트림 |
| `GET /api/members/me/coupons`, `POST /api/members/me/coupons/{id}/use` | 내 쿠폰, 쿠폰 사용 |
| `/api/admin/coupon-events/**` | 관리자: 이벤트 생성·조회·수정·삭제 |

전체 명세는 앱을 띄운 뒤 Swagger UI에서 확인하세요 (운영 프로필에서는 꺼 둘 수 있습니다).

## 배포

운영 이미지는 `Dockerfile`로 빌드합니다. 실행 시 아래 환경변수가 필요하고, 빠지면 기동 즉시 실패합니다.
(자세한 항목은 `src/main/resources/application-prod.properties` 참고)

```
DB_URL  DB_USERNAME  DB_PASSWORD  REDIS_HOST  JWT_SECRET
```

개발 서버용 이미지는 `Dockerfile.dev`입니다. 실행 프로필은 `SPRING_PROFILES_ACTIVE`로 지정합니다.

## 교재

선착순 쿠폰 코드로 Kotlin과 Spring Boot를 배우는 13개 장입니다.

| 장 | 주제 |
|---|---|
| 1 | Kotlin 기초 |
| 2 | 스프링이 Kotlin을 만나면 |
| 3 | 프로젝트 구조와 계층 |
| 4 | JPA 엔티티를 Kotlin으로 |
| 5 | 웹 계층과 예외 처리 |
| 6 | 인증 |
| 7 | 동시성 제어 |
| 8 | 비동기와 신뢰성 |
| 9 | Redis 대기열 |
| 10 | 테스트 |
| 11 | 관측과 부하 테스트 |
| 12 | 다음 공부와 연습 문제 |
| 13 | 심화: 가상 스레드와 몰림 대응 |

읽는 순서, 장별 질문, 빠른 길은 [docs/README.md](docs/README.md)에 있습니다.

## 라이선스

TODO: 라이선스를 정해 주세요.

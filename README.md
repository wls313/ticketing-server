# 🎫 Ticketing Server

한정 수량 티켓 예매에 동시 사용자 1만 명이 몰리는 상황을 목표로 만드는 백엔드 서버입니다.
초과 판매와 중복 예매를 직접 재현하고, 해결 방식별 성능을 측정해 비교합니다.

> 개인 프로젝트 · 2026.12 ~ 진행 중

## 해결하려는 문제

| 문제 | 해결 방법 |
|---|---|
| 동시 요청으로 인한 초과 판매 | DB 락, Redis 분산 락, Redis 원자 연산 비교 |
| 순간적인 트래픽 집중 | Redis Sorted Set 대기열 + 입장 토큰 |
| 재시도로 인한 중복 예매 | 멱등성 키, DB 유니크 제약 |
| 봇의 반복 요청 | 속도 제한 |

## 기술 스택

- **Backend**: Java 17, Spring Boot 4, Spring Data JPA
- **Database**: MySQL 8, Redis (예정)
- **Infra**: Docker, AWS EC2, Nginx, GitHub Actions (예정)
- **Test**: JUnit 5, k6 (예정)

## 아키텍처

```mermaid
flowchart LR
    U[사용자 / k6] --> N[Nginx]
    N --> Q[대기열 API]
    Q --> P[구매 API x2]
    P --> R[(Redis)]
    P --> M[(MySQL)]
```

## 진행 상황

- [x] ERD 설계, 프로젝트 초기 설정
- [ ] 기본 예매 API
- [ ] EC2 배포, 자동 배포
- [ ] 초과 판매 재현, 기준값 측정
- [ ] 동시성 해결 방식 비교
- [ ] 대기열, 캐시
- [ ] 보안, 봇 차단
- [ ] 서버 확장 비교

## 문서

- [ERD](docs/erd.md)
- [측정 기록](docs/measurements.md)

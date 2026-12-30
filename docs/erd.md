# ERD v1

## users
| 컬럼 | 설명 |
|---|---|
| id | PK |
| name | |
| role | USER / ADMIN |
| created_at | |

## events
| 컬럼 | 설명 |
|---|---|
| id | PK |
| title | |
| venue | |
| event_at | 공연 일시 |
| open_at | 예매 오픈 시각 |
| price | |
| total_seats | |
| remaining_seats | DB 락 비교 실험용 |
| status | READY / OPEN / SOLD_OUT |
| version | 낙관적 락용 |
| created_at | |

## reservations
| 컬럼 | 설명 |
|---|---|
| id | PK |
| user_id | FK |
| event_id | FK |
| price | 예매 시점 가격 복사 |
| status | PENDING / COMPLETED / FAILED / CANCELED |
| request_id | UK, 멱등성 키 |
| created_at | |

- (user_id, event_id) UK: 1인 1매 제한
- users 1:N reservations, events 1:N reservations

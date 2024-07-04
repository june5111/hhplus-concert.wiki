## Concert API
| Method | URI                                                          | description         |
|-----|--------------------------------------------------------------|-----------------------|
| POST | [/concert/wait/register](#1-대기열-등록)                       | 대기열 등록                |              
| GET | [/concert/wait/status/{userId}](#2-대기열-상태-조회)             | 대기 상태 조회             |
| GET | [/concert/reservation/dates](#3-예약-가능한-콘서트-조회)               | 예약 가능한 콘서트와 날짜 조회 |
| GET | [/concert/{concertOptionId}/reservation/seats](#4-콘서트-좌석-조회) | 예약 가능한 좌석 정보 조회   |
| POST | [/concert/reservation](#5-콘서트-좌석-예약)                         | 콘서트 예약                |
|POST| [/concert/payment](#6-결재)                                    | 결제                 |
|PATCH| [/point](#7-포인트-충전)                                          | 포인트 충전                |
|GET| [/point/{userId}](#8-포인트-조회)                                 | 포인트 조회                |
--------------------------------------------------------------------------
### 1. 대기열 등록
콘서트 예약을 위해 사용자를 대기열에 등록.

| Method | URI | Description         |
|-----|-----|---------------------|
| POST |/concert/waiting/register| 대기열 등록| 

<b>Request</b>
```https request
  curl -X POST /concert/wait/register 
  -H "Content-Type: application/json" 
  -d '{ 
        "userId": {userId} 
      }'
```
<b>Response</b>
```json
{
    "wait_number": 10
}
```
```json
{

  "message": "이미 대기중 입니다."
}
```
--------------------------------------------------------------------------
### 2. 대기 상태 조회
사용자의 상태 조회.

| Method | URI | Description        |
|-----|-----|--------------------|
| GET |/concert/wait/status/{userId}| 대기열 상태 조회|

<b>Request</b>
```https request
  curl -X GET /concert/wait/status/{userId} 
```
<b>Response</b>

** status - WAIT(대기), ONGOING(진행), DONE(만료) **
```json
{
  "code": "WAIT",
  "message": "현재 N번째 입니다."
}
```
```json
{
  "code": "ALREADY_GOING_USER",
  "message": "사용자의 순번 입니다."
}
```
--------------------------------------------------------------------------
### 3. 예약 가능 콘서트 조회
예약 가능한 콘서트 조회.

| Method | URI | Description         |
|-----|-----|---------------------|
| GET |/concert/reservation/dates| 예약 가능한 콘서트 및 날짜 조회 |

<b>Request</b>
```https request
  curl -X GET /concert/reservation/dates
```
<b>Response</b>
```json
{
  "code": "WAITING_EXPIRE",
  "message": "대기열이 만료되었습니다."
}
```
```json
{
  "code": "NO_AVAILABLE_CONCERT",
  "message": "예약 가능한 콘서트가 없습니다."
}
```
```json
[
  {
    "concert_id": 1,
    "concert_title": "토트넘 손흥민 주전 경기",
    "concert_hall": "수원월드컵 경기장",
    "concert_host": "대한축구협회",
    "concert_start_date": "2024-07-30 19:00:00"
    
  },
  {
    "concert_id": 2,
    "concert_title": "뉴진스 단독 콘서트",
    "concert_hall": "도쿄돔",
    "concert_host": "어도어",
    "concert_start_date": "2024-07-31 20:00:00"
  },
  {
    "concert_id": 3,
    "concert_title": "밤새고 출근하기 모임",
    "concert_hall": "게더타운",
    "concert_host": "밤을새는 사람들",
    "concert_start_date": "2024-07-29 03:56:00"
  }
]
```
--------------------------------------------------------------------------
### 4. 콘서트 좌석 조회
해당 콘서트 중 예매가 가능한 좌석 조회.

| Method | URI                                          | Description         |
|-----|----------------------------------------------|---------------------|
| GET | /concert/{concertOptionId}/reservation/seats | 예매가능한 좌석 정보 조회|

<b>Request</b>
```https request
  curl -X GET /concert/{concertOptionId}/reservation/seats
```
<b>Response</b>
```json
{
  "code": "WAITING_EXPIRE",
  "message": "대기열이 만료되었습니다."
}
```
```json
{
  "code": "NO_AVAILABLE_CONCERT",
  "message": "예약 가능한 콘서트가 없습니다."
}
```
```json
{
  "code": "NO_AVAILABLE_SEATS",
  "message": "예약 가능한 좌석이 없습니다."
}
```
```json
{
  "concertOptionId" : 1,
  "seats": [
    {
      "seat_id": 1,
      "seat_no": 1,
      "price": 5000
    },
    {
      "seat_id": 2,
      "seat_no": 2,
      "price": 5000
    },
    {
      "seat_id": 3,
      "seat_no": 3,
      "price": 5000
    },
    {
      "seat_id": 4,
      "seat_no": 4,
      "price": 5000
    },
    {
      "seat_id": 5,
      "seat_no": 5,
      "price": 5000
    }
  ]
}
```
--------------------------------------------------------------------------
### 5. 콘서트 좌석 예약
콘서트 좌석을 예매하며, 5분동안 예매상태.

| Method | URI | Description |
|-----|-----|------------|
| POST |/concert/reservation| 콘서트 예매   |

<b>Request</b>
```https request
  curl -X POST /concert/reservation 
  -H "Content-Type: application/json" 
  -d '{ 
        "userId": {userId}, 
        "concertOptionId": {concertOptionId}, 
        "seatNo": {seatNo} 
      }'
```
<b>Response</b>
```json
{
  "code": "WAITING_EXPIRE",
  "message": "대기열이 만료되었습니다."
}
```
```json
{
  "code": "ALREADY_RESERVED",
  "message": "이미 선택된 좌석입니다."
}
```
```json
{
  "code": "NOT_EXIST_SEAT",
  "message": "좌석이 존재하지 않습니다."
} 
```
```json
{
  "code": "SUCCESS",
  "message": "좌석 예매 완료. 5분내 결제하지 않을 시 취소됩니다."
} 
```
--------------------------------------------------------------------------
### 6. 결재
예매한 콘서트 좌석 결제.

| Method | URI | Description           |
|-----|-----|-----------------------|
|POST|/concert/payment| 좌석 결제                 |

<b>Request</b>
```https request
  curl -X PATCH /concert/payment 
  -H "Content-Type: application/json" 
  -d '{ 
        "userId": "{userId}"
      }'
```
<b>Response</b>
```json
{
  "code": "WAITING_EXPIRE",
  "message": "대기열이 만료되었습니다."
}
```
```json
{
  "code": "NO_SEAT",
  "message": "예매된 좌석이 없습니다."
} 
```
```json
{
  "code": "NOT_ENOUGH_POINTS",
  "insufficient_point": 1000,
  "point": 4000,
  "message": "포인트가 부족합니다."
} 
```
```json
{
  "status": "SUCCESS",
  "message": "{concertTitle} | {seatNo} | {concertStartDate}"
} 
```
--------------------------------------------------------------------------
### 7. 포인트 충전


| Method | URI | Description          |
|-----|-----|----------------------|
|PATCH|/point| 포인트 충전               |

<b>Request</b>
```https request
  curl -X PATCH /point 
  -H "Content-Type: application/json" 
  -d '{
        "userId": "{userId}", 
        "point": {point}
      }'
```
<b>Response</b>
```json
{
  "status": "SUCCESS",
  "charge_point": 5000, 
  "point": 5000
}
```
--------------------------------------------------------------------------
### 8. 포인트 조회

| Method | URI | Description           |
|-----|-----|-----------------------|
|GET|/point/{userId}| 포인트 조회                |

<b>Request</b>
```https request
  curl -X GET /point/{userId}
```
<b>Response</b>
```json
{
  "status": "SUCCESS",
  "point": 5000
}
```
--------------------------------------------------------------------------
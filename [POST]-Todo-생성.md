## Request

| Method |                   URL                   | Description |
| :----: | :-------------------------------------: | :---------: |
|  POST  | http://{SERVER_URL}/{VERSION}/api/tasks |  Todo 생성  |

*공통

- SERVER_URL : 서버 주소
- VERSION : 버전 ex) v1, v2... 



### Request Header

|   Parameter   |  Type  | Required |                  Description                   |
| :-----------: | :----: | :------: | :--------------------------------------------: |
| Authorization | String |   필수   |            유저 로그인 토큰 인증키             |
| Content-Type  | String |   필수   | 요청이 보내는 메시지 타입 ex) application/json |

### Request Body

| Parameter |  Type   | Required |  Description   |
| :-------: | :-----: | :------: | :------------: |
|   title   | string  |   필수   |  todo의 제목   |
|    day    | integer |   필수   | 금일 Day Code  |
|    uid    | string  |   필수   | 유저 고유의 키 |

### Example

```
[GET] http://{SERVER_URL}/{VERSION}/api/tasks
```



## Response

### Response Syntax

```json
{
  "day": 20230519,
  "uid": "(유저 고유키)",
  "id": "(param Id값)",
  "title": "운동하기",
  "finish":false,
  "category": "",
  "deadline": 0,
  "repeat": "",
  "alarm": 0,
  "level": [],
  "files": [],
  "memo": {}
}
```

### Response Elements

| Parameter  |                    Type                    | Required |             Description              |
| :--------: | :----------------------------------------: | :------: | :----------------------------------: |
|    day     |                  integer                   |   필수   |        해당 날짜의 고유 번호         |
|    uid     |                   string                   |   필수   |            유저의 고유키             |
|     id     |                   string                   |   필수   |        task 개별의 고유 번호         |
|   title    |                   string                   |   필수   |              작업 제목               |
|  category  | categoryType<sup>*Category Type 참고</sup> |   선택   |              범주 선택               |
|  deadline  |                  integer                   |   선택   |              기한 설정               |
|   repeat   |  Repeat Type<sup>*Repeat Type 참고</sup>   |   선택   |              반복 설정               |
|   alarm    |                  integer                   |   선택   |              알람 설정               |
|   level    |                   object                   |   선택   |              단계 추가               |
|   index    |                  integer                   |   필수   |             단계의 순서              |
|    text    |                   string                   |   필수   |             단계의 내용              |
|    memo    |                   object                   |   선택   |              메모 추가               |
|   mtext    |                   string                   |   선택   |             메모의 내용              |
| updatedAt  |                  interger                  |   필수   |            업데이트 시간             |
|   files    |                    file                    |   선택   |              파일 추가               |
|    _id     |                   string                   |   필수   |          파일의 고유 아이디          |
|    name    |                   string                   |   필수   |            첨부한 파일명             |
|    size    |                  integer                   |   필수   |              파일 크기               |
| created_at |                   string                   |   필수   |          파일을 첨부한 날짜          |
|    url     |                   string                   |   필수   |            파일 저장 url             |
|  metadata  |                   object                   |   필수   |           파일의 메타 정보           |
|    type    |                    file                    |   필수   | 파일의 타입 ex) image/jpeg, mage/png |
|   width    |                  integer                   |   선택   |           이미지 파일 너비           |
|   height   |                  integer                   |   선택   |           이미지 파일 높이           |
|    _uid    |                   string                   |   필수   |            유저의 고유 키            |

## Reference

*Category Type

| Category | Description |
| -------- | ----------- |
| Blue     | 파랑        |
| Green    | 초록        |
| Orange   | 오렌지      |
| Purple   | 보라        |
| Red      | 빨강        |
| Yellow   | 노랑        |

*Repeat Type

| Category     | Description |
| ------------ | ----------- |
| EveryDay     | 매일        |
| everyWeekDay | 평일        |
| everyWeeks   | 매주        |
| everyMonths  | 매월        |
| everyYears   | 매년        |
| Yellow       | 노랑        |





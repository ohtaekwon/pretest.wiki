## Request

| Method |                    URL                     | Description |
| :----: | :----------------------------------------: | :---------: |
| DELTE  | http://{SERVER_URL}/{VERSION}/api/tasks/id |  Todo 삭제  |

*공통

- SERVER_URL : 서버 주소
- VERSION : 버전 ex) v1, v2... 



### Request Header

|   Parameter   |  Type  | Required |                  Description                   |
| :-----------: | :----: | :------: | :--------------------------------------------: |
| Authorization | String |   필수   |            유저 로그인 토큰 인증키             |
| Content-Type  | String |   필수   | 요청이 보내는 메시지 타입 ex) application/json |

### Request Elements

| Parameter |  Type  | Required |     Description     |
| :-------: | :----: | :------: | :-----------------: |
|    id     | string |   필수   | 삭제할 Todo의 id 값 |

### Example

```
[GET] http://{SERVER_URL}/{VERSION}/api/tasks/{todo의 id}
```



## Response

### Response Syntax

```json
{
 "id":"todo의 id"
}
```


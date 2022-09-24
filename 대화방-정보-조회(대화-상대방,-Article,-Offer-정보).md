## Request

### Header
- Content-Type: application/json
- token: jwt.token.here


## Response

### Header
- Content-Type: application/json

### Body

#### 구조

return [MessageRoomInfo](./Response_Format#MessageRoomInfo)

#### 예시
|statusCode|message|data|
|--|--|--|
|200|"success"||
|500|"알 수 없는 서버 오류가 발생했습니다."||
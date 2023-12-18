## 샘플 API

ooo를 반환한다.

#### 1. URL

&nbsp;&nbsp;&nbsp;&nbsp;/user/sample

#### 2. Method

&nbsp;&nbsp;&nbsp;&nbsp;`GET`

#### 3. Request Params

| key | type |
| --- | --- |
| user_name | String (required) |

#### 4. Response Data

| key | type | value |
| --- | --- | --- |
| character_name | String OR Null | 로그인 실패 시 null |
| resultmodel | Object | |
| resultmodel.status | String | "success" (성공 시)<br />"fail" (실패 시) |
| resultmodel.message | String | "로그인되었습니다." (성공 시)<br />"회원가입이 필요합니다." |

#### 5. Sample Call

```javascript
fetch(
  "/user/login",
  {
    method: "POST",
    headers: {
      Content-Type: "application/json",
    },
    body: JSON.stringify({ user_number: "abc" })
  }
);
```
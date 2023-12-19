## 로그인

회원 정보를 반환한다.

#### 1. URL

&nbsp;&nbsp;&nbsp;&nbsp;/user/login

#### 2. Method

&nbsp;&nbsp;&nbsp;&nbsp;`POST`

#### 3. Request Params

| key | type |
| --- | --- |
| user_name | String (required) |

#### 4. Response Data

| key | type | value |
| --- | --- | --- |
| UserModel.character_name | String OR Null | 로그인 실패 시 null |
| ResultModel | Object | |
| ResultModel .status | String | "success" (성공 시)<br />"fail" (실패 시) |
| ResultModel .message | String | "로그인되었습니다." (성공 시)<br />"회원가입이 필요합니다." |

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

## 회원가입

새로운 유저 정보를 생성한다.

#### 1. URL

&nbsp;&nbsp;&nbsp;&nbsp;/user/join

#### 2. Method

&nbsp;&nbsp;&nbsp;&nbsp;`POST`

#### 3. Request Params

| key | type |
| --- | --- |
| user_name | String (required) |
| auth_key | String (required) |
| memberNo | String (required) |

#### 4. Response Data

| key | type | value |
| --- | --- | --- |
| ResultModel | Object | |
| ResultModel .status | String | "success" (성공 시)<br />"fail" (실패 시) |
| ResultModel .message | String | "회원가입되었습니다." (성공 시)<br />"인증번호가 다릅니다."<br />"이미 회원 가입된 계정입니다."<br />"서버오류입니다." |

#### 5. Sample Call

```javascript
fetch(
  "/user/join",
  {
    method: "POST",
    headers: {
      Content-Type: "application/json",
    },
    body: JSON.stringify({ user_number: "abc", auth_key: "123aa", memberNo: "3322" })
  }
);
```

## 회원탈퇴

회원 정보를 삭제한다.

#### 1. URL

&nbsp;&nbsp;&nbsp;&nbsp;/user/delete

#### 2. Method

&nbsp;&nbsp;&nbsp;&nbsp;`POST`

#### 3. Request Params

| key | type |
| --- | --- |
| user_name | String (required) |

#### 4. Response Data

| key | type | value |
| --- | --- | --- |
| ResultModel | Object | |
| ResultModel .status | String | "success" (성공 시)<br />"fail" (실패 시) |
| ResultModel .message | String | "삭제되었습니다." (성공 시)<br />"존재하지 않는 유저입니다." |

#### 5. Sample Call

```javascript
fetch(
  "/user/delete",
  {
    method: "POST",
    headers: {
      Content-Type: "application/json",
    },
    body: JSON.stringify({ user_number: "1234" })
  }
);
```


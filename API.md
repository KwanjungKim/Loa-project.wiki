# user

## 로그인

회원 정보를 반환한다.

#### 1. URL

&nbsp;&nbsp;&nbsp;&nbsp;/api/login

#### 2. Method

&nbsp;&nbsp;&nbsp;&nbsp;`POST`

#### 3. Data Params

| key | type |
| --- | --- |
| user_name (required) | String |

#### 4. Response Data (Success)

| key | type | value |
| --- | --- | --- |
| character_name | string OR null | 로그인 실패 시 null |
| resultmodel | object | |
| resultmodel.status | string | "success" (성공 시)<br />"fail" (실패 시) |
| resultmodel.message | string | "로그인되었습니다." (성공 시)<br />"회원가입이 필요합니다." |

#### 5. Sample Call

```javascript
fetch(
  "/api/login",
  {
    method: "POST",
    headers: {
      Content-Type: "application/json",
    },
    body: JSON.stringify({ user_name: "abc" })
  }
);

***
**Join User**
----
  Returns json data after try to add new User.

* **URL**

  /api/joinUser

* **Method:**

  `POST`

* **Data Params**

  **Required:** `{user_number:[String], auth_key:[String], memberNo:[String]}`

* **Success Response:**

  * **resultmodel**

    * ***status:*** success <br />
    * ***message:*** `회원가입되었습니다.`
 
* **Error Response:**

  * **resultmodel**

    * ***status:*** fail<br />
    * ***message:*** `인증번호가 다릅니다.`

  OR

  * **resultmodel**

    * ***status:*** fail<br />
    * ***message:*** `이미 회원 가입된 계정입니다.`

  OR

  * **resultmodel**

    * ***status:*** fail<br />
    * ***message:*** `서버오류입니다.`

* **Sample Call:** 이 부분 수정좀

  ```javascript
    $.ajax({
      url: "/users/1",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```
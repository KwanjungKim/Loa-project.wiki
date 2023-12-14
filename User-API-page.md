**User Login**
----
  Returns json data about a single user.

* **URL**

  /api/login

* **Method:**

  `POST`

* **Data Params**

  **Required:**
 
   `user_number=[String]`

* **Success Response:**

  * **character_name:** `character_name=[String]`

  * **resultmodel**

    * ***status:*** success <br />
    * ***message:*** `로그인되었습니다.`
 
* **Error Response:**

  * **character_name:** `character_name=null`

  * **resultmodel**

    * ***status:*** fail<br />
    * ***message:*** `회원가입이 필요합니다.`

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

***
**Join User**
----
  Returns json data after try to add new User.

* **URL**

  /api/joinUser

* **Method:**

  `POST`

* **Data Params**

  **Required:**
 
   `{user_number:[String], auth_key:[String], memberNo:[String]}`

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
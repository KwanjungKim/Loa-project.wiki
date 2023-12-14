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
  Returns json data about a single user.

* **URL**

  /api/joinUser

* **Method:**

  `POST`

* **Data Params**

  **Required:**
 
   `{user_number:[String], auth_key:[String], memberNo:[String]}`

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
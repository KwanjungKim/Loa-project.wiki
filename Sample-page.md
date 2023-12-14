**Show User**
----
  Returns json data about a single user.

* **URL**

  /api/login

* **Method:**

  `POST`
  
*  **URL Params**

   NONE

* **Data Params**

  **Required:**
 
   `user_number=[String]`

* **Success Response:**

  * **character_name:** `character_name=[String]`

  * **resultmodel**

    * ***status:*** success <br />
    * ***message:*** `로그인되었습니다.`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "User doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

* **Sample Call:**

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
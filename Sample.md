## Sample API

ooo를 반환한다.

#### 1. URL

&nbsp;&nbsp;&nbsp;&nbsp;/samples/sample

#### 2. Method

&nbsp;&nbsp;&nbsp;&nbsp;`GET`

#### 3. Request Params

| key | type |
| --- | --- |
| test_param | String (required) |

#### 4. Response Data

| key | type | value |
| --- | --- | --- |
| test_res | String OR Null | 로그인 실패 시 null |
| resultmodel | Object | |
| resultmodel.status | String | "success" (성공 시)<br />"fail" (실패 시) |
| resultmodel.message | String | "성공했습니다." (성공 시)<br />"실패했습니다." |

#### 5. Sample Call

```javascript
fetch(
  "/samples/sample",
  {
    method: "GET",
    headers: {
      Content-Type: "application/json",
    },
    body: JSON.stringify({ test_param: "abc" })
  }
);
```
DB insert 시간 기록
CURRENT_TIMESTAMP
DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP

```javascript
<resultMap id="userModelResult" type="loain.backend.model.UserModel">
  <result column="USER_NUMBER" property="userNumber">
</resultMap>

<select id="selectList" parameterType="UserModel" resultMap="userModelResult">
SELECT
<if test='"USER_NUMBER".equals(srchType)'>
  USER_NUMBER AS VAULE
</if>
WHERE 1=1
<if test='"USER_NUMBER".equals(srchType)'>
  AND USER_NUMBER IS NOT NULL
  ORDER BY USER_NUMBER
</if>
```
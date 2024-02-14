## Add article

새로운 게시글 생성.

#### 1. URL

&nbsp;&nbsp;&nbsp;&nbsp;/board/addarticle

#### 2. Method

&nbsp;&nbsp;&nbsp;&nbsp;`POST`

#### 3. Request Params

| key | type |
| --- | --- |
| title | String (required) |
| content | String (required) |
| user_number | String (required) |
| raid_leader | String (required) |
| proficiency | String (required) |
| card_level | String (required) |
| minLevel | int (required) |
| raid_type | String (required) |
| raid_difficulty | String (required) |
| raid_date | Date (required) |
| minGate | int (required) |
| maxGate | int (required) |

파티원 추가(수정해야함)

#### 4. Response Data

| key | type | value |
| --- | --- | --- |
| resultmodel | Object | |
| resultmodel.status | String | "success" (성공 시)<br />"fail" (실패 시) |
| resultmodel.message | String | "게시글이 등록되었습니다." (성공 시)<br />"게시글 등록에 실패했습니다." |

#### 5. Sample Call

```javascript
fetch(
  "/user/login",
  {
    method: "POST",
    headers: {
      Content-Type: "application/json",
    },
    body: JSON.stringify({ 
      title: "글제목",
      content: "글내용",
      user_number: "317829387",
      raid_leader: "캐릭터이름",
      proficiency: "숙련도",
      card_level: "세구빛18",
      minLevel: 1415,
      raid_type: "발탄",
      raid_difficulty: "노말", 
      raid_date: "2024/02/14 15:15",
      minGate: 1,
      maxGate: 2,
    })
  }
);
```

## Read article

게시글 읽기.

#### 1. URL

&nbsp;&nbsp;&nbsp;&nbsp;/board/readarticle

#### 2. Method

&nbsp;&nbsp;&nbsp;&nbsp;`POST`

#### 3. Request Params

| key | type |
| --- | --- |
| board_number | int (required) |

#### 4. Response Data

| key | type | value |
| --- | --- | --- |
| resultmodel | Object | |
| resultmodel.status | String | "success" (성공 시)<br />"fail" (실패 시) |
| resultmodel.message | String | "게시글을 불러왔습니다." (성공 시)<br />"게시글 읽기에 실패했습니다." |
| resultmodel.boardmodel | Object | |
| resultmodel.boardmodel.title | String | |

수정필요

#### 5. Sample Call

```javascript
fetch(
  "/user/login",
  {
    method: "POST",
    headers: {
      Content-Type: "application/json",
    },
    body: JSON.stringify({ 
      board_number: 123
    })
  }
);
```
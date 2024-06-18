# Front-end

# Back-end
## TASK 4: word2Vec 학습 시키기(검색어 - 기업 연관도 API)
### Request

**Endpoint:** `/api/company`

**HTTP Method:** `GET`

**Query Parameter:**
- `word`: 검색할 단어

**Example:**
``` 
api/company?word=불닭
```

### Response
```json
{
"code": "응답 코드",
"status": "HTTP 상태 코드",
"message" : [
      {
        "name": "회사 명",
        "code": "회사 코드",
       "similarity": "유사도"
     },
  ],
  "createdAt": "응답 생성 시간"
}
```
**Example**:
```json
{
    "code": "A003",
    "status": 200,
    "message": [
        {
            "name": "삼양식품",
            "code": "003230",
            "similarity": "0.67607456"
        },
        {
            "name": "오뚜기",
            "code": "007310",
            "similarity": "0.6040337"
        },
        ...
    ],
    "createdAt": "2024-06-18T09:07:31.452Z"
}
```

### Postman
![image](https://github.com/CheatSOL/CheatSOL-BE/assets/83682424/384214ff-265f-4684-9d63-44ffe246156c)

### Issue
- 속도가 최소 3초에서 최대 6초까지 걸려서, 최적화 혹은 캐싱이 필요해 보임.
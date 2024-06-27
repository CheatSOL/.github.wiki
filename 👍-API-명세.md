# API 명세서 Notion 링크
- 해당 문서는 PR에서 구체적으로 설명한 API들을 정리한 문서이다.
- 해당 문서에 없는 API들은 Notion 링크를 통해 확인할 수 있다.<br>

[노션 링크](https://abounding-lasagna-fc5.notion.site/api-6c5910ea3abe47189673256bb8bf05b1?pvs=4)

# 검색어 - 기업 연관도 API
- 상장된 전체 기업을 검색어와의 연관도 순으로 정렬하여 반환
## Request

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

## Postman
![image](https://github.com/CheatSOL/CheatSOL-BE/assets/83682424/384214ff-265f-4684-9d63-44ffe246156c)

## Issue
- 속도가 최소 3초에서 최대 6초까지 걸려서, 최적화 혹은 캐싱이 필요해 보임.


# 종목 뉴스 크롤링 API
- 약 2700여개의 회사의 네이버 종목 뉴스 100개를 크롤링하여 데이터베이스에 저장함.
## Request & Response & Postman
![image](https://github.com/CheatSOL/CheatSOL-BE/assets/135303833/7f65eb65-7f42-4c95-8294-28e9e3dc279f)

## Issue



# SNS 분석 기능을 위한 데이터 수집
- Google Trends unofficial API
- Youtube Data API
- 썸트렌드 웹 크롤링
- 인스타그램 분석웹 미디언스랩 크롤링

## Sometrends 크롤링 API
- login필요시 : post login 요청 보내면 response Cookies에 인증토큰 받아옴
- 받아온 OAuth_Token_Request_State, session 값을 뉴스 크롤링할 때 헤더에 담아서 요청


## 미디언스랩 크롤링 API

## Request
request Header: keyword, ip

## Google Trends API
- node.js버전https://github.com/pat310/google-trends-api
- interestByRegion, dailyTrends, autoComplete 등 다양한 메소드 제공

## Youtube data API
- API key 발급 필요
- 날짜별 요청 제한 존재


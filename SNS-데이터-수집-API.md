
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


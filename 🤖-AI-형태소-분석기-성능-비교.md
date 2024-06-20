## 이슈 사항
- 속도가 빠르고 설치가 간편한 Okt로 토크나이징 진행
- 중복을 제거한 뉴스 데이터 10만개를 기준으로 토크나이징을 진행
- 토크나이징이 제대로 되지 않아 삼성 관련 회사들이 검색 되지 않는 이슈 발생
- 형태소 분석기를 바꿀 필요성이 있어보임
## 들어가기 앞서
### 토크나이징에 사용한 코드
```python
def custom_tokenize(text, company_names):
    tokens = tokenizer.nouns(text)  
    tokens_filtered = set()  


    pattern = '|'.join(company_names)
    matches = re.findall(pattern, text)


    tokens_filtered.update([match.upper() for match in matches])


    for token in tokens:
        for company in company_names:
            if company.upper() in token:
                tokens_filtered.add(company.upper())

    return list(tokens_filtered)


tokenized = [custom_tokenize(name, company_data['name']) for name in company_data['name']]
print(tokenized)
```
- 영어는 전체 Upper 케이스로 전환
- 토크나이저에 회사 이름을 명사 기준으로 토크나이징
- 중복된 내용은 set에 담아 제거
## Okt
### 기업 이름 토크나이징
![image](https://github.com/CheatSOL/.github/assets/83682424/74924cc5-a214-46a0-bdd9-ef8cf734fab5)

## Hanuunam
### 기업 이름 토크나이징
![image](https://github.com/CheatSOL/.github/assets/83682424/8d9e78e6-c123-4cec-9c82-ec3c2bbea3d6)

## Mecab
### 기업 이름 토크나이징
![image](https://github.com/CheatSOL/.github/assets/83682424/4d0ef38d-01cb-4be5-9dfe-5153da7dc170)

## Komoran
### 기업 이름 토크나이징
![image](https://github.com/CheatSOL/.github/assets/83682424/60c0e800-08b3-4a44-93b0-88423b6ea368)

## 결론
- 토큰화는 Hanuunam이 제일 좋아 Hanuunam으로 진행 해볼 예정


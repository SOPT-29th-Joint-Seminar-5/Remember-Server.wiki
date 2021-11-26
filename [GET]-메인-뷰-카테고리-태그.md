|메소드|경로|뷰|설명|
|------|---|---|---|
|GET|/main/tag|main|메인 뷰 카테고리 태그 리스트 전달|

<br>


## 🏹 Request Body
```json

```

***


## 🛡 Response


### 🔵 success 

```JSON

{
    "status": 200,
    "success": true,
    "message": "메인 뷰 카테고리 태그 조회 성공",
    "data": {
        "tagList": [
            "디자이너",
            "마케팅/PR/제휴",
            "IT 기획/개발/디자인",
            "좋은 기획자로 성장하기",
            "회사생활",
            "모두의 토론",
            "경제/재테크",
            "취미/여행/운동",
            "이직/연봉/커리어",
            "은퇴 라이프",
            "명예의 전당",
            "글로벌 회사 근무자",
            "와인과 맥주",
            "대리 라이프",
            "사원 라이프",
            "팀장 라이프"
        ],
        "image": "https://user-images.githubusercontent.com/49263163/143545139-473a98dc-3f59-432c-b581-6eecf4dfe993.png"
    }
}

```



### 🔴 Fail

* 서버 에러

```json
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```
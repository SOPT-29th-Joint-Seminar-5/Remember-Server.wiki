|메소드|경로|뷰|설명|
|------|---|---|---|
|GET|/main|main|메인 뷰 데이터 전달|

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
    "message": "메인 뷰 데이터 조회 성공",
    "data": {
        "mainList": [
            {
                "id": 1,
                "subject": "후배가 내 파트장이 된다면???",
                "tagName": "디자이너",
                "commentCnt": 80,
                "likeCnt": 564
            },
            {
                "id": 4,
                "subject": "디자이너 워라밸 실화인가요?",
                "tagName": "모두의 토론",
                "commentCnt": 44,
                "likeCnt": 453
            }
        ],
        "image": "https://user-images.githubusercontent.com/49263163/143552429-bc5ada3c-140b-4449-b97e-c49797273147.png"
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
|메소드|경로|뷰|설명|
|------|---|---|---|
|POST|/post|post|게시글 작성|

<br>


## 🏹 Request Body
```json

{
    "tagName": "디자이너",                   --> 커뮤니티 태그 이름
    "subject": "제목",
    "contents": "본문"
}

```

***


## 🛡 Response


### 🔵 success 

```JSON

{
    "status": 200,
    "success": true,
    "message": "게시글 생성 성공",
    "data": {
        "post": {
            "id": 10,                        --> 게시글 id
            "communityId": 1,                --> 디자이너 커뮤니티 태그 id
            "subject": "제목",
            "nickname": null,
            "commentCnt": 0,
            "likeCnt": 0,
            "duty": null,
            "contents": "본문"
        }
    }
}

```



### 🔴 Fail

* request 값이 비정상적으로 들어왔을 경우

```json
{
    "status": 400,
    "success": false,
    "message": "파라미터 값이 잘못되었습니다"
}
```

* 존재하지 않는 커뮤니티 태그

```json
{
    "status": 400,
    "success": false,
    "message": "파라미터 값이 잘못되었습니다"
}
```

* 서버 에러

```json
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```
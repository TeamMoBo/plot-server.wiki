## 회원가입 page1

| 메소드 | 경로                   | 짧은 설명 |
| ------ | ---------------------- | --------- |
| POST |  /user/signup | 회원가입 |

### 요청 바디

```
{
    "name": "이상윤",
    "nickname": "서버오빠",
    "age": "28",
    "id": "바보",
    "password": "server",
    "school": "국민대학교",
    "major": "소프트웨어전공",
    "kakaoId": "serverObba",
    "comment": "영화 같이 볼 사람 여기 붙어라"
}
```

### 응답 바디

#### 회원가입 성공
```
{
    "status": 200,
    "message": "회원가입 성공"          
}
```
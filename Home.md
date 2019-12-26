Welcome to the mobo-server wiki!

API 명세서

### BASE URL : 13.125.48.35:5556/


* 유저페이지

| API | 경로 | METHOD |
| ------ | ------- | ------ |
| [로그인](https://github.com/TeamMoBo/mobo-server/wiki/%EB%A1%9C%EA%B7%B8%EC%9D%B8) | /user/signin | POST |
| [회원가입](https://github.com/TeamMoBo/mobo-server/wiki/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85) | /user/signup | POST |

* 메인 페이지

| API | 경로 | METHOD |
| ------ | ------- | ------ |
| [메인페이지](https://github.com/TeamMoBo/mobo-server/wiki/%EB%A9%94%EC%9D%B8%ED%8E%98%EC%9D%B4%EC%A7%80) | /main | GET |

* 마이페이지

| API | 경로 | METHOD |
| ------ | ------- | ------ |
| [마이페이지 - 내정보](https://github.com/TeamMoBo/mobo-server/wiki/%EB%A7%88%EC%9D%B4%ED%8E%98%EC%9D%B4%EC%A7%80---%EB%82%B4%EC%A0%95%EB%B3%B4) | /mypage/info | GET|
| [마이페이지 - 내정보 수정하기](https://github.com/TeamMoBo/mobo-server/wiki/%EB%A7%88%EC%9D%B4%ED%8E%98%EC%9D%B4%EC%A7%80---%EB%82%B4%EC%A0%95%EB%B3%B4-%EC%88%98%EC%A0%95%ED%95%98%EA%B8%B0) | /mypage/info | PUT |

* 메인

| API | 경로 | METHOD |
| ------ | ------- | ------ |
| [메인화면](https://github.com/TeamMoBo/mobo-server/wiki/%EB%A9%94%EC%9D%B8%ED%8E%98%EC%9D%B4%EC%A7%80) | /main | GET|

* 영화

| API | 경로 | METHOD |
| ------ | ------- | ------ |
| [영화조회] | /movie/:movieStatus | GET|
| [영화선택] | /movie | POST|
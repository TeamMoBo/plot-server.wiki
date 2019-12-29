Welcome to the mobo-server wiki!

API 명세서

### BASE URL : 13.125.48.35:7935/


* 유저페이지

| API | 경로 | METHOD |
| ------ | ------- | ------ |
| [로그인](https://github.com/TeamMoBo/mobo-server/wiki/%EB%A1%9C%EA%B7%B8%EC%9D%B8) | /user/postUserSignIn | POST |
| [회원가입](https://github.com/TeamMoBo/mobo-server/wiki/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85) | /user/postUserSignUp| POST |
| [로그인 테스트케이스](https://github.com/TeamMoBo/mobo-server/wiki/%EB%A1%9C%EA%B7%B8%EC%9D%B8-%ED%85%8C%EC%8A%A4%ED%8A%B8%EC%BC%80%EC%9D%B4%EC%8A%A4) | /user/testlogin | POST |
| [회원가입 테스트케이스](https://github.com/TeamMoBo/mobo-server/wiki/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85-%ED%85%8C%EC%8A%A4%ED%8A%B8%EC%BC%80%EC%9D%B4%EC%8A%A4) | /user/testsignup | POST |
* 매칭 시스템

| API | 경로 | METHOD |
| ------ | ------- | ------ |
| [매칭 화면](https://github.com/TeamMoBo/mobo-server/wiki/%EB%A7%A4%EC%B9%AD-%ED%99%94%EB%A9%B4) | /matching | GET |
| [매칭 확인/취소 요청](https://github.com/TeamMoBo/mobo-server/wiki/%EB%A7%A4%EC%B9%AD-%ED%99%95%EC%9D%B8-%EC%B7%A8%EC%86%8C-%EC%A0%84%EC%86%A1) | /matching/confirm | POST |
| [채팅 주소 요청](https://github.com/TeamMoBo/mobo-server/wiki/%EC%B1%84%ED%8C%85-%EC%A3%BC%EC%86%8C-%EC%9A%94%EC%B2%AD) | /matching/address | POST |
| [매칭 결정](https://github.com/TeamMoBo/mobo-server/wiki/%EB%A7%A4%EC%B9%AD-%EA%B2%B0%EC%A0%95) | /matching/decision | POST |

* 마이페이지

| API | 경로 | METHOD |
| ------ | ------- | ------ |
| [마이페이지 - 내정보 조회](https://github.com/TeamMoBo/mobo-server/wiki/%EB%A7%88%EC%9D%B4%ED%8E%98%EC%9D%B4%EC%A7%80---%EB%82%B4%EC%A0%95%EB%B3%B4(%ED%85%8D%EC%8A%A4%ED%8A%B8)) | /mypage/info | GET|
| [마이페이지 - 내정보 텍스트 수정](https://github.com/TeamMoBo/mobo-server/wiki/%EB%A7%88%EC%9D%B4%ED%8E%98%EC%9D%B4%EC%A7%80---%EB%82%B4%EC%A0%95%EB%B3%B4-%EC%88%98%EC%A0%95(%ED%85%8D%EC%8A%A4%ED%8A%B8)) | /mypage/info | PUT |
| [마이페이지 - 내정보 사진 수정](https://github.com/TeamMoBo/mobo-server/wiki/%EB%A7%88%EC%9D%B4%ED%8E%98%EC%9D%B4%EC%A7%80---%EB%82%B4%EC%A0%95%EB%B3%B4-%EC%88%98%EC%A0%95(%EC%82%AC%EC%A7%84)) | /mypage/info/photo | PUT |


* 충전하기

| API | 경로 | METHOD|
| ------ | ------- | ------ |
| [보유티켓 확인](https://github.com/TeamMoBo/mobo-server/wiki/%EB%B3%B4%EC%9C%A0%ED%8B%B0%EC%BC%93-%ED%99%95%EC%9D%B8) | /ticket | GET |
| [티켓 구매](https://github.com/TeamMoBo/mobo-server/wiki/%ED%8B%B0%EC%BC%93-%EA%B5%AC%EB%A7%A4) | /ticket/buy | POST |


* 결제하기

| API | 경로 | METHOD|
| ------ | ------- | ------ |
| [보유티켓 감소](https://github.com/TeamMoBo/mobo-server/wiki/%EB%B3%B4%EC%9C%A0%ED%8B%B0%EC%BC%93-%ED%99%95%EC%9D%B8) | /payment | POST |


* 메인

| API | 경로 | METHOD |
| ------ | ------- | ------ |
| [메인페이지](https://github.com/TeamMoBo/mobo-server/wiki/%EB%A9%94%EC%9D%B8%ED%8E%98%EC%9D%B4%EC%A7%80) | /main | GET|


* 영화

| API | 경로 | METHOD |
| ------ | ------- | ------ |
| [영화조회](https://github.com/TeamMoBo/mobo-server/wiki/%EC%98%81%ED%99%94%EC%A1%B0%ED%9A%8C) | /movie/:movieReleaseStatus | GET|
| [영화선택](https://github.com/TeamMoBo/mobo-server/wiki/%EC%98%81%ED%99%94%EC%84%A0%ED%83%9D) | /movie | POST|
| [영화수정] | /movie | PUT|
Welcome to the mobo-server wiki!

API 명세서

### BASE URL : 13.125.48.35:7935/


★: 서버에 올림

* 유저페이지

| API | 경로 | METHOD |
| ------ | ------- | ------ |
| [로그인★](https://github.com/TeamMoBo/mobo-server/wiki/%EB%A1%9C%EA%B7%B8%EC%9D%B8) | /user/signin | POST |
| [회원가입★](https://github.com/TeamMoBo/mobo-server/wiki/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85) | /user/signup| POST |

* 매칭 시스템

| API | 경로 | METHOD |
| ------ | ------- | ------ |
| [매칭 화면★](https://github.com/TeamMoBo/mobo-server/wiki/%EB%A7%A4%EC%B9%AD-%ED%99%94%EB%A9%B4) | /matching | GET |
| [매칭 확인/취소 요청★](https://github.com/TeamMoBo/mobo-server/wiki/%EB%A7%A4%EC%B9%AD-%ED%99%95%EC%9D%B8-%EC%B7%A8%EC%86%8C-%EC%A0%84%EC%86%A1) | /matching/confirm | POST |
| [채팅 주소 요청★](https://github.com/TeamMoBo/mobo-server/wiki/%EC%B1%84%ED%8C%85-%EC%A3%BC%EC%86%8C-%EC%9A%94%EC%B2%AD) | /matching/address | GET |
| [매칭 결정★](https://github.com/TeamMoBo/mobo-server/wiki/%EB%A7%A4%EC%B9%AD-%EA%B2%B0%EC%A0%95) | /matching/decision | POST |
| [매칭 이력★](https://github.com/TeamMoBo/plot-server/wiki/%EB%A7%A4%EC%B9%AD-%EC%9D%B4%EB%A0%A5) | /matching/info | GET |
| [매칭 페이지 조회★](https://github.com/TeamMoBo/plot-server/wiki/%EB%A7%A4%EC%B9%AD-%ED%8E%98%EC%9D%B4%EC%A7%80-%EC%A1%B0%ED%9A%8C) | /matching/info/:matchingIdx | GET |

* 자동 매칭 알고리즘 (테스트용)

| API | 경로 | METHOD |
| ------ | ------- | ------ |
| 자동 매칭 실행★ | GET | /matching/algorithm | 

* 오늘의 매칭 삭제 (테스트용)

| API | 경로 | METHOD |
| ------ | ------- | ------ |
| 매칭 삭제★ | GET | /matching/deleteall | 

* 마이페이지

| API | 경로 | METHOD |
| ------ | ------- | ------ |
| [마이페이지 - 내정보 조회★](https://github.com/TeamMoBo/plot-server/wiki/%EB%A7%88%EC%9D%B4%ED%8E%98%EC%9D%B4%EC%A7%80---%EB%82%B4%EC%A0%95%EB%B3%B4-%EC%A1%B0%ED%9A%8C) | /mypage/info | GET |
| [마이페이지 - 내정보 해시태그 조회★](https://github.com/TeamMoBo/plot-server/wiki/%EB%A7%88%EC%9D%B4%ED%8E%98%EC%9D%B4%EC%A7%80---%EB%82%B4%EC%A0%95%EB%B3%B4-%ED%95%B4%EC%8B%9C%ED%83%9C%EA%B7%B8-%EC%A1%B0%ED%9A%8C) | /mypage/info/hashtag | GET |
| [마이페이지 - 내정보 텍스트 수정★](https://github.com/TeamMoBo/mobo-server/wiki/%EB%A7%88%EC%9D%B4%ED%8E%98%EC%9D%B4%EC%A7%80---%EB%82%B4%EC%A0%95%EB%B3%B4-%EC%88%98%EC%A0%95(%ED%85%8D%EC%8A%A4%ED%8A%B8)) | /mypage/info | PUT |
| [마이페이지 - 내정보 사진 수정★](https://github.com/TeamMoBo/mobo-server/wiki/%EB%A7%88%EC%9D%B4%ED%8E%98%EC%9D%B4%EC%A7%80---%EB%82%B4%EC%A0%95%EB%B3%B4-%EC%88%98%EC%A0%95(%EC%82%AC%EC%A7%84)) | /mypage/info/photo | PUT |
| [마이페이지 - 내정보 해시태그 수정](https://github.com/TeamMoBo/plot-server/wiki/%EB%A7%88%EC%9D%B4%ED%8E%98%EC%9D%B4%EC%A7%80-%EB%82%B4%EC%A0%95%EB%B3%B4-%EC%88%98%EC%A0%95(%ED%95%B4%EC%8B%9C%ED%83%9C%EA%B7%B8)) | /mypage/info/hashtag | PUT |


* 충전하기

| API | 경로 | METHOD|
| ------ | ------- | ------ |
| [보유티켓 확인★](https://github.com/TeamMoBo/mobo-server/wiki/%EB%B3%B4%EC%9C%A0%ED%8B%B0%EC%BC%93-%ED%99%95%EC%9D%B8) | /mypage/ticket | GET |
| [티켓 구매★](https://github.com/TeamMoBo/mobo-server/wiki/%ED%8B%B0%EC%BC%93-%EA%B5%AC%EB%A7%A4) | /mypage/ticket | PUT |


* 결제하기

| API | 경로 | METHOD|
| ------ | ------- | ------ |
| [보유티켓 감소★](https://github.com/TeamMoBo/plot-server/wiki/%EB%B3%B4%EC%9C%A0%ED%8B%B0%EC%BC%93-%EA%B0%90%EC%86%8C) | /payment | POST |


* 메인

| API | 경로 | METHOD |
| ------ | ------- | ------ |
| [메인 조회★](https://github.com/TeamMoBo/plot-server/wiki/%EB%A9%94%EC%9D%B8-%EC%A1%B0%ED%9A%8C) | /main | GET|


* 영화

| API | 경로 | METHOD |
| ------ | ------- | ------ |
| [영화 예매순 조회★](https://github.com/TeamMoBo/plot-server/wiki/%EC%98%81%ED%99%94-%EC%98%88%EB%A7%A4%EC%88%9C-%EC%A1%B0%ED%9A%8C) | /movie/:movieReleaseStatus | GET|
| [예약 영화 조회★](https://github.com/TeamMoBo/plot-server/wiki/%EC%98%88%EC%95%BD-%EC%98%81%ED%99%94-%EC%A1%B0%ED%9A%8C) | /movie | GET|
| [예약 영화 선택★](https://github.com/TeamMoBo/plot-server/wiki/%EC%98%88%EC%95%BD-%EC%98%81%ED%99%94-%EC%84%A0%ED%83%9D) | /movie | POST|
| [예약 영화 수정](https://github.com/TeamMoBo/plot-server/wiki/%EC%98%88%EC%95%BD-%EC%98%81%ED%99%94-%EC%88%98%EC%A0%95) | /movie | PUT|

* 예약 지우기

| API | 경로 | METHOD |
| ------ | ------- | ------ |
| [예약 지우기★]() | /reservation/delete/:userIdx | GET|
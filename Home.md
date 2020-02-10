기본 접속 ip주소 : 54.180.186.62

-user-
| api | 경로 | 방식 | 필요 값 | 
| ---------- | :--------- | :----------: | ----------: | 
| 회원가입 | /api/user | POST | userId, password, nickname (req.body) |
| 로그인   | /api/user/login | POST | userId, password(req.body)|
| 로그아웃  | /api/user/logout | POST | x|
| 닉네임 변경| api/user/nickname|PATCH | nickname(req.body)|
| 프로필사진 업로드 | api/user/image | POST | image(req.body)|
| 프로필 사진 변경 | api/user/image | PATCH | src(req.body)|
| 회원 탈퇴 | api/user/delete | DELETE | x|

프로필 사진 업로드에서 사진을 올리게 되면 이 사진이 aws의 s3에 저장이 됨.

이 파일의 location을 src로 보내면 유저의 프로필사진의 경로가 저장이 됨.

프로필 사진은 무조건 1장만 보내야함. 여러개 보내면 오류발생이됨.

-wishlist-
| api | 경로 | 방식 | 필요 값 | 
| ---------- | :--------- | :----------: | ----------: | 
|위시리스트 불러오기 | api/wishlist | GET | x|
|위시리스트 등록 | api/wishlist | POST | userId, movieId(req.body)|
|위시리스트 삭제 | api/wishlist | DELETE | userI,d movieId(req.body)|

위시리스트 불러오기에서는 로그인 상태면 로그인한 유저의 id값을 기본으로 해서 조회하게 되므로 값을 보낼필요가 없음

-boxoffice-
| api | 경로 | 방식 | 필요 값 | 
| ---------- | :--------- | :----------: | ----------: | 
|박스오피스 불러오기 | /api/boxoffice/:year | GET | year(req.params)|

-search-
| api | 경로 | 방식 | 필요 값 | 
| ---------- | :--------- | :----------: | ----------: | 
| 영화 검색 | /api/movie/searchbar/:korTitle| GET | korTitle(req.params)|
| 영화 상세검색 | /api/movie/detail/:id | GET | id(req.params)|

영화 검색에서 나오는 결과값 중 해당하는 것을 누르면 그것에 대한 id값을 토대로 상세검색

-diary-
| api | 경로 | 방식 | 필요 값 | 
| ---------- | :--------- | :----------: | ----------: | 
| 다이어리 리스트 | /api/diary | GET | x(로그인한 유저의 id값을 토대로 검색)|
|
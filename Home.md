기본 접속 ip주소 : 3.34.66.42

-user-
| api | 경로 | 방식 | 필요 값 | 반환 값 |
| ---------- | :--------- | :----------: | ----------: | ----------: |
| 회원가입 | /api/user | POST | userId(NotNull), password(NotNull), nickname(NotNull) (req.body) | 유저정보와 회원가입 성공문구 |
| 로그인   | /api/user/login | POST | userId(NotNull), password(NotNull) (req.body)| nickname + 로그인 성공 문구 |
| 로그아웃  | /api/user/logout | POST | x| x |
| 닉네임 변경| api/user/nickname|PATCH | nickname(NotNull) (req.body)| nickname 변경완료 문구 |
| 프로필사진 업로드 | api/user/image | POST | image (NotNull) (req.body)| req.file.location |
| 프로필 사진 변경 | api/user/image | PATCH | image (NotNull) (req.body)| 사진등록완료문구 |
| 회원 탈퇴 | api/user/delete | DELETE | x|

프로필 사진 업로드에서 사진을 올리게 되면 이 사진이 aws의 s3에 저장이 됨.

이 파일의 location을 src로 보내면 유저의 프로필사진의 경로가 저장이 됨.

프로필 사진은 무조건 1장만 보내야함. 여러개 보내면 오류발생이됨.
위에서 로그아웃, 닉네임변경, 프로필사진 변경, 회원탈퇴는 현재 로그인 정보를 기반으로 해당하는 아이디의 id번호를 찾아서 삭제하기 때문에 로그인상태여야함

-wishlist-
| api | 경로 | 방식 | 필요 값 | 반환 값 | 
| ---------- | :--------- | :----------: | ----------: | ----------:|
|위시리스트 불러오기 | api/wishlist | GET | x | json(wishlist) |
|위시리스트 등록 | api/wishlist | POST | userId (NotNull) , movieId (NotNull) (req.body)| json.(newWishlist)|
|위시리스트 삭제 | api/wishlist | DELETE | userId (NotNull), movieId (NotNull) (req.body)| 삭제성공문구 |

위시리스트 불러오기에서는 로그인 상태이므로 로그인한 유저의 id값을 기본으로 해서 조회하게 되므로 값을 보낼필요가 없음

그래서 로그인상태여야함
wishlist는 내가 위시리스트에 넣어놓은 모든 위시리스트 목록
newWishlist는 방금 등록한 위시리스트

-boxoffice-
| api | 경로 | 방식 | 필요 값 | 반환 값 |
| ---------- | :--------- | :----------: | ----------: | ----------: |
|박스오피스 불러오기 | /api/boxoffice | GET | year (NotNull) (req.query)| json(boxOfficeList)|

boxofficeList는 year에 해당하는 모든 영화 리스트

-search-
| api | 경로 | 방식 | 필요 값 | 반환 값 |
| ---------- | :--------- | :----------: | ----------: | ----------: | 
| 영화 검색 | /api/movie/searchbar| GET | korTitle(req.query)| json(searchMovieList) |
| 영화 상세검색 | /api/movie/detail | GET | id(req.query)| json(findDetailMovie) |

영화 검색에서 나오는 결과값 중 해당하는 것을 누르면 그 영화에 대한 id값을 토대로 상세검색
searchMovieList는 검색어를 포함한 모든 영화 리스트
findDetailMovie는 리스트 중 선택한 영화 1개의 모든 정보

-diary-
| api | 경로 | 방식 | 필요 값 | 반환 값 |
| ---------- | :--------- | :----------: | ----------: | ----------: |
| 다이어리 리스트 | /api/diary | GET | x(로그인한 유저의 id값을 토대로 검색)| json(loadDiary) |
| 상세다이어리 | /api/diary/detail | GET | diaryId (NotNULL)(req.query)| json(loadDiaryDetail) |
|다이어리사진등록| /api/diary/image | POST| image (NotNULL) (req.body)| json(req.files.map(v=>v.location) |
|다이어리 등록 | /api/diary | POST | userId (NotNULL), movieId (NotNULL) ,memo (NotNULL) ,createDate (NotNULL) ,image(NULL허용),rating (NotNULL) (req.body)| 다이어리 등록 성공 문구 |
|다이어리 메모 수정 | /api/diary/memo | PATCH | memo(NotNULL) ,userId(NotNULL) ,movieId(NotNULL) (req.body)| memo+수정성공문구 |
|다이어리 날짜 수정 | /api/diary/createDate | PATCH | createDate(NotNULL) ,userId (NotNULL),movieId (NotNULL)| createDate+수정성공문구|
|다이어리 사진 수정 | /api/diary/image | PATCH | image (NotNULL) , diaryId (NotNULL) (req.body)| 수정성공문구|
|다이어리 레이팅 수정 | /api/diary/myRating| PATCH | rating (NotNULL) , userId (NotNULL) , movieId (NotNULL) | rating+수정성공문구 |
|다이어리 삭제 | /api/diary | DELETE | diaryId (NotNULL) (req.body)| 삭제 성공문구 |

사진은 여러개 받을 수 있고 사진 보내게 되면 사진의 정보가 배열방식으로 뜨게 되는데 여기서도 location을 src로 보내주면 됨 보내는 방식은 "사진1, 사진2, 사진3"으로 보내주면 됨
loadDiary는 내가 작성한 모든 다이어리 리스트로 diarylist 테이블
loadDiaryDetail은 내가 작성한 다이어리 중 선택한 것으로 diary 테이블과 movie테이블의 'korTitle','makingNation','releaseDate'랑
이미지인 'src'를 가지고옴
json(req.files.map(v=>v.location)은 이미지 경로들

-recommend-
| api | 경로 | 방식 | 필요 값 | 반환 값 |
| ---------- | :--------- | :----------: | ----------: | ----------: |
|추천목록불러오기|api/recommend|get|x|json(추천목록20개)|

로그인상태에서 쿠키값으로 하기때문에 그냥 됨
# Letsseoul Naming Convention

## 네이밍 스타일
  인텔리제이의 코드 스타일 기능을 이용 하나씩 맞춰 가기로했다. 구글 자바 네이밍 컨벤션(https://github.com/JunHoPark93/google-java-styleguide)과 JPA 네이밍 컨벤션을 참고하여 진행하게 될것같다.
  https://sslblog.tistory.com/190   
  인텔리제이 코드스타일 기능을 찾아 블로깅을 해주신 정수님에게 무한한 감사와 영광을..

## 네이밍 규칙
 어색한 부분에 있어서는 프로젝트를 진행해 나아가며 수정해 나아가기로 하였다.

---

## 동사
c : create  
r : get  
u : update  
d : delete  
다중 : multi  

추후 추가
조회 할때 리턴타입이 Optional 즉 찾는거라 없을수도있다 그럴때는 find로 하면 좋을듯하다.  

## 엔티티
엔티티 명으로 이루어진 복합어는 중간테이블을 의미한다.  
순서대로 화면, 디비, 어플리케이션의 네이밍을 의미한다.

* 테이블(엔티티)

|화면|디비|어플리케이션|
|---|---|---|
|큐레이터 | hotuser | hotuser|
|추천테마 | hottheme| hottheme
|유저 | user| user
|가게찜 | follow_store| storeDibs
|테마찜 | follow_theme| themeDibs
|가게 | store| store
|테마 | theme| theme
|테마스토어| theme_store | themeStore
|리뷰| review| review
|테마태그| theme_tag| themeTag
|태그| tag| tag
|이미지| images| images
|리뷰이미지| review_image| reviewImage

* 컬럼

|화면|디비|어플리케이션|
|---|---|---|
|이모지| emoji	| emoji
|별명| nickname| nickname
|소개글| introduce| introduce
|주소| address| address
|위도| lat| lat
|경도| lng| lng
|상태|status| status
|별점| score| score
|리뷰내용| content| content
|태그구분|divnum| divnum
|경로| path| path
|확장자| ext| ext

* 기타

|화면|디비|어플리케이션|
|---|---|---|
|찜||dibs|
|제안/추천|| rec(recommends)|
|이름(사람)||name|
|이름(사물)||title|
|별명||nickname|

* 엔티티 네이밍을 하고 난 뒤 추후 개선했으면 하는 점  
1. 태그구분/divnum/divnum : tag_div_num/tagDivNum


## DTO
- 내부클래스 요청 DTO : OuterDto.(메소드명)(요청메서드)  
- 내부클래스 응답 DTO : OuterDto.(메소드명)(Response)  
- 단독 응답 DTO : (Some)(Response)Dto  
- 단독 목록 DTO : ListResponseDto  
- Pagenation 목록 DTO : MultiResponseDto  

## ID
엔티티의 식별키를 표기할 때에는 
  - 단독 표기 시 : `id`
  - 외래키 표기 또는 병기 표기 시(예: Store, Theme) : `storeId`, `themeId`

---

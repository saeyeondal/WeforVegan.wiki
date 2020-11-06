### baseURL : http://ec2-18-222-92-67.us-east-2.compute.amazonaws.com:3000  

## 목차
번호|기능|  
----|----| 
1|[회원가입](#1-회원가입)| 
2|[로그인](#2-로그인)|
3|[로그아웃](#3-로그아웃)|
4|[마이페이지 조회](#4-마이페이지-조회)|
5|[마이페이지 수정](#5-마이페이지-수정)|
6|[문의하기 글 등록](#6-문의하기-글-등록)|
7|[좋아요 누른 레시피 조회하기](#7-좋아요-누른-레시피-조회하기)|
8|[레시피 좋아요 누르기](#8-레시피-좋아요-누르기)|
9|[레시피 좋아요 취소하기](#9-레시피-좋아요-취소하기)

## 1. 회원가입
메소드 | 경로 | 설명
---- | ---- | ----
POST | /join | 회원가입
1. request header 
```
{
	id:’admin’
	pwd:’pwd’
	name:’01000000000’,
	sex:’여자’,
	birth:’20대’,
	vegantype:’락토오보’
}
```
2. response  
* success   
```{ code : 200, message : ‘회원가입 성공’ }```
* fail1 : 로그인 되어 있는 경우   
```{ code : 204, message : ’중복 로그인’ }```
* fail2 : 아이디가 다른 유저와 중복되는 경우   
```{code : 204, message : ’아이디 중복’ }```
<br>

## 2. 로그인
메소드 | 경로 | 설명
---- | ---- | ----
POST | /login | 로그인
1. request header 
```
{
	id:’admin’
	pwd:’pwd’
}
```
2. response  
* success  
```{ code : 200, message : ‘로그인 성공’ }```
* fail1 : 로그인 되어 있는 경우  
```{ code : 204, message : ’중복 로그인’ }```
* fail2 : 존재 하지 않는 계정인 경우  
```{code : 204, message : ’존재하지 않는 계정입니다.’ }```
* fail3 : 비밀번호 틀림  
```{code : 204, message : ‘비밀번호가 틀렸습니다.’}```
<br>

## 3. 로그아웃
메소드 | 경로 | 설명
---- | ---- | ----
GET | /logout | 로그아웃
1. response  
* success  
```{ code : 200, message : ‘로그아웃 성공’ }```
* fail1 : 로그인 상태가 아닌 경우  
```{ code : 204, message : ’비회원입니다’ }```
<br>

## 4. 마이페이지 조회
메소드 | 경로 | 설명
---- | ---- | ----
GET | /mypage | 마이페이지 조회
1. response  
* success
```
{ code : 200,
 message : {
	usr_id : ‘id’,
	usr_pw : ‘pwd’,
	usr_name : ‘01000000000’,
	‘usr_sex’ : ‘여자’,
	‘usr_birth’ : ‘20대’,
	‘usr_vegantype’ : ‘락토오보’,
	‘usr_likeidx’ : ‘ 1, 2, 3,’
}}
```
* fail1 : 로그인 되어 있지 않은 경우  
```{ code : 204, message : ’비회원입니다’ }```
* fail2 : db에 아이디가 없는 경우  
```{ code : 204, message : ’존재하지 않는 계정입니다’ }```
<br>

## 5. 마이페이지 수정
메소드 | 경로 | 설명
---- | ---- | ----
POST | /mypage | 마이페이지 수정
1. request header 
```
{
	id:’admin’
	pwd:’pwd’
	name:’01000000000’,
	vegantype:’락토오보’
}
```
2. response  
* success  
```{ code : 200, message : ‘정보 수정 성공’ }```
* fail1 : 로그인 되어 있지 않은 경우  
```{ code : 204, message : ’비회원입니다’ }```
* fail2 : 아이디가 다른 유저와 중복되는 경우  
```{code : 204, message : ’아이디 중복’ }```
<br>

## 6. 문의하기 글 등록
메소드 | 경로 | 설명
---- | ---- | ----
POST | /qna | 문의하기 글 등록
1. request header 
```
{
	content : ’sns 레시피 더 추가해주세요’,
	mail : ‘admin@naver.com’
}
```
2. response  
* success  
```{ code : 200, message : ‘문의 글 올리기 성공’ }```
* fail1 : 로그인 되어 있지 않은 경우  
```{ code : 204, message : ‘비회원입니다’ }```
* fail2 : 아이디가 db에 없는 경우  
```{code : 204, message : ’존재하지 않는 계정입니다’ }```
<br>

## 7. 좋아요 누른 레시피 조회하기
메소드 | 경로 | 설명
---- | ---- | ----
GET | /heart | 좋아요 누른 레시피 목록 받아오기
1. response
* success 1 : 레시피를 아무것도 누르지 않은 경우  
```{}``` 혹은 ```{"apirecipe":{},"snsrecipe":{}}```
* success 2 : api 레시피만 좋아요 누른 경우  
```
{"api_recipe":[{
"recipe_rp_idx":752,
"recipe_rp_name":"구운가지 닭가슴살 샐러드와 들깨소스",
"recipe_rp_source":"api",
"api_category":"반찬",
"api_howtocook":"굽기",
"api_carbohydrate":20,
"api_protein":22,
"api_hashtag":"가슴살",
"api_imgurlsmall":"http://www.foodsafetykorea.go.kr/uploadimg/cook/10_00086_2.png",
"api_imgurlbig":"http://www.foodsafetykorea.go.kr/uploadimg/cook/10_00086_1.png",
"api_recipe":"구운 가지 닭가슴살 샐러드: 닭가슴살 100g, 가지 100g(2/3개), 잎채소 40g, 올리브유 30g(2큰술)/ 들깨 드레싱: 플레인요거트 80g(1개), 양파 20g(1/6개), 레몬즙 20g(1⅓큰술), 꿀 30g(2큰술), 들깨가루 10g(2작은술","api_ingredient":"1. 양파는 잘게 다지고 다진 양파, 들깨가루, 플레인요거트, 꿀, 레몬즙을 섞어 들깨 드레싱을 만든다.a 2. 가지는 길게 길이를 살려 얇게 저민 후 달궈진 프라이팬에 올리브유를 두르고 센불에서 물기가 생기지 않게 굽는다.b 3. 닭가슴살은 가지 길이에 맞춰 썰은 후 달궈진 프라이팬에 올리브유를 두르고 노릇하게 굽는다.c 4. 구운 가지위에 가슴살을 올려 풀어지지 않게 돌돌 말아 놓는다. 5. 잎채소는 찬물에 담가두었다가 물기를 제거한다. 6. 접시에 구운 가지와 닭가슴살 말이를 올리고 잎채소와 들깨 드레싱을 곁들인다.               \r",
"api_calorie":330}],
"sns_recipe":[{
"recipe_rp_idx":1,
"recipe_rp_name":"비건 땅콩버터라떼땅콩버터 1티스푼, 카누아메리카노 1봉, 아가베시럽 1티스푼, 매",
"recipe_rp_source":"twitter",
"sns_url":"https://twitter.com/doll_ekyung/status/1229245927702925312",
"sns_imgurl":null}
]}
```
  * success 3 : sns 레시피만 좋아요 누른 경우  
```
{"api_recipe":[],
"sns_recipe":[
{"recipe_rp_idx":1,
"recipe_rp_name":"비건 땅콩버터라떼땅콩버터 1티스푼, 카누아메리카노 1봉, 아가베시럽 1티스푼, 매",
"recipe_rp_source":"twitter",
"sns_url":"https://twitter.com/doll_ekyung/status/1229245927702925312",
"sns_imgurl":null},
{"recipe_rp_idx":2,
"recipe_rp_name":" 비건맨 심야식당 : 감달볶 <영롱존맛>\n",
"recipe_rp_source":"twitter",
"sns_url":"https://twitter.com/_veganman_/status/1191333903073591297",
"sns_imgurl":null}
]}
```
* success 4 : 두 종류의 레시피 모두 좋아요 누른 경우  
```
{"api_recipe":[{
"recipe_rp_idx":752,
"recipe_rp_name":"구운가지 닭가슴살 샐러드와 들깨소스",
"recipe_rp_source":"api",
"api_category":"반찬",
"api_howtocook":"굽기",
"api_carbohydrate":20,
"api_protein":22,
"api_hashtag":"가슴살",
"api_imgurlsmall":"http://www.foodsafetykorea.go.kr/uploadimg/cook/10_00086_2.png",
"api_imgurlbig":"http://www.foodsafetykorea.go.kr/uploadimg/cook/10_00086_1.png",
"api_recipe":"구운 가지 닭가슴살 샐러드: 닭가슴살 100g, 가지 100g(2/3개), 잎채소 40g, 올리브유 30g(2큰술)/ 들깨 드레싱: 플레인요거트 80g(1개), 양파 20g(1/6개), 레몬즙 20g(1⅓큰술), 꿀 30g(2큰술), 들깨가루 10g(2작은술","api_ingredient":"1. 양파는 잘게 다지고 다진 양파, 들깨가루, 플레인요거트, 꿀, 레몬즙을 섞어 들깨 드레싱을 만든다.a 2. 가지는 길게 길이를 살려 얇게 저민 후 달궈진 프라이팬에 올리브유를 두르고 센불에서 물기가 생기지 않게 굽는다.b 3. 닭가슴살은 가지 길이에 맞춰 썰은 후 달궈진 프라이팬에 올리브유를 두르고 노릇하게 굽는다.c 4. 구운 가지위에 가슴살을 올려 풀어지지 않게 돌돌 말아 놓는다. 5. 잎채소는 찬물에 담가두었다가 물기를 제거한다. 6. 접시에 구운 가지와 닭가슴살 말이를 올리고 잎채소와 들깨 드레싱을 곁들인다.               \r",
"api_calorie":330}],
"sns_recipe":[
{"recipe_rp_idx":1,
"recipe_rp_name":"비건 땅콩버터라떼땅콩버터 1티스푼, 카누아메리카노 1봉, 아가베시럽 1티스푼, 매",
"recipe_rp_source":"twitter",
"sns_url":"https://twitter.com/doll_ekyung/status/1229245927702925312",
"sns_imgurl":null},
{"recipe_rp_idx":2,
"recipe_rp_name":" 비건맨 심야식당 : 감달볶 <영롱존맛>\n",
"recipe_rp_source":"twitter",
"sns_url":"https://twitter.com/_veganman_/status/1191333903073591297",
"sns_imgurl":null}
]}
```
* fail1 : 로그인 되어 있지 않은 경우  
```{ code : 204, message : ’비회원입니다’ }```
* fail2 : 레시피 인덱스 오류  
```{code : 204, message : ’존재하지 않는 레시피입니다’ }```
<br>

## 8. 레시피 좋아요 누르기
메소드 | 경로 | 설명
---- | ---- | ----
POST | /heart/add | 레시피 좋아요 누르기
1. request header 
```
{
	rp_idx : 2
}
```
2. response  
* success  
```{ code : 200, message : ‘수정 완료’ }```
* fail1 : 로그인 되어 있지 않은 경우  
```{ code : 204, message : ’비회원입니다’ }```
* fail2 : db에 아이디 없음  
```{code : 204, message : ’존재하지 않는 계정입니다’ }```
<br>

## 9. 레시피 좋아요 취소하기
메소드 | 경로 | 설명
---- | ---- | ----
POST | /heart/cancle | 레시피 좋아요 취소
1. request header 
```
{
	rp_idx : 2
}
```
2. response  
* success  
```{ code : 200, message : ‘수정 완료’ }```
* fail1 : 로그인 되어 있지 않은 경우  
```{ code : 204, message : ’비회원입니다’ }```
* fail2 : db에 아이디 없음  
```{code : 204, message : ’존재하지 않는 계정입니다’ }```


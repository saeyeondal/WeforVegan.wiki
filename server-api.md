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
9|[레시피 좋아요 취소하기](#9-레시피-좋아요-취소하기)|
10|[좋아요 개수가 많은 레시피 조회하기](#10-좋아요-개수가-많은-레시피-조회하기)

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
<br>

## 10. 좋아요 개수가 많은 레시피 조회하기
메소드 | 경로 | 설명
---- | ---- | ----
GET | /rank | 좋아요 개수가 많은 레시피 6개(api 3개, sns 3개) 조회
1. response  
* success   
```
{"api_recipe":[
{"recipe_rp_idx":775,"recipe_rp_name":"유자 소스 동태살 구이","recipe_rp_source":"api","api_category":"반찬","api_howtocook":"굽기","api_carbohydrate":17,"api_protein":18,"api_hashtag":"발사믹","api_imgurlsmall":"http://www.foodsafetykorea.go.kr/uploadimg/cook/10_00050_2.png","api_imgurlbig":"http://www.foodsafetykorea.go.kr/uploadimg/cook/10_00050_1.png","api_recipe":"동태살 구이동태살 60g(2토막), 올리브유 8g(1⅔작은술), 식초 10g(2작은술), 바질 약간, 달걀 60g(1개)/ 곁들임: 청피망 10g(1/8개), 홍피망 10g(1/8개), 미니새송이버섯 20g(2개), 양파 20g(1/6개), 당근 10g(5×3×1cm), 호박 10g(폭5×두께1cm), 올리브유 약간/ 유자 소스: 유자청 20g(1⅓큰술), 물 10ml(2작은술)/ 발사믹 소스: 발사믹식초 20g(1⅓큰술), 물 10ml(2작은술)","api_ingredient":"1. 손질한 동태살을 물에 헹군 뒤 물기를 뺀다. 2. 그릇에 바질 잎을 잘게 다지고 올리브유와 식초를 함께 섞어 동태살을 30분 정도 재운다.a 3. 동태살에 달걀물을 입혀 달궈진 프라이팬에 노릇하게 굽는다.b 4. 유자청을 물과 2:1로 섞어 졸인다.c 5. 발사믹식초를 물과 2:1로 섞어 준비한다. 6. 청피망, 홍피망, 미니새송이버섯, 양파, 당근, 호박을 마름모꼴로 썬다. 7. 달궈진 팬에 올리브유를 두르고 준비한 채소를 넣어 투명하게 굽는다.d 8. 접시에 구운 야채를 담고, 동태살을 그 위에 올리고 발사믹 소스와 유자 소스를 뿌린다.             \r","api_calorie":205},
{"recipe_rp_idx":769,"recipe_rp_name":"새우살 두부완자 샐러드와 매실 생강 소스","recipe_rp_source":"api","api_category":"반찬","api_howtocook":"굽기","api_carbohydrate":14,"api_protein":12,"api_hashtag":"","api_imgurlsmall":"http://www.foodsafetykorea.go.kr/uploadimg/cook/10_00092_2.png","api_imgurlbig":"http://www.foodsafetykorea.go.kr/uploadimg/cook/10_00092_1.png","api_recipe":"새우살 두부완자: 두부 60g(1/6모), 새우살 30g(7마리), 빵가루 12g(1큰술), 다진 빨강 파프리카 5g(1작은술), 부추 2g(1줄기), 소금 약간, 올리브유 약간/ 곁들임: 새싹채소 10g, 방울토마토 40g(4개)/ 매실생강 드레싱: 매실액 40g(2⅔큰술), 생강즙 5g(1작은술), 물 20ml(1⅓큰술)","api_ingredient":"1. 매실액에 생강즙과 물을 넣고 잘 섞어 소스를 만든다.a 2. 새싹채소와 방울토마토는 씻어서 물기를 빼고 방울토마토는 반으로 자른다. 3. 새우살은 끓는 물에 넣어 살이 하얗게 익으면 건져 물기를 뺀다. 4. 두부는 으깨서 물기를 꼭 짠다. 5. 부추는 잘게 썰고, 파프리카는 곱게 다진다. 6. 준비한 두부, 새우살, 부추, 파프리카를 빵가루와 소금을 고루 섞어 둥글납작하게 완자를 만든다.b 7. 만들어진 완자를 달궈진 프라이팬에 올리브유를 두르고 노릇하게 굽거나 180도의 오븐에 10분 정도 굽는다. 8. 접시에 완자를 담고 새싹채소와 방울토마토를 곁들이고 매실생강 드레싱을 뿌린다.c             \r","api_calorie":205},
{"recipe_rp_idx":765,"recipe_rp_name":"사과 레몬 대구 구이","recipe_rp_source":"api","api_category":"반찬","api_howtocook":"굽기","api_carbohydrate":11,"api_protein":23,"api_hashtag":"","api_imgurlsmall":"http://www.foodsafetykorea.go.kr/uploadimg/cook/10_00049_2.png","api_imgurlbig":"http://www.foodsafetykorea.go.kr/uploadimg/cook/10_00049_1.png","api_recipe":"대구구이: 대구(손질된 것) 90g(2토막), 밀가루 10g(2작은술), 식용유 10g(2작은술)/ 사과레몬 소스: 사과 50g(1/3개), 레몬즙 25g(1⅔큰술), 후추 약간/ 곁들임: 사과 10g(1/2쪽), 레몬 15g(1쪽)","api_ingredient":"1. 사과는 갈아서 거르고, 레몬은 짜서 즙을 낸다. 2. 냄비에 사과즙과 레몬즙을 넣고, 후추를 넣어 약한불에서 끓인다. 3. 물기를 뺀 대구에 만들어 놓은 사과 레몬 소스(2)를 반만 넣어 1시간 정도 재운다.a 4. 대구(3)에 밀가루를 묻힌 후 프라이팬에 식용유를 두르고 아래 윗면을 노릇하게 굽는다.b 5. 사과는 얇게 썰고, 레몬은 반달 모양으로 썰어 달궈진 팬에 식용유를 두르고 굽는다. 6. 접시에 구운 대구(4), 사과, 레몬(5)을 접시에 담고 남은 사과레몬 소스를 곁들인다.c               \r","api_calorie":252}],
"sns_recipe":[
{"recipe_rp_idx":1,"recipe_rp_name":"비건 땅콩버터라떼땅콩버터 1티스푼, 카누아메리카노 1봉, 아가베시럽 1티스푼, 매","recipe_rp_source":"twitter","sns_url":"https://twitter.com/doll_ekyung/status/1229245927702925312","sns_imgurl":null},
{"recipe_rp_idx":4,"recipe_rp_name":"헤헤 완성 초식빌런이 만든 당면떡뽀끼\n","recipe_rp_source":"twitter","sns_url":"https://twitter.com/9mingv/status/1254158001654558720","sns_imgurl":null},
{"recipe_rp_idx":5,"recipe_rp_name":"콜라비 하나 사서 반은 콜라비조림, 반은 콜라비나물했다. 무조림, 무나물이랑 거의","recipe_rp_source":"twitter","sns_url":"https://twitter.com/kwon1293/status/1218182555196772352","sns_imgurl":null}
]}
```
* fail1 : 로그인 되어 있지 않은 경우  
```{ code : 204, message : ’비회원입니다’ }```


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
7|[레시피 인덱스로 좋아요 여부 조회하기](#7-레시피-인덱스로-좋아요-여부-조회하기)|
8|[좋아요 누른 레시피 조회하기](#8-좋아요-누른-레시피-조회하기)|
9|[레시피 좋아요 누르기](#9-레시피-좋아요-누르기)|
10|[레시피 좋아요 취소하기](#10-레시피-좋아요-취소하기)|
11|[좋아요 개수가 많은 레시피 조회하기](#11-좋아요-개수가-많은-레시피-조회하기)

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

## 7. 레시피 인덱스로 좋아요 여부 조회하기
메소드 | 경로 | 설명
---- | ---- | ----
GET | /heart/index | 레시피 인덱스로 좋아요 여부 조회하기
1. request header  
```{"rp_idx":20}```
2. response  
* success 1 : 해당 레시피를 사용자가 좋아요 누른 경우  
```{"isLike":true}``` 
* success 2 : 해당 레시피를 사용자가 좋아요 누르지 않은 경우  
```{"isLike":false}```  
* fail1 : 로그인 되어 있지 않은 경우  
```{ code : 204, message : ’비회원입니다’ }```  

## 8. 좋아요 누른 레시피 조회하기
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

## 9. 레시피 좋아요 누르기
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

## 10. 레시피 좋아요 취소하기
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

## 11. 좋아요 개수가 많은 레시피 조회하기
메소드 | 경로 | 설명
---- | ---- | ----
GET | /rank | 좋아요 개수가 많은 레시피 16개(api 8개, sns 8개) 조회
1. response  
* success   
```
{"api_recipe":[
{"recipe_rp_idx":762,"recipe_rp_name":"브로콜리 컬리플라워 샐러드와 두유 요거트 소스","recipe_rp_source":"api","api_category":"반찬","api_howtocook":"끓이기","api_carbohydrate":30,"api_protein":9,"api_hashtag":"","api_imgurlsmall":"http://www.foodsafetykorea.go.kr/uploadimg/cook/10_00094_2.png","api_imgurlbig":"http://www.foodsafetykorea.go.kr/uploadimg/cook/10_00094_1.png","api_recipe":"브로콜리컬리플라워 샐러드: 브로콜리 40g(1/5송이), 컬리플라워 40g(1/3송이), 적양파 10g(2×1cm), 강낭콩 5g(1작은술), 건포도 5알, 호두 1/2알, 소금 약간/ 두유요거트 소스: 두유 50g(3⅓큰술), 플레인요거트 20g(1⅓큰술), 레몬즙 5g(1작은술), 설탕 약간","api_ingredient":"1. 두유에 플레인요거트와 레몬즙, 설탕을 넣고 잘 섞어 두유요거트 소스를 만든다.a 2. 강낭콩은 물에 불린 후 콩과 물을 1:2.5로 넣고 20~25분 정도 무르게 삶아 건진다. 3. 호두는 굵게 다진다. 4. 브로콜리와 컬리플라워는 한입 크기로 썰어 끓는 소금물에 살짝 데쳐 찬물에 헹궈 물기를 뺀다.b 5. 적양파는 얇게 채를 썬다.c 6. 접시에 데친 브로콜리와 컬리플라워, 적양파, 건포도, 호두, 강낭콩을 담고 두유요거트 소스를 곁들여 낸다.               \r","api_calorie":210},
{"recipe_rp_idx":766,"recipe_rp_name":"사과 새우 북엇국","recipe_rp_source":"api","api_category":"국&찌개","api_howtocook":"끓이기","api_carbohydrate":2,"api_protein":12,"api_hashtag":"","api_imgurlsmall":"http://www.foodsafetykorea.go.kr/uploadimg/cook/10_00033_2.png","api_imgurlbig":"http://www.foodsafetykorea.go.kr/uploadimg/cook/10_00033_1.png","api_recipe":"북엇국: 북어채 25g(15개), 새우 10g(3마리), 사과 30g(1/5개), 양파 40g(1/4개), 표고버섯 20g(2장), 물 300ml(1½컵)","api_ingredient":"1. 북어채를 잘게 손으로 찢어 찬물에 헹구어 준비한다. 2. 양파, 표고버섯, 사과는 채를 썰고 새우는 등쪽의 두세 마디에 꼬챙이를 넣어 내장을 뺀 후 헹구어 준비한다.a 3. 찬물에 북어채, 새우, 표고버섯, 양파를 넣고 20분 정도 끓인다.b 4. 사과를 넣어 북어의 씁쓸한 맛을 없앤다. 5. 그릇에 담아낸다.c                \r","api_calorie":65},
{"recipe_rp_idx":769,"recipe_rp_name":"새우살 두부완자 샐러드와 매실 생강 소스","recipe_rp_source":"api","api_category":"반찬","api_howtocook":"굽기","api_carbohydrate":14,"api_protein":12,"api_hashtag":"","api_imgurlsmall":"http://www.foodsafetykorea.go.kr/uploadimg/cook/10_00092_2.png","api_imgurlbig":"http://www.foodsafetykorea.go.kr/uploadimg/cook/10_00092_1.png","api_recipe":"새우살 두부완자: 두부 60g(1/6모), 새우살 30g(7마리), 빵가루 12g(1큰술), 다진 빨강 파프리카 5g(1작은술), 부추 2g(1줄기), 소금 약간, 올리브유 약간/ 곁들임: 새싹채소 10g, 방울토마토 40g(4개)/ 매실생강 드레싱: 매실액 40g(2⅔큰술), 생강즙 5g(1작은술), 물 20ml(1⅓큰술)","api_ingredient":"1. 매실액에 생강즙과 물을 넣고 잘 섞어 소스를 만든다.a 2. 새싹채소와 방울토마토는 씻어서 물기를 빼고 방울토마토는 반으로 자른다. 3. 새우살은 끓는 물에 넣어 살이 하얗게 익으면 건져 물기를 뺀다. 4. 두부는 으깨서 물기를 꼭 짠다. 5. 부추는 잘게 썰고, 파프리카는 곱게 다진다. 6. 준비한 두부, 새우살, 부추, 파프리카를 빵가루와 소금을 고루 섞어 둥글납작하게 완자를 만든다.b 7. 만들어진 완자를 달궈진 프라이팬에 올리브유를 두르고 노릇하게 굽거나 180도의 오븐에 10분 정도 굽는다. 8. 접시에 완자를 담고 새싹채소와 방울토마토를 곁들이고 매실생강 드레싱을 뿌린다.c             \r","api_calorie":205},
{"recipe_rp_idx":773,"recipe_rp_name":"약재 소스를 곁들인 닭가슴살롤","recipe_rp_source":"api","api_category":"반찬","api_howtocook":"굽기","api_carbohydrate":41,"api_protein":21,"api_hashtag":"가슴살","api_imgurlsmall":"http://www.foodsafetykorea.go.kr/uploadimg/cook/10_00048_2.png","api_imgurlbig":"http://www.foodsafetykorea.go.kr/uploadimg/cook/10_00048_1.png","api_recipe":"닭가슴살롤: 닭가슴살 100g, 우유 100g(1/2컵), 식용유 10g(2작은술)/ 찹쌀 50g, 참기름 5g(1작은술), 소금 약간/ 곁들임: 은행 6개/ 약재 소스: 밤 20g(2알), 대추 10g(4개), 황기 10g, 감자전분 15g(1큰술), 간장 15g(1큰술), 쌀뜨물 500ml(2½컵), 소금 약간","api_ingredient":"1. 찹쌀을 깨끗이 씻어 쌀뜨물은 따로 받아 두고 찹쌀은 물에 30분 이상 불린 다음 냄비에 넣고 물 양은 거의 보이지 않게 넣는다. 찰밥이 끓으면 약한 불로 줄여 뜸을 들여 익힌다.a 2. 은행은 팬에 볶아 껍질을 제거한다.b 3. 밤은 껍질을 벗기고 대추, 황기는 씻어 물기를 뺀다. 4. 쌀뜨물에 밤, 대추, 황기를 넣고 약재가 우러나오도록 30분 정도 약한 불에서 끓이다가 밤, 대추, 황기를 건져내고 끓인 물에 전분을 풀고 소금, 간장으로 간을 하여 소스를 만든다. 5. 닭가슴살은 누린내 제거를 위해 우유에 1~2시간 담가 놓았다가 물기를 빼고 0.5cm 정도로 얇게 저민다.c 6. 김발위에 랩을 깔고 저민 닭가슴살을 고루 펼쳐 놓는다. 7. 찰밥에 참기름과 소금으로 양념을 하여 닭가슴살 위에 고루 펴서 얹는다. 8. 건져 놓은 밤은 잘게 썰어서 찹쌀 위에 얹는다. 9. 김발의 끝과 닭가슴살을 들어 올려 김밥 말듯이 단단하게 돌돌 만 후 김발과 랩을 제거한다. 10. 달궈진 프라이팬에 기름을 두르고 닭가슴살롤을 굴리면서 노릇하게 익힌다  11. 먹기 좋은 크기로 썰어 접시에 담고 약재 소스를 얹고 은행을 곁들인다.         \r","api_calorie":285},
{"recipe_rp_idx":764,"recipe_rp_name":"비빔 메밀냉채","recipe_rp_source":"api","api_category":"일품","api_howtocook":"끓이기","api_carbohydrate":68,"api_protein":10,"api_hashtag":"메밀국수","api_imgurlsmall":"http://www.foodsafetykorea.go.kr/uploadimg/cook/10_00056_2.png","api_imgurlbig":"http://www.foodsafetykorea.go.kr/uploadimg/cook/10_00056_1.png","api_recipe":"메밀국수: 메밀국수 200g/ 곁들임: 빨강 파프리카 45g(1/3개), 주황 파프리카 45g(1/3개), 당근 20g(5×3×2cm), 오이 20g(4cm), 깻잎 4g(2장), 적양배추 15g(3×2×1cm), 비타민 15g/ 냉채소스: 겨자가루 50g(3⅓큰술), 식초 125g(2/3컵), 설탕 10g(2작은술), 저염간장 10g(2작은술), 소금 약간","api_ingredient":"1. 비타민은 깨끗이 씻어 물기를 빼고 깻잎은 씻어 가늘게 채썬다. 2. 노랑 파프리카와 주황 파프리카는씨를 빼고 5cm 길이로 채썬다. 3. 오이는 소금으로 문질러 씻은 후 5cm 길이로 돌려 깎아 채를 썰고, 적양배추와 당근도 5cm 길이로 채를 썬다.a 4. 겨자가루, 식초, 설탕, 소금, 저염간장을 섞어 냉채소스를 만들어 냉장실에 보관한다.b 5. 끓는 물에 메밀국수를 넣고 뚜껑을 닫고 끓어오르면 1/2∼1컵 정도의 찬물을 부어 거품을 가라앉히고, 다시 끓으면 같은 방법을 한 번 정도 더 되풀이한 다음 찬물로 맑게 헹구고 체에 건져서 물기를 제거한다. 6. 그릇에 메밀국수를 담고 준비한 채소들을 얹은 다음 차게 해 둔 냉채소스를 곁들인다.c               \r","api_calorie":355},
{"recipe_rp_idx":779,"recipe_rp_name":"취나물 비빔밥 & 청국장 쌈장","recipe_rp_source":"api","api_category":"밥","api_howtocook":"끓이기","api_carbohydrate":73,"api_protein":10,"api_hashtag":"다짐육","api_imgurlsmall":"http://www.foodsafetykorea.go.kr/uploadimg/cook/10_00012_2.png","api_imgurlbig":"http://www.foodsafetykorea.go.kr/uploadimg/cook/10_00012_1.png","api_recipe":"취나물밥밥 210g(1공기), 다진 쇠고기 20g(1⅓큰술), 취나물 20g(8줄기), 다진 양파 5g(1작은술), 다진마늘 5g(1작은술), 간장 약간, 매실즙 3g(2/3작은술), 참기름 2g(1/3작은술), 참깨 5g(1작은술), 소금 약간, 청국장쌈장: 청국장 20g(1⅓큰술), 된장 2g(1/3작은술), 콩가루 5g(1작은술), 멸치가루 2g(1/3작은술), 쌀뜨물 30g(2큰술), 다진 양파 7g(1/2큰술), 다진 호박 7g(1/2큰술), 다진 당근 7g(1/2큰술), 다진 표고버섯 7g(1/2큰술), 다진 호두 5g(1작은술), 참기름 2g(1/3작은술)","api_ingredient":"1. 끓는 소금물에 취나물을 데쳐 찬물에 헹구어 물기를 짜고 1.5cm 정도로 썰어 참기름과 참깨에 무친다.a 2. 쇠고기를 곱게 다지고 다진 양파와 마늘, 간장, 매실즙을 넣고 양념하여 달궈진 프라이팬에 볶는다. 3. 준비된 밥에 (1)과 (2)를 넣고 잘 섞는다. 4. 다진 표고버섯, 양파, 호박, 당근, 호두를 달군 프라이팬에 참기름을 넣고 모두 볶는다.b 5. 청국장, 된장을 쌀뜨물에 잘 풀고, 콩가루, 멸치가루와 볶아 놓은 재료(4)를 넣고 한소끔 끓인다. 6. 취나물밥과 청국장 쌈장을 같이 곁들인다.c               \r","api_calorie":415},
{"recipe_rp_idx":766,"recipe_rp_name":"사과 새우 북엇국","recipe_rp_source":"api","api_category":"국&찌개","api_howtocook":"끓이기","api_carbohydrate":2,"api_protein":12,"api_hashtag":"","api_imgurlsmall":"http://www.foodsafetykorea.go.kr/uploadimg/cook/10_00033_2.png","api_imgurlbig":"http://www.foodsafetykorea.go.kr/uploadimg/cook/10_00033_1.png","api_recipe":"북엇국: 북어채 25g(15개), 새우 10g(3마리), 사과 30g(1/5개), 양파 40g(1/4개), 표고버섯 20g(2장), 물 300ml(1½컵)","api_ingredient":"1. 북어채를 잘게 손으로 찢어 찬물에 헹구어 준비한다. 2. 양파, 표고버섯, 사과는 채를 썰고 새우는 등쪽의 두세 마디에 꼬챙이를 넣어 내장을 뺀 후 헹구어 준비한다.a 3. 찬물에 북어채, 새우, 표고버섯, 양파를 넣고 20분 정도 끓인다.b 4. 사과를 넣어 북어의 씁쓸한 맛을 없앤다. 5. 그릇에 담아낸다.c                \r","api_calorie":65},
{"recipe_rp_idx":781,"recipe_rp_name":"표고버섯 청경채국","recipe_rp_source":"api","api_category":"국&찌개","api_howtocook":"끓이기","api_carbohydrate":7,"api_protein":2,"api_hashtag":"","api_imgurlsmall":"http://www.foodsafetykorea.go.kr/uploadimg/cook/10_00038_2.png","api_imgurlbig":"http://www.foodsafetykorea.go.kr/uploadimg/cook/10_00038_1.png","api_recipe":"멸치육수: 국물용 멸치 5g(3마리), 다시마 1장(5×1cm), 양파 10g(2×1cm), 표고버섯 기둥, 국간장 5g(1작은술), 물 300ml(1½컵), 채소준비: 청경채 20g(1개), 표고버섯 20g(2장), 다진 마늘 2g(1/3작은술)","api_ingredient":"1. 찬물에 표고버섯의 기둥을 떼어 넣고 머리와 내장을 제거한 멸치, 다시마, 양파를 넣어 약한 불에서 끓이다가 중간 불에서 10분 정도끓인다.a 2. 육수의 표고버섯 기둥, 멸치, 다시마, 양파를 건진다.b 3. 청경채는 4cm 크기로 썰고, 표고버섯은 편으로 썬다. 4. 끓는 육수에 준비한 표고버섯과청경채(3)를 넣고 국간장으로 간을 한 후 마늘을 넣어 한소끔 끓인다.c                 \r","api_calorie":45}],
"sns_recipe":[
{"recipe_rp_idx":1,"recipe_rp_name":"비건 땅콩버터라떼땅콩버터 1티스푼, 카누아메리카노 1봉, 아가베시럽 1티스푼, 매","recipe_rp_source":"twitter","sns_url":"https://twitter.com/doll_ekyung/status/1229245927702925312","sns_imgurl":null},
{"recipe_rp_idx":4,"recipe_rp_name":"헤헤 완성 초식빌런이 만든 당면떡뽀끼\n","recipe_rp_source":"twitter","sns_url":"https://twitter.com/9mingv/status/1254158001654558720","sns_imgurl":null},
{"recipe_rp_idx":5,"recipe_rp_name":"콜라비 하나 사서 반은 콜라비조림, 반은 콜라비나물했다. 무조림, 무나물이랑 거의","recipe_rp_source":"twitter","sns_url":"https://twitter.com/kwon1293/status/1218182555196772352","sns_imgurl":null},
{"recipe_rp_idx":318,"recipe_rp_name":"입 맛 없을 땐~ 만들어둔 반찬에 뚝딱 한 상~","recipe_rp_source":"instagram","sns_url":"https://www.instagram.com/p/CHMij_BHi1D/","sns_imgurl":"https://instagram.ficn1-1.fna.fbcdn.net/v/t51.2885-15/sh0.08/e35/s640x640/123550632_1033754570433309_1586696753615657127_n.jpg?_nc_ht=instagram.ficn1-1.fna.fbcdn.net&_nc_cat=109&_nc_ohc=deaAeoEDyngAX_njd3r&_nc_tp=24&oh=71765e86348d97ee760decd379862f22&oe=5FCE62EE"},
{"recipe_rp_idx":702,"recipe_rp_name":"'[비건채식] 잡채'","recipe_rp_source":"10000recipe","sns_url":"'https://www.10000recipe.com/recipe/6865656'","sns_imgurl":"'https://recipe1.ezmember.co.kr/cache/recipe/2017/02/21/d0025de2643cdf131d92e06de0d28b621.jpg'"},
{"recipe_rp_idx":138,"recipe_rp_name":"Vegan homemade cream cheese (Onion & Dill and","recipe_rp_source":"instagram","sns_url":"https://www.instagram.com/p/CHM9lyjHCBe/","sns_imgurl":"https://instagram.ficn1-1.fna.fbcdn.net/v/t51.2885-15/sh0.08/e35/c127.0.796.796a/s640x640/123775742_178342500588108_7801723693017061367_n.jpg?_nc_ht=instagram.ficn1-1.fna.fbcdn.net&_nc_cat=100&_nc_ohc=BrWnavZS-6kAX9sebxV&_nc_tp=24&oh=ec592e837206e37fba548ed163fc724b&oe=5FCED7CD"},
{"recipe_rp_idx":463,"recipe_rp_name":"#비건레시피\n어제 올라간 #감자옹심이 레시피 보셨나요?\n지난번 옹심이 만드는 과정","recipe_rp_source":"instagram","sns_url":"https://www.instagram.com/p/CFmd1nTnuol/","sns_imgurl":"https://instagram.ficn1-1.fna.fbcdn.net/v/t51.2885-15/sh0.08/e35/c138.0.1163.1163a/s640x640/120134039_351628135882621_3387452832898443733_n.jpg?_nc_ht=instagram.ficn1-1.fna.fbcdn.net&_nc_cat=101&_nc_ohc=MUrP5C8CEksAX_Luyr4&_nc_tp=24&oh=3b6a6daeba129e455c1db5cab41ae463&oe=5FCC12AA"},
{"recipe_rp_idx":625,"recipe_rp_name":"'초간단♡호박죽♡단호박두유죽♡채식주의@단호박두유타락죽~'","recipe_rp_source":"10000recipe","sns_url":"'https://www.10000recipe.com/recipe/6931502'","sns_imgurl":"'https://recipe1.ezmember.co.kr/cache/recipe/2020/04/25/9062c2c0306c3a584e5da9986d04832f1.jpg'"}]}
```
* fail1 : 로그인 되어 있지 않은 경우  
```{ code : 204, message : ’비회원입니다’ }```


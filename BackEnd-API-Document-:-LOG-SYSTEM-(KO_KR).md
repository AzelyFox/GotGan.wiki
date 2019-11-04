# BackEnd API Document : LOG SYSTEM (KO\_KR)

작성자 : [LimeCake](https://github.com/LIMECAKE)  

# 기본 개요

모든 REQUEST는 POST 방식을 전제로 한다.  
개발 단계에서는 GET 방식으로 테스트를 위한 접근도 가능하다.  
모든 RESULT는 JSONObject 로 반환된다.  
만일 JSONObject로 파싱 시 exception catch 될 경우 서버 에러로 간주한다.  
string 인코딩은 UTF-8 을 기본으로 한다.  

## 개발 단계 테스트용 API 주소

[https://api.devx.kr/GotGan/v1/{API명}](https://api.devx.kr/GotGan/v1/test.php)

---
# log\_add.php

로그 명시적 추가 API  

## 사용처

관리자가 로그를 직접 추가할 경우  

## REQUEST

```session (string) [필수 인자]```  
세션 유저 등급이 관리자 이상이어야 명시적 로그 추가가 가능하다.  

```log_product (int) [선택 인자]```  
추가할 로그와 관련된 product index.  
없을 경우 -1로 입력된다.  

```log_user (int) [선택 인자]```  
추가할 로그와 관련된 user index.  
작업을 수행하는 사람의 user_index 값이 적합하다.  

```log_type (int) [필수 인자]```  
추가할 로그의 타입 index.  
```log_type.php``` 에서 참조한 ```log_type_index``` 값이다.  

```log_text (string) [선택 인자]```  
추가할 로그의 optional text.  

## RESULT : JSON OBJECT

```result (int) [반환 보장]```  
처리 결과 코드를 의미한다.  
0 : 성공  
-1 : REQEUST 인자 에러  
-2 : 서버 동작 에러  
-3 : 유저 권한 없음  
-4 : 로그 추가 실패  

```error (string) [반환 보장]```  
```result```가 0 이 아니면 해당 원인을 알려준다.  

```log_index (int) [성공 시 반환 보장]```  
추가된 로그의 인덱스를 의미한다.  

## 유의사항

관리자가 직접 로그를 추가할 때 쓰이는 API로서, 일반 상황에서는 쓰이지 않아야 된다.  

---
# log\_remove.php

로그 삭제 API  

## 사용처

관리자가 특정 로그를 삭제하고자 할 때  

## REQUEST

```session (string) [필수 인자]```  
세션 유저 등급이 관리자 이상이어야 로그 삭제가 가능하다.  

```log_index (int) [필수 인자]```  
삭제할 로그의 인덱스.  

## RESULT : JSON OBJECT

```result (int) [반환 보장]```  
처리 결과 코드를 의미한다.  
0 : 성공  
-1 : REQEUST 인자 에러  
-2 : 서버 동작 에러  
-3 : 유저 권한 없음  
-4 : 로그 삭제 실패  

```error (string) [반환 보장]```  
```result```가 0 이 아니면 해당 원인을 알려준다.  

## 유의사항

관리자가 직접 로그를 삭제할 때 쓰이는 API로서, 일반 상황에서는 쓰이지 않아야 된다.  

---
# log\_list.php

로그 목록 API  

## 사용처

관리자가 모든 시스템 로그를 확인하고자 할 때  
특정 물품에 대한 로그를 출력하고자 할 때  
특정 유저에 대한 로그를 출력하고자 할 때  

## REQUEST

```session (string) [필수 인자]```  
세션 유저 등급이 일반 사용자일 경우, 다른 유저에 대한 로그 요청은 불가하다.  

```log_index (int) [선택 인자]```  
검색할 로그를 해당 인덱스로 필터링한다.  

```log_product (int) [선택 인자]```  
검색할 로그를 해당 물품 번호로 필터링한다.  

```log_user (int) [선택 인자]```  
검색할 로그를 해당 유저 번호로 필터링한다.  
단, 세션 유저 등급이 일반 사용자일 경우 타인에 대한 필터링은 불가능하다.  

```log_type (int) [선택 인자]```  
검색할 로그를 해당 타입으로 필터링한다.  

## RESULT : JSON OBJECT

```result (int) [반환 보장]```  
처리 결과 코드를 의미한다.  
0 : 성공  
-1 : REQEUST 인자 에러  
-2 : 서버 동작 에러  
-3 : 유저 권한 없음  
-4 : 로그 검색 실패  

```error (string) [반환 보장]```  
```result```가 0 이 아니면 해당 원인을 알려준다.  

```logs (JSONArray) [성공 시 반환 보장]```  
필터링되어 검색된 로그 목록을 의미한다.  
아래 상세 설명 참고.  

```types (JSONArray) [성공 시 반환 보장]```  
로그 타입 목록을 의미한다.  
아래 상세 설명 참고.  

### logs : JSON Array

```logs``` 는 이하 값들로 이루어진 JSONObject 의 Array 이다.  

```log_index (int) [반환 보장]```  
해당 로그의 인덱스를 의미한다.  

```log_product_index (int) [반환 보장]```  
해당 로그의 관련 물품 번호를 의미한다.  
만일 관련 물품 번호가 없을 경우 -1이다.  

```log_product_name (string) [조건부 반환 보장]```  
```log_product_index``` 가 -1이 아닐 경우 반환된다.  
해당 로그의 관련 물품 이름을 의미한다.  
단, 해당 물품의 이름이 없을 시 빈 값이다.  

```log_user_index (int) [반환 보장]```  
해당 로그의 관련 유저 번호를 의미한다.  
만일 관련 유저 번호가 없을 경우 -1이다.  

```log_user_name (string) [조건부 반환 보장]```  
```log_user_index``` 가 -1이 아닐 경우 반환된다.  
해당 로그의 관련 유저 이름을 의미한다.  

```log_user_id (string) [조건부 반환 보장]```  
```log_user_index``` 가 -1이 아닐 경우 반환된다.  
해당 로그의 관련 유저 ID를 의미한다.  

```log_type (int) [반환 보장]```  
해당 로그의 타입을 의미한다.  

```log_text (string) [NULL 가능성 있음]```  
해당 로그의 추가 텍스트를 의미한다.  

```log_time (string) [반환 보장]```  
해당 로그가 생성된 시각을 의미한다.  
yyyy-MM-dd HH:mm:ss 이다.  

### types : JSON Array

```types``` 는 이하 값들로 이루어진 JSONObject 의 Array 이다.  

```type_index (int) [반환 보장]```  
타입 인덱스를 의미한다.  

```type_name (string) [반환 보장]```  
타입 이름을 의미한다.  

```type_level (int) [반환 보장]```  
타입 레벨을 의미한다.  
0 : 일반 로그  
1 : 중요 로그  
2 : 핵심 로그  

## 유의사항

전체 로그를 요청하는 경우 부하가 매우 큰 편이다.  
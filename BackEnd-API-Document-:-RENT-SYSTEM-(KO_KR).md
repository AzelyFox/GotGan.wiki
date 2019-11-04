# BackEnd API Document : RENT SYSTEM (KO\_KR)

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
# rent\_add.php

대여 추가 API  

## 사용처

사용자가 물품 대여 신청  
사용자가 바코드로 물품 대여 신청  
관리자가 명시적으로 물품 대여 추가  


## REQUEST

```session (string) [필수 인자]```  
세션 인증이 필요하다.  

```product_barcode (int) [선택 인자]```  
대여할 물품의 바코드 번호를 의미한다.  
이 값이 있는 경우 ```rent_product``` 는 선택 인자가 된다.  

```rent_product (int) [준 필수 인자]```  
대여할 물품의 인덱스 번호를 의미한다.  
이 값이 있는 경우 ```product_barcode``` 보다 우선시된다.  
이 값과 ```product_barcode``` 값 둘 다 없는 경우 에러가 반환된다.  

```rent_user (int) [선택 인자]```  
대여하는 유저의 인덱스를 의미한다.  
관리자 이상 등급만 타인을 rent_user로 설정이 가능하다.  
값이 없을 경우 세션에서 로그인 정보를 기반으로 사용자를 가져온다.  

```rent_time_start (string) [필수 인자]```  
대여할 시작 일자를 의미한다.  
```yyyy-MM-dd HH:mm:ss``` 형식으로 전달이 필요하다.  

## RESULT : JSON OBJECT

```result (int) [반환 보장]```  
처리 결과 코드를 의미한다.  
0 : 성공  
-1 : REQEUST 인자 에러  
-2 : 서버 동작 에러  
-3 : 대여 권한 없음  
-4 : 대여 신청 실패  

```error (string) [반환 보장]```  
```result```가 0 이 아니면 해당 원인을 알려준다.  

```rent_index (int) [성공 시 반환 보장]```  
추가된 대여 인덱스를 반환한다.  

## 유의사항

만일 대여할 물품이 일반 상태가 아니거나, 이미 대여중이거나, 대여 불가능한 그룹이면 -3 오류가 반환된다.  

---
# rent\_allow.php

대여 허가 API  

## 사용처

관리자가 대여 신청을 허가  

## REQUEST

```session (string) [필수 인자]```  
세션 유저의 등급이 관리자 이상이어야 대여 허가가 가능하다.  

```product_barcode (int) [선택 인자]```  
대여 허가할 물품의 바코드 번호를 의미한다.  
이 값이 있는 경우 ```rent_index``` 는 선택 인자가 된다.  

```rent_index (int) [준 필수 인자]```  
대여 허가할 대여 인덱스 번호를 의미한다.  
이 값과 ```product_barcode```가 둘 다 없는 경우 에러가 반환된다.  

## RESULT : JSON OBJECT

```result (int) [반환 보장]```  
처리 결과 코드를 의미한다.  
0 : 성공  
-1 : REQEUST 인자 에러  
-2 : 서버 동작 에러  
-3 : 허가 권한 없음  
-4 : 대여 허가 실패  

```error (string) [반환 보장]```  
```result```가 0 이 아니면 해당 원인을 알려준다.  

## 유의사항

```product_barcode```값과 ```rent_index``` 중 한 가지만 사용할 것이 권장된다.  

---
#rent\_delete.php

대여 삭제 API  

## 사용처

사용자가 대여 신청을 삭제  
관리자가 대여 기록을 삭제  

## REQUEST

```session (string) [필수 인자]```  
세션 유저의 등급이 일반 사용자면 자신의 대여 신청 기록만 삭제가 가능하다.  

```rent_index (int) [필수 인자]```  
삭제할 대여 인덱스 번호를 의미한다.  

## RESULT : JSON OBJECT

```result (int) [반환 보장]```  
처리 결과 코드를 의미한다.  
0 : 성공  
-1 : REQEUST 인자 에러  
-2 : 서버 동작 에러  
-3 : 삭제 권한 없음  
-4 : 대여 삭제 실패  

```error (string) [반환 보장]```  
```result```가 0 이 아니면 해당 원인을 알려준다.  

## 유의사항

일반 사용자가 대여 신청 상태가 아니거나 타인의 대여 기록을 삭제하고자 하면 -3 에러가 반환된다.  

---
# rent\_return.php

대여 반납 API  

## 사용처

관리자가 대여 반납 처리  

## REQUEST

```session (string) [필수 인자]```  
세션 유저의 등급이 관리자 이상이어야 반납 처리가 가능하다.  

```product_barcode (int) [선택 인자]```  
반납 처리할 물품의 바코드 번호를 의미한다.  
이 값이 있는 경우 ```rent_index``` 는 선택 인자가 된다.  

```rent_index (int) [준 필수 인자]```  
반납 처리할 대여 인덱스 번호를 의미한다.  
이 값과 ```product_barcode```가 둘 다 없는 경우 에러가 반환된다.  

## RESULT : JSON OBJECT

```result (int) [반환 보장]```  
처리 결과 코드를 의미한다.  
0 : 성공  
-1 : REQEUST 인자 에러  
-2 : 서버 동작 에러  
-3 : 반납 권한 없음  
-4 : 대여 반납 실패  

```error (string) [반환 보장]```  
```result```가 0 이 아니면 해당 원인을 알려준다.  

## 유의사항

```product_barcode```값과 ```rent_index``` 중 한 가지만 사용할 것이 권장된다.  

---
# rent\_list.php

대여 현황 API  

## 사용처

사용자가 대여 현황을 검색  
관리자가 대여 현황을 검색  

## REQUEST

```session (string) [필수 인자]```  
세션 인증이 필요하다.  

```rent_index (int) [선택 인자]```  
해당 인덱스의 항목을 검색한다.  

```rent_user (int) [선택 인자]```  
해당 유저 인덱스로 대여된 목록을 검색한다.  

```rent_product (int) [선택 인자]```  
해당 물품 인덱스를 대여한 목록을 검색한다.  

```product_barcode (int) [선택 인자]```  
해당 바코드의 물품을 대여한 목록을 검색한다.  

```rent_status (int) [선택 인자]```  
해당 상태의 대여 목록을 검색한다.  
0 : 완료됨  
1 : 대여 신청됨  
2 : 대여중  

```rent_delayed (int) [선택 인자]```  
1일 경우 반납 기한이 지난 목록만 검색한다.  

## RESULT : JSON OBJECT

```result (int) [반환 보장]```  
처리 결과 코드를 의미한다.  
0 : 성공  
-1 : REQEUST 인자 에러  
-2 : 서버 동작 에러  
-3 : 검색 권한 없음  
-4 : 대여 검색 실패  

```error (string) [반환 보장]```  
```result```가 0 이 아니면 해당 원인을 알려준다.  

```rents (JSONArray) [성공 시 반환 보장]```  
검색된 대여 목록을 의미한다.  
아래 상세 설명 참고.  

### rents : JSON Array

```rents```는 아래 값들로 이루어진 JSONObject 의 Array 이다.  

```rent_index (int) [반환 보장]```  
대여 인덱스를 의미한다.  

```rent_user_index (int) [반환 보장]```  
대여한 유저의 인덱스를 의미한다.  

```rent_user_name (string) [반환 보장]```  
대여한 유저의 이름을 의미한다.  

```rent_user_id (string) [반환 보장]```  
대여한 유저의 아이디를 의미한다.  

```rent_product_index (int) [반환 보장]```  
대여한 물품의 인덱스를 의미한다.  

```rent_product_group_index (int) [반환 보장]```  
대여한 물품의 물품 그룹 인덱스를 의미한다.  

```rent_product_group_name (string) [반환 보장]```  
대여한 물품의 물품 그룹명을 의미한다.  

```rent_product_name (string) [반환 보장]```  
대여한 물품의 개별 이름을 의미한다.  

```rent_product_barcode (int) [NULL 가능성 있음]```  
대여한 물품의 바코드 번호를 의미한다.  

```rent_status (int) [반환 보장]```  
대여 상태를 의미한다.  
0 : 완료됨  
1 : 대여 신청됨  
2 : 대여중  

```rent_time_start (string) [반환 보장]```  
대여 시작 일자를 의미한다.  
대여 신청 상태일 경우, 대여를 신청한 시각이다.  
대여중인 상태일 경우, 관리자가 대여를 허가한 시각이다.  
```yyyy-MM-dd HH:mm:ss```형식이다.  

```rent_time_end (string) [NULL 가능성 있음]```  
대여 만료 일자를 의미한다.  
```yyyy-MM-dd HH:mm:ss```형식이다.  

```rent_time_return (string) [NULL 가능성 있음]```  
대여 반납 일자를 의미한다.  
```yyyy-MM-dd HH:mm:ss```형식이다.  

## 유의사항

```rent_time_start```는 대여 신청 상태일 경우 신청 시각을 의미하며, 이후에는 대여 허가 시각을 의미한다.  


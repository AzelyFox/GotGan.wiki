# BackEnd API Document : BASE SYSTEM (KO\_KR)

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
# test.php

서버 연결 테스트 지원 API  

## 사용처

개발 초기 단계 서버와의 API 통신 테스트  

## REQUEST

```value (자료형 제한 없음) [선택 인자]```  

## RESULT : NOT JSON OBJECT

테스트 API 의 경우 반환은 둘 중 한 가지로 이루어진다.  

```VALUE IS {value} (string) [value 값 받았을 시 반환]```  
REQUEST 로 보낸 ```value``` 값을 해당 형식으로 반환한다.  

```NO VALUE! (string) [value 값 미존재시 반환]```  
REQUEST 로 ```value``` 값을 받지 못하였을 시 반환한다.  

## 유의사항

반환되는 RESULT가 JSONObject가 아닌 Plain Text이다.  

---
# history\_list.php

역대 통계 API  

## 사용처

관리자가 최근 7일간 시스템 통계 확인  

## REQUEST

```session (string) [필수 인자]```  
세션 유저 등급이 관리자 이상이어야 통계 요청이 가능하다.  

## RESULT : JSON OBJECT

```result (int) [반환 보장]```  
처리 결과 코드를 의미한다.  
0 : 성공  
-1 : REQEUST 인자 에러  
-2 : 서버 동작 에러  
-3 : 유저 권한 없음  
-4 : 통계 검색 실패  

```error (string) [반환 보장]```  
```result```가 0 이 아니면 해당 원인을 알려준다.  

```histories (JSONArray) [성공 시 반환 보장]```  
역대 30일간의 통계를 의미한다.  
아래 자세한 설명 참고.  

### histories : JSON Array

```histories``` 는 아래 값들로 이루어진 JSONObject 의 Array 이다.  

```history_index (int) [반환 보장]```  
통계의 인덱스를 의미한다.  

```history_time (string) [반환 보장]```  
통계 시점의 날짜를 의미한다.  
형식은 ```yyyy-MM-dd HH:mm:ss```이다.  
시각은 00:00:00으로 고정된다.  

```history_user_total (int) [반환 보장]```  
통계 시점의 총 유저 수를 의미한다.  

```history_product_total (int) [반환 보장]```  
통계 시점의 총 물품 수를 의미한다.  

```history_product_available (int) [반환 보장]```  
통계 시점에 사용 가능한 물품 수를 의미한다.  

```history_product_rent (int) [반환 보장]```  
통계 시점에 대여 중인 물품 수를 의미한다.  

```history_rent_total (int) [반환 보장]```  
통계 시점의 총 역대 대여 수를 의미한다.  

## 유의사항

통계는 하루 기준으로 자동으로 시스템에서 갱신된다.  
기본적으로 최근 30일간의 통계를 제공한다.  

---
# system\_switch.php

시스템 스위치 API  

## 사용처

최고 관리자가 시스템 기능을 키고 끌 때  

## REQUEST

```session (string) [필수 인자]```  
세션 유저 등급이 최고 관리자 이상이어야 시스템 스위치 조작이 가능하다.  

```system_on (int) [선택 인자]```  
시스템의 마스터 스위치이며, 0 : 꺼짐 / 1 : 켜짐 이다.  

```system_login (int) [선택 인자]```  
시스템의 로그인 기능 스위치이며, 0 : 꺼짐 / 1 : 켜짐 이다.  

```system_rent (int) [선택 인자]```  
시스템의 반출입 기능 스위치이며, 0 : 꺼짐 / 1 : 켜짐 이다.  

```system_message (int) [선택 인자]```  
시스템의 알림 전송 기능 스위치이며, 0 : 꺼짐 / 1 : 켜짐 이다.  

## RESULT : JSON OBJECT

```result (int) [반환 보장]```  
처리 결과 코드를 의미한다.  
0 : 성공  
-1 : REQEUST 인자 에러  
-2 : 서버 동작 에러  
-3 : 유저 권한 없음  
-4 : 스위치 변경 실패  

```error (string) [반환 보장]```  
```result```가 0 이 아니면 해당 원인을 알려준다.  

```system_on (int) [선택 인자]```  
시스템의 마스터 스위치이며, 0 : 꺼짐 / 1 : 켜짐 이다.  

```system_login (int) [선택 인자]```  
시스템의 로그인 기능 스위치이며, 0 : 꺼짐 / 1 : 켜짐 이다.  

```system_rent (int) [선택 인자]```  
시스템의 반출입 기능 스위치이며, 0 : 꺼짐 / 1 : 켜짐 이다.  

```system_message (int) [선택 인자]```  
시스템의 알림 전송 기능 스위치이며, 0 : 꺼짐 / 1 : 켜짐 이다.  

## 유의사항

마스터나 로그인 기능을 꺼짐 설정할 경우 최고 관리자만 로그인이 가능하다.  

---
# system\_sendmail.php

메일 전송 API  

## 사용처

관리자가 모든 유저에게 일괄 메일 발송  
관리자가 특정 유저에게 메일 발송  

## REQUEST

```session (string) [필수 인자]```  
세션 유저 등급이 관리자 이상이어야 메일 전송이 가능하다.  

```user_index (int) [선택 인자]```  
이 값이 있을 경우 해당 유저에게만 메일을 전송한다.  

```message (string) [필수 인자]```  
전송할 이메일의 내용을 의미한다.  

## RESULT : JSON OBJECT

```result (int) [반환 보장]```  
처리 결과 코드를 의미한다.  
0 : 성공  
-1 : REQEUST 인자 에러  
-2 : 서버 동작 에러  
-3 : 유저 권한 없음  
-4 : 메일 발송 실패  

```error (string) [반환 보장]```  
```result```가 0 이 아니면 해당 원인을 알려준다.  

## 유의사항

없음.  

---
# system\_sendfcm.php

FCM 전송 API  

## 사용처

관리자가 모든 유저에게 일괄 FCM 발송  
관리자가 특정 유저에게 FCM 발송  

## REQUEST

```session (string) [필수 인자]```  
세션 유저 등급이 관리자 이상이어야 FCM 전송이 가능하다.  

```user_index (int) [선택 인자]```  
이 값이 있을 경우 해당 유저에게만 FCM을 전송한다.  

```message (string) [필수 인자]```  
전송할 FCM의 내용을 의미한다.  

## RESULT : JSON OBJECT

```result (int) [반환 보장]```  
처리 결과 코드를 의미한다.  
0 : 성공  
-1 : REQEUST 인자 에러  
-2 : 서버 동작 에러  
-3 : 유저 권한 없음  
-4 : FCM 발송 실패  

```error (string) [반환 보장]```  
```result```가 0 이 아니면 해당 원인을 알려준다.  

## 유의사항

없음.  
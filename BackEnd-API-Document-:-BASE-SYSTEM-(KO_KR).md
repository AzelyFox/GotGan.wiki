# BackEnd API Document : BASE SYSTEM (KO\_KR)

작성자 : [LimeCake](https://github.com/LIMECAKE)  

# 기본 개요

모든 REQUEST는 POST 방식을 전제로 한다.  
개발 단계에서는 GET 방식으로 테스트를 위한 접근도 가능하다.  
모든 RESULT는 JSONObject 로 반환된다.  
만일 JSONObject로 파싱 시 exception catch 될 경우 서버 에러로 간주한다.  
string 인코딩은 UTF-8 을 기본으로 한다.  

## 개발 단계 테스트용 API 주소

[https://devx.kr/Apps/GotGan/{API명}](https://devx.kr/Apps/GotGan/test.php)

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

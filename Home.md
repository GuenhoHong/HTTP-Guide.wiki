# 4. 커넥션관리

### 4.1 TCP 커넥션
* 전 세계 모든 HTTP 통신은, 컴퓨터와 네트워크 장비에서 널리 쓰이는 네트워크 프로토콜 집합인 TCP/IP를 통해 이루어진다
* TCP/IP 커넥션이 맺어지면 -> 메세지들의 손실, 손상이 없음을 보장한다

> http://www.joes-hardware.com:80/power-tools.html

프로토콜 / 호스트 명/ 포트번호 / 리소스 위치

위 호스트 명은 -> 차후에 IP 주소로 변환된다.

* TCP/IP 커넥션 순서

(1) 브라우저가 > www.joes-hardware.com 이라는 호스트명을 추출한다

(2) 브라우저가 이 호스트명에 대한 IP 주소를 찾는다

(3) 브라우저가 포트번호(80)을 얻는다

(4) 브라우저가 호스트 명이 IP주소로 변환된(202.43.78.3)의 80포트로  TCP 커넥션을 생성한다

(5) 브라우저가 서버로 HTTP GET 요청 메세지를 보낸다

(6) 브라우저가 서버에서 온 HTTP 응답 메세지를 읽는다

(7) 브라우저가 커넥션을 끊는다.

![](https://img1.daumcdn.net/thumb/R800x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2FbDT28j%2FbtqxAd7fkDT%2FHDE38N270DpYtlZDFZXrAK%2Fimg.png)

* 4.1.1~ 4.1.2 신뢰할수 있는 데이터 전송통로인 TCP , TCP 스트림

TCP는 IP패킷(IP 데이터그램) 이라고 불리는 작은 조각을 통해 데이터를 전송한다.

HTTP는 IP,TCP,HTTP로 구성된 프로토콜 스택의 최상위 계층이다.

HTTP에 보안기능을 더한 HTTPS는 TLS,SSL 이라고도 불리며 HTTP와 TCP사이에 있는 암호화 계층이다.


* HTTP와 HTTPS의 네트워크 프로토콜 스택

* HTTP(애플리 케이션 계층) / TCP (전송계층) / IP(네트워크 계층) / Network Interfaces(데이터 링크 계층) -> HTTP

* HTTP(애플리 케이션 계층) / TLS or SSL(보안 계층) / TCP (전송계층) / IP(네트워크 계층) / Network Interfaces(데이터 링크 계층) -> HTTPS

TCP는 세그먼트 단위로 IP패킷으로 불리는 봉투에 담아 인터넷을 통해 데이터를 전달한다

*4.1.3 TCP 커넥션 유지하기

PC는 여러개의 TCP 커넥션을 항상 가지고 있음 -> TCP 는 포트번호를 통해 여러개의 커넥션을 유지한다

ex) IP 주소 -> '회사 번호' , 포트번호 -> '회사 내선 번호'

### 4.3 HTTP 커넥션 관리

* HTTP는 클라이언트와 서버 사이에 프락시 서버, 캐시 서버 등과 같은 중개 서버가 놓이는것을 허락한다

* 현재 맺고 있는 Connection 에 대한 정보 -> HTTP connection 헤더 필드

* Connection 헤더

커넥션 토큰이 HTTP 헤더 필드명을 가지고 있으면 ? -> 현재 커넥션 만을 위한 정보 -> 다음 커넥션에 전달하면 안됨

따라서, Connection 헤더에 있는 모든 헤더 필드는 메세지를 다른 곳으로 전달하는 시점에 삭제되어야 한다.

### 4.3.2 순차적인 트랜잭션 처리에 의한 지연

* 트랜잭션 처리의 예시

![](https://t1.daumcdn.net/cfile/tistory/261E7B3958DCB74725)

* 커넥션 관리가 제대로 이루어 지지않으면 TCP 성능이 매우 안좋아 진다.

* 









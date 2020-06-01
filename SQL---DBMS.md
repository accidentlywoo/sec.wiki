## Oracle
Oracle EX 사용 : 연습용, 세션이 20개정도로만 제공된다ㅣ.

윈도우 -> 서비스 -> OracleServiceXE / OracleXETNSListener 확인

- OracleServiceXE : 오라클 구동
- OracleXETNSListener : 오라클과 네트워크 기능연동

### 오라클은 계정마다 스키마가 한개다
***스키마*** : 여기서 스키마는 물리적 스키마

MySQL이나 다른 DBMS는 계정별로 여러개의 스키마를 가질 수 있다.

- 스키마 : 객체들의 집합
- 객체의 종류 : 테이블, 뷰, 인덱스, 시퀀스, 시노님,...


***

## 오라클 시작하기
최초 관리자 계정 system

1. 계정을 추가적으로 만든다.
-  바로 접속을 시도하면 lock 상태이다.

2. system 계정으로 다시 접속해서 기본적으로 오라클(XE)에서 제공하는 교육용 계정 'hr/hr'을 사용하기 위한 명령어를 추가한다.

`alter user hr identified by hr;`

### 교육용 계정 hr 들어가보기
`SELECT * FROM TAB;`

- 기본적으로 등록된 테이블들을 확인해본다. 

오라클의 명령어는 대소문자 구분하지 않는다. 

`DESC employees;`

컬럼의 갯수 : Degree(차수) : 컬럼들은 중복된 자료를 갖고있으면 안된다.

(중복된 요소를 갖으면 안된다. : 원자성을 갖는다.)
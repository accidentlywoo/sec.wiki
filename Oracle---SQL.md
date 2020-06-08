## [DML] 계정 만들기
```
sqlplus
```
system 계정 접속

계정 정보확인
```
show user
```
성공 실행결과
```
USER is "SYSTEM"
```

test 계정 만들기
```
CREATE USER test IDENTIFIED BY test;
```
성공 실행결과
```
User created.
```

생성된 'test'계정에 접속 시도
```
conn test/test
```

실패 결과
```
user TEST lacks CREATE SESSION privilege; logon denied
```

사용자들의 연결은 세션이 필요하다 -> Session

system 계정으로 다시 접속

test계정에 권한 주기
```
GRANT CREATE SESSION to test;
```

성공 결과
```
Grant succeeded.
```

test 계정 접속 시도
```
conn test/test
```

성공 결과
```
Connected.
```

세션이 주어지고, 접속이 성공한다. 테이블을 생성해 보자.

```
CREATE TABLE test(a number);
```

실패 결과
```
CREATE TABLE test(a number)
*
ERROR at line 1:
ORA-~~: insufficient privileges;
```

생성권한을 줘야 한다.

system 계정으로 다시 접속

```
GRANT CONNECT, RESOURCE to test;
```
GRANT는 ROLE을 줄 수도 있고, 개별적인 권한을 줄 수도 있다.

다시 test 계정으로 접속
테이블을 생성해 보자.

```
CREATE TABLE test(a number);
```

성공 결과 
```
Table created.
```
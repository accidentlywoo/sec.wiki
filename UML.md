# UML

## 메소드 표기법

public -> +
return type -> 위치 이동
```
public String getName(){}
```
-UML 표기법->
+getName() : String

```
public String getName(){}
```
-UML 표기법->
+getName() : String

```
public String setName(String name){}
```
-UML 표기법->
+getName(String) : (void)

## 필드 표기법
```
class Person{
 private String id;
 private String pwd;
}
```
--UML 표기법->

-id:String

-pwd:String

## 표기법 정리
 - +: public
 - #: protected
 - -: private
 - 밑줄 : static
 - 스테레오 타입 : <<>> ex) <\<interface\>>

## 관계 표시
- 의존관계(사용관계) 표시 : 실선과 열린 화살촉 >
- 상속관계 표시 : 점선과 막힌 삼각형 ▽ 

## Eclipse에서 사용하는 UML Tool
[https://objectaid.com/download](https://objectaid.com/download)

new -> other -> ObjectAid UML Diagram / class Diagram 사용!

이클립스 Project Explorer에서 .java파일을 드레그 앤 드롭을 하면 UML을 자동으로 그려준다.
(완벽하지 않게 때문에 항상 확인이 필요함)

### 리벌스 엔지니어링 / 포워드 엔지니어링
리벌스 엔지니어링 : 이미 만들어진 클래스으와 구조를 도식화해준다. 

ObjectAid는 리벌스 엔지니어링만 지원한다.
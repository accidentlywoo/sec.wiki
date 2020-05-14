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
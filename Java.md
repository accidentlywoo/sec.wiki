# Java 정리
객체지향 프로그래밍을 하자!
- 목적 : 클래스 재사용성을 높이자.

## 접근제어
public, deault(package), protected, private

## 캡슐화
은닉된 정보에 접근할 수 있는 기능을 제공한다. 설정(set) / 얻기(get)

## 컴포넌트[JavaBean]
자바빈이 되기위한 조건 4가지.

 1. public class

 2. public 매개변수없는 새성자

 3. 프로퍼티용 인스턴스변수는 public 이면 안됨

 4. 프로퍼티용 public setter 메서드 / public getter 메서드

```
public class Star{
 private String color;
 private String size;

 public void setColor(String color) {
  // 설정 제어문 작성 
  this.color = color;
 }
 public String getColor(){return color;}
}
```
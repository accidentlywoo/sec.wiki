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

## 정적 멤버와 static
클래스 로딩시 초기화된다. this 키워드 사용불가. 클래스 이름으로 접근하는게 메모리 효율에 좋다.

```
class Single{
	static int sv;
	private Single() {}
	static void plus(int i) {
		sv =  sv+i;
	}
	static Single getInstance() {
		return new Single();
	}
}

class Main{
 public static void main(String[] args) {
  System.out.println(Single.sv);

  Single s1 = Single.getInstance();
  System.out.println(s1.sv);
 }
}

```
static 필드를 인스턴스화해서 인스턴스 객체로 접근하면 스택에서 힙영역을 뒤지고 없으면 ClassArea를 뒤지기 때문에 효율이 떨어진다.

```
System.out.println(s1.sv); //효율 쌉 손해, IDE에서 warning을 표시한다.
```

```
System.out.println(Single.sv); // 이렇게 사용하자.
```
```
lass Single{
	int iv;
	static int sv;
	private Single() {}
	static void test() {
//		System.out.println(this);
//		System.out.println(iv);
//		System.out.println(this.iv);
//		System.out.println(plus);
//		System.out.println(this.plus);
	}
	static void plus(int i) {
		sv =  sv+i;
	}
	static Single getInstance() {
		return new Single();
	}
}
```
static method는 인스턴스화한 객체의 method영역에서 메서드 시그니처가 없다. class Area에서 뒤적거림

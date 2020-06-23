> Java2 부터 정리하는 내용
- Object 클래스
- Class 클래스
- String, Wrapper 클래스
- 제네릭 프로그래밍
- Collection Framework
- List 인터페이스
- Set 인터페이스
- Map 인터페이스
- 람다식
- 스트림
- 자바 입출력 스트림
- 표준 입출력
- 바이트 단위 입출력
- 문자 단위 입출력 스트림
- 보조 스트림
- 직렬화
- 그 외 입출력 클래스 / 데코레이터
- Thread 복습

***

## Object 클래스
모든 클래스의 최상위 클래스

java.lang.Object 클래스

- 모든 클래스는 Object클래스에서 상속 받음
- 모든 클래스는 Object 클래스의 메서드를 사용할 수 있음
- 모든 클래스는 Object 클래스의 일부 메서드를 재정의하여 사용할 수 있음

가지고있는 메소드들 : clone(), equals(), finalize(), getClass(), hashCode(), notify(),notifyAll(), toString(), wait(),..

```
class Book{
  String title;
  String author;
  public Book(String title, String author){
    this.title = title;
    this.author = author;
  }
  @Override
  public String toString(){
    return author + ","+title;
  }
}
public class ToStringTest{
  psvm(String[] args){
    Book book = new Book("토지","박경리");
    syso(book);
    String str = new String("토지");
    syso(str.toString());
  }
}
```
### toString() 메서드의 원형
> getClass().getName() + '@' + Integer.toHexString(hashCode())
객체의 정보를 String 으로 바꾸어 사용할 때 유용함. 자바 클래스중에는 이미 정의된 클래스가 많음.

ex) String, Integer, Calendar 등

많은 클래스에서 재정의하여 사용

### equals() 메서드
두 객체의 동일함을 논리적으로 재정의 할 수 있음

물리적 동일함 : 같은 주소를 가지는 객체

논리적 동일함 : 같은 학번의 학생, 같은 주문 번호의 주문

물리적으로 다른 메모리에 위치한 객체라도 논리적으로 동일한을 구하기 위한 메서드
```
class Student{
  int studentNum;
  String studentName;
  public Student(int studentNum, String studentName){
    this.studentNum = studentNum;
    this.studentName = studentName;
  }
  @Override
  public boolean equals(Object obj){
    if(obj instance of Student){
       Student std = (Student)obj;
       if(this.studentNum == std.studentNum)
          return true;
       else return false;
    }
  }
}
psvm(String[] args){
  String str1 = new String("abc");
  String str1 = new String("abc");
  syso(str1 == str2); // false

  Student lee = new Student(100, "Lee");
  Student lee2 = new Student(100, "Lee");
  syso(lee == lee2);
  syso(lee.equals(lee2);
}
```
### hashCode() 메서드
hashCode() 메서드의 반환 값 : 인스턴스가 저장된 가상머신의 주소를 10진수로 반환 

두 개의 서로 다른 메모리에 위치한 인스턴스가 동일하다는 것은?

- 논리적으로 동일 : equals()의 반환값이 true

- 동일한 hashCode 값을 가짐 : hashCode()의 반환값이 동일
```
Integer i1 = new Integer(100);
Integer i2 = new Integer(100);

syso(i1.equals(i2));
syso(i1.hashCode());
syso(i2.hashCode());
// equals -> true // 값, hashcodee같다.

syso(System.identityHashCode(i1));
syso(System.identityHashCode(i2));//실제 메모리 값
```
### clone()메서드
객체의 복사본을 만듦

기본 틀(Prototype)으로 부터 같은 속성 값을 가진 객체의 복사본을 생성할 수 있음

객체지향 프로그래밍의 정보은닉에 위배되는 가능성이 있으므로 복제할 객체는 cloneable 인터페이스를 명시해야 함
```
class Book implements Cloneable{//mark interface
  String title;
  String author;
  public Book(String title, String author){
    this.title = title;
    this.author = author;
  }
  @Override
  public String toString(){
    return author + ","+title;
  }
  @Override
  protected Object clone() throws CloneNotSupportedException{
    return super.clone();
  }
}
public class ToStringTest{
  psvm(String[] args){
    Book book = new Book("토지","박경리");
    syso(book);
    Book book2 = book.clone();
    syso(book2);
  }
}
```
### finalize() 
가비지 콜렉터가 호출, 리소스의 해제

인스턴스가 힙메모리에 해지될때, 가비지컬렉터에 의해서 호출된다

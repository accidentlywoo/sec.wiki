- 제네릭 프로그래밍
- Collection Framework
- List 인터페이스
- Set 인터페이스
- Map 인터페이스

***

## 제네릭 프로그래밍
제네릭 프로그래밍은 컬렉션 프레임워크에 다 적용이 되어있다.

변수의 선언이나 메서드의 매개변수를 하나의 참조 자료형이 아닌 여러 자료형을 변환 될 수 있도록 프로그래밍 하는 방식

실제 사용되는 참조 자료형으로의 변환은 컴파일러가 검증하므로 안정적인 프로그래밍 방식

### 자료형 매개 변수 T
여러 참조 자료형으로 대체 될 수 있는 부분을 하나의 문자로 표현
```
public class GenericPrinter<T>{ //GenericPrinter<T> : 제네릭 클래스, T : type의 약자, 자료형 매개변수
  private T material;

  public void setMaterial (T material){
    this.material = material;
  }

  public T getMaterial(){
    return material;
  }
}
```

### <T extends 클래스>
T 대신에 사용될 자료형을 제한하기 위해 사용

Material에 정의된 메서드를 공유할 수 있음

### 자료형 매개 변수가 두 개 이상일 때
```
public class Point<T, V> {
  T x;
  V y;

  Point(T x, V y){
    this.x = x;
    this.y = y;
  }

  public T getX(){// 제네릭 메소드
    return x;
  }

  public V getV(){// 제네릭 메소드
    return y;
  }
}
```

### 제네릭 메서드
메서드의 매개 변수를 자료형 매개 변수로 사용하는 메서드

```
public class GenericMethod {
  public static <T, V> double makeRectangle(Point<T, V> p1, Point<T, V> p2){ // 제네릭 메소드
    double left = ((Number)p1.getX()).doubleValue();
    double right = ((Number)p2.getX()).doubleValue();
    double top = ((Number)p2.getY()).doubleValue();
    double bottom = ((Number)p2.getY()).doubleValue();
  
    double width = right - left;
    double height = bottom - top;

    return width * hight;
  }
}
```
메소드 내에서의 자료형 매개 변수는 메소드 내에서만 유효 함 (지역 변수와 같은 개념)

```
class Shape<T>{
  public static<T, V>double makeRectangle(Point<T, V> p1, Point<T, V> p2){
    .....,
  }
}
```
Shape의 T와 makeRectangle의 T는 전혀 다른 의미

## 컬렉션 프레임 워크란
프로그램 구현에 필요한 자료구조와 알고리즘을 구현해 놓은 라이브러리

java.util 패키지에 구현되어 있음

개발에 소요되는 시간을 절약하고 최적화된 라이브러리를 사용할 수 있음

Collection 인터페이스와 Map 인터페이스로 구성됨

- Array : 논리 - 연속, 물리 - 연속 : ArrayList, Vector
- LinkedList : 논리 - 연속, 물리 - 연속X : LinkedList
- Stack : LIFO, push(), pop()
- Queue : FIFO, front(dequeue()), rear(enqueue())
- Hash : 검색을 위한 자료구조, hash(key) - 산술연산을 사용해 빠르다. O(1) 
collision, 데이터의 75%사용시, 데이터 용량 추가됨

### Collection 인터페이스
하나의 객체의 관리를 위해 선언된 인터페이스로 필요한 기본 메서드가 선언 되어 하위에 List, Set 인터페이스가 있음

### Map 인터페이스
쌍으로 이루어진 객체를 관리하는데 필요한 여러 메소드가 선언되어 있음

Map을 사용하는 객체는 key-value 쌍으로 되어 있고 key는 중복될 수 없음

## List 인터페이스
Collection 하위 인터페이스

객체를 순서에 따라 저장하고 관리하는데 필요한 메소드가 선언된 인터페이스

배열의 기능을 구현하기 위한 메소드가 선언됨

ArrayList, Vector, LinkedList

### ArrayList와 Vector
객체 배열 클래스

Vector는 자바 2부터 제공된 클래스

일반적으로 ArrayList를 더 많이 사용

Vecto 는 멀티 쓰레드 프로그램에서 동기화를 지원

동기화(synchronization) : 두 개의 쓰레드가 동시에 하나의 리소스에 접근 할 때 순서를 맞추어서 데이터의 오류가 방지하지 않도록 함

capacity와 size는 다른 의미임

## Set 인터페이스
Set인터페이스는 순서를 보장하지 않는다.

Iterator로 순회하기
Collection의 개체를 순회하는 인터페이스

iterator() 메서드 호출
```
Iterator ir = memberArrayList.iterator();
```

Iterator 에 선언된 메서드
- boolean hasNext() : 이후에 요소가 더 있는지를 체크하는 메서드이며, 요소가 있다면 true를 반환한다.
- E next() : 다음에 있는 요소를 반환한다.

Collection 하위의 인터페이스 중복을 허용하지 않음

List는 순서기반의 인터페이스지만, Set은 순서가 없음

get(i) 메서드가 제공되지  않음 (Iterator로 순회)

저장된 순서와 출력순서는 다를 수 있음

아이디, 주민번호, 사번 등 유일한 값이나 객체를 관리할 때 사용

HashSet, TreeSet 클래스

### HashSet 클래스
Set 인터페이스를 구현한 클래스

중복을 허용하지 않으므로 저장되는 객체의 동일함 여부를 알기 위해 equals()와 hashCode() 메서드를 재정의 해야 함.

### TreeSet
객체의 정렬에 사용되는 클래스

중복을 허용하지 않으면서 오름차순이나 내림차순으로 객체를 정렬 함

내부적으로 이진 검색 트리(binary search tree - redblack tree) 로 구현되어 있음

이진 검색 트리에 자료가 저장 될 때 비교하여 저장될 위치를 정함

객체 비교를 위해 Comparable이나 Comparator 인터페이스를 구현해야 함.

### Comparable 인터페이스와 Comparator 인터페이스
정렬 대상이 되는 클래스가 구현해야 하는 인터페이스

Comparable 은 compareTo() 메소드를 구현

매개변수와 객체 자신(this)를 비교

Comparator는 compare() 메소드를 구현

두 개의 매개 변수를 비교

TreeSet 생성자에 Comparator가 구현된 객체를 매개변수로 전달

```
TreeSet<Member> treeSet = new TreeSet<Member>(new Member());
```
일반적으로 Comparable 을 더 많이 사용

이미 Comparable 이 구현될 경우 Comparator를 이용하여 다른 정렬 방식을 정의할 수 있음

## Map 인터페이스
key-value pair의 객체를 관리하는데 필요한 메서드가 정의 됨

key는 중복 될 수 없음

검색을 위한 자료 구조

key를 이용하여 값을 저장하거나 검색, 삭제 할 때 사용하면 편리함

```
index = hash(ket) //index는 저장 위치
```
key가 되는 객체는 객체의 유일성의 여부를 알기 위해 equals()와 hashCode()메서드를 재정의 함

### HashMap 클래스
Map 인터페이스를 구현한 클래스 중 가장 일반적으로 사용하는 클래스 HashTable 클래스는 자바2부터 제공된 클래스로 Vector처럼 동기화를 제공 함 pair자료를 쉽고 빠르게 관리할 수 있음

### TreeMap 클래스
key 객체를 정렬하여 key-value를 pair로 관리하는 클래스

key에 사용되는 클래스에 Comparable, Comparator 인터페이스를 구현한 java에 많은 클래스들은 이미 Comparable이 구현되어 있음

구현된 클래스를 key로 사용하는 경우는 구현할 필요 없음

```
public final class Integer extends Number implements Comparable<Integer>{
...
   public int compareTo(Integer anotherInteger){
      return compare(this.value, anotherInteger.value);
   }
}
```

---

# 정리

## Collection 인터페이스
하나의 객체의 관리를 위해 선언된 인터페이스로 필요한 기본 메서드가 선언되어 있음 하위에 List, Set 인터페이스가 있음

- List 인터페이스 : 순서가 있는 자료 관리, 중복 허용. 이 인터페이스를 구현한 클래스는 ArrayList, Vector, LinkedList, Stack, Queue등이 있음

- Set 인터페이스 : 순서가 정해져 있지 않음, 중복을 허용하지 않음. 이 인터페이스를 구현한 클래스는 HashSet, TreeSet 등이 있음 

## Map 인터페이스
쌍으로 이루어진 객체를 관리하는데 필요한 여러 메소드가 선언되어 있음

Map을 사용하는 객체응 key-value 쌍으로 되어 있고 key는 중복될 수 없음

Map : Hashtable ( - Properties), HashMap, TreeMap 

# 특별

***

## jar 파일 실행시키기

- 폴더구조 : META-INF(정보의 정보) > MANIFEST.MF 내용

 버전 표시 라인

 진입접 표시 : Main-Class : FQCN(com.my.gui.Horse)

## 메소드 오버라이딩 하기
- 부모의 메소드와 동일한 리턴타입, 메소드 이름, 매개변수 리스트를 가져야한다.
- 접근 제한을 더 강하게 오버라이딩 할 수 없다.
- 새로운 예외를 throws할 수 없다.

ex)
```
class P{
  public void m() throws IOException{
  }
}

class C extends P{
  public void m() throws IOException{}
  public void m() throws FileNotFoundException{} // IOException의 하위 Exception이라 사용가능
  public void m(){}
  // public void m() throws {} //  컴파일 오류
  // public void m() throws SQLException{}
}
```
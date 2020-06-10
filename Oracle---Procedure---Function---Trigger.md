### sql의 정리 먼저
내장 함수
- 단일행함수 : 문자/숫자/날짜/형변환/NULL/일반함수
- 여러행함수 : COUNT(), SUM(), AVG(), MIN(), MAX()

PL/SQL
사용자정의 함수
- 반환값이 있는 함수 : FUNCTION
- 반환값이 없는 함수 : PROCEDURE
- 함수 내부에서 순차일처리가 가능 (변수활용, 조건처리, 반복처리)

## PROCEDURE
구문 탐색!
```
CREATE OR REPLACE PROCEDURE 프로시저명([매개변수이름1 자료형, ...])
IS [지역변수명1 자료형,]
BEGIN
  프로시저가 할일
END (프로시저명);
```

매개변수/지역변수 자료형
- 기본 자료형 : 숫자형, 문자형, 날짜형
`COLUMN%type`
- 참조 자료형 : 컬럼 참조형, 레코드 
# JAVA LANGUAGE STUDY
## 1. VARIABLES

* int
* long
* double
* boolean
* char
* String
* StringBuffer
* ArrayList
* HashMap

_※ 이클립스 주석달기 팁 : 주석처리하고 싶은 부분을 선택한 후 Ctrl + / 를 입력하면 자동으로 주석이 생성, 한번 더 Ctrl + / 입력 시 주석 해제 (Toggle 된다.)_

### 1) Number
### 2) Boolean
* **boolean** isSuccess = _true_;
* **boolean** isTest = _false_;

### 3) Char
    char a1 = 'a';
    char a2 = 97;
    char a3 = '\u0061';
위 세개는 같은 'a'를 나타냄

### 4) String
* String a = "Happy Java";   //literal 방식  
* String a = **new** String("Happy Java");   //string이라는 객체 만들어서 지정

_Primitive type : int, long, double, float, boolean, char_
_이들은 literal 방식으로만 변수를 생성할 수 있어_

    String a = "hello";
    String b = new String("hello");
    System.out.println(a.equals(b));   //string a와 b가 같은지 비교 -> true 리턴

````````````````
System.out.println(a==b);   //return false
````````````````

_문자열 a와 b는 모두 "hello"로 같은 값이지만 equals 를 호출했을 때는 true 를 **==** 연산자를 이용했을 때는 false를 리턴한다. a와 b는 값은 같지만 서로 다른 객체이다. == 은 두개의 자료형이 동일한 객체인지를 판별할 때 사용하는 연산자이기 때문에 false를 리턴하게 되는 것이다._



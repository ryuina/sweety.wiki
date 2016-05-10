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


***
### equals





    String a = "hello";
    String b = new String("hello");
    System.out.println(a.equals(b));   //string a와 b가 같은지 비교 -> true 리턴

````````````````
System.out.println(a==b);   //return false
````````````````

_문자열 a와 b는 모두 "hello"로 같은 값이지만 equals 를 호출했을 때는 true 를 **==** 연산자를 이용했을 때는 false를 리턴한다. a와 b는 값은 같지만 서로 다른 객체이다. == 은 두개의 자료형이 동일한 객체인지를 판별할 때 사용하는 연산자이기 때문에 false를 리턴하게 되는 것이다._

***
### indexOf
문자열에서 특정 문자가 시작되는 인덱스를 리턴한다.




    String a = "Happy Java";
    System.out.In(a.indexOf("Java"));



***
### replaceAll
문자열 중 특정 문자를 다른 문자로 바꾸고 싶을 경우에 사용한다.





   String a = "Hello Java";
   System.out.println(a.replaceAll("Java", "World"));




***
### substring





    String a = "Hello Java";
    System.out.println(a.substring(0, 4));


_return은 0번째부터 3번째까지로("Hell"), 4를 index로 가지는 o는 포함되지 않는다_



### 5) StringBuffer 

 String 자료형은 한번 값이 생성되면 그 값을 변경할 수가 없다. 이렇게 값을 변경할 수 없는 것을 immutable 하다고 한다. trim, toUpperCase 등의 메소드를 보면 문자열이 변경되는 것 처럼 생각 될 수도 있겠지만 해당 메소드 수행 시 또 다른 String 객체를 생성하여 리턴할 뿐이다. StringBuffer 는 이와 반대로 값을 변경할 수 있다(mutable 하다). 즉 한번 생성된 값을 언제든지 수정할 수 있다.

_String -> immutable_
_StringBuffer -> mutable_

 StringBuffer 자료형은 String 자료형보다 무거운 편에 속한다. new StringBuffer() 로 객체를 생성하는 것은 일반 String을 사용하는 것보다 메모리 사용량도 많고 속도도 느리다. 따라서 문자열 추가나 변경등의 작업이 많을 경우에는 StringBuffer를, 문자열 변경 작업이 거의 없는 경우에는 그냥 String을 사용하는 것이 유리하다.






    StringBuffer sb = new StringBuffer();




### 6) Array
* int[] odds = {1, 3, 5, 7, 9}; 
int들을 담는 array
* String[] weeks = {"월", "화", "수", "목", "금", "토", "일"};
string들을 담는 array

### 7) List
* List 자료형 중 가장 간단한 형태의 자료형인 ArrayList
ArrayList<String> pitches = new ArrayList<String>();
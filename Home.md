## Kotlin study repo입니다.:)
### Do it 코틀린 프로그래밍
0908_


1. 코틀린 시작하기

2. 변수와 자료형, 연산자
 * 코틀린의 자료형은 모두 참조형이다.(자바는 기본형과 참조형이 섞여있다)
 - 스마트 캐스트
  . Number 형을 사용하면 숫자에 따라 int, float, long 형으로 변환 가능하다
  . 코틀린 최상위 기본 클래스인 Any 형은 어떤 자료형이라도 될 수 있는 특수한 자료형이다.https://github.com/qhftkf1/2020_kotlin_study/blob/master/KotlinProgramming/src/chap02/section3/AnyArgTest.kt[Any]
  
### 표현식은?

```kotlin
$ 을 사용
표현식을 문자열에 포함시키려면 {} 사용

ex) 
val str1 = "a = $a"
val str2 = "a = ${a + 2}"
```

- 코틀린의 자료형은 모두 참조형이다.(자바는 기본형과 참조형이 섞여있다)
- 스마트 캐스트
. Number 형을 사용하면 숫자에 따라 int, float, long 형으로 변환 가능하다.
. 코틀린 최상위 기본 클래스인 Any 형은 어떤 자료형이라도 될 수 있는 특수한 자료형이다.
- 코틀린 연산자
. 기본 연산자는 다른 언어와 동일하다.
. 비트 연산자 shl, shr, ushl, ushr, and, or, xor, inv를 사용한다.
. xor를 이용해 두 변수 swap 도 가능하다.

1. 프로그램의 흐름제어
- 조건문
. when 사용
- 반복문
. 세미콜론 표현식을 사용하지 않음

    ```kotlin
    for(x in 1..5){
    	println(x)
    }

    // 하행 반복
    for(i in 5 downTo 1)print(i)

    // 범위 증가 반복
    for(i in 1..5 step 2)print(i)
    ```

- 흐름의 중단과 반환

    . 람다식에서 return 사용하기

    ```kotlin
    package chap04.section3

    fun main() {
        retFunc()
    }

    inline fun inlineLambda(a: Int, b: Int, out: (Int, Int) -> Unit) {
        out(a, b)
    }

    fun retFunc() {
        println("start of retFunc")
        inlineLambda(13, 3) {a, b ->
            val result = a + b
            if(result > 10) return
            println("result : $result")
        }
        println("end of retFunc")
    }
    ```

     ~ inline 함수란?

   
0909_

3.함수와 함수형 프로그래밍
# 3-1 함수 선언하고 호출하기

## 함수의 구조

```kotlin
package chap03.section1

fun sum(a: Int, b: Int): Int{
    var sum = a + b
    return sum
}

//간결하게 쓰는 방법
fun sum_(a : Int, b: Int) = a + b
```

인자와 매개 변수는 다른 것!

```kotlin
인자 
 sum**(3, 2)**
매개 변수 
fun sum(a: Int, b: Int)
```

### 스택 프레임의 생성과 소멸

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/46f78445-0c11-41a5-b831-729b16e64a3d/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/46f78445-0c11-41a5-b831-729b16e64a3d/Untitled.png)

main 함수가 호출되면 main 프레임이 스택에 쌓인다. main안에 있는 max의 함수도 호출되면서 max 프레임이 main 프레임위로 쌓인다. 스택은 위에서부터 반환되며 max의 프레임이 반환되어 main에 값을 반환한다. 

스택은 메모리의 높은 주소에서 낮은 주소 방향으로 생성,
힙은 메모리의 낮은 주소에서 높은 주소로 정보를 저장

### 반환값이 없는 함수는 Unit을 사용(생략 가능)

```kotlin
fun printSum(a: Int, b: Int): Unit {
	println("sum of $a and $b is ${a + b}")
}
```

그렇다면 void와 unit의 차이는?

- Void는 아무것도 반환하지 않지만 unit는 unit를 반환한다.

### 매개변수 default 로 설정하기

```kotlin
fun add(name : String, email: String = "default"){
...
}

add("seusong") // 이렇게 선언하면 email에는 default가 들어간다. 
```

### 매개변수 이름과 함께 호출하기

```kotlin
package chap03.section1

fun main() {
    namedParam(x = 200, z = 100)
    namedParam(z = 150)
}

fun namedParam(x: Int = 100, y: Int = 200, z: Int){
    println(x + y + z)
}
```

### 매개변수의 개수가 고정되지 않은 함수 사용하기

```kotlin
package chap03.section1

fun main() {
    normalVarargs(1, 2, 3, 4)
    normalVarargs(4, 5, 6)
}

fun normalVarargs(vararg counts : Int){
    for(num in counts){
        print("$num")
    }
    print("\n")
}
```

# 3-2 함수형 프로그래밍

코틀린은 함수형 프로그래밍과 객체 지향 프로그래밍을 모두 지원하는 다중 패러다임 언어인다. 

### 순수함수

1. 같은 인자에 대하여 항상 같은 값을 반환한다. 
2. 함수 외부의 어떤 상태도 바꾸지 않는다. 

```kotlin
// 순수 함수의 예
fun sum(a: Int, b: Int): Int {
	return a + b
}

// 순수 함수가 아닌 함수의 예

fun check( ){
	val test = User.grade() // check()함수에 없는 외부의 User 객체를 사용
	if (test != null) process(test) // 변수 test는 User.grade()의 실행 결과에 따라 달라짐
}
```

### 람다식

 { x, y → x + y } 

- 람다 대수는 이름이 없는 함수로 2개 이상의 입력을 1개의 출력으로 단순화 한다는 개념이다.
- 함수형 프로그래밍의 람다식은
1. 다른 함수의 인자로 넘기는 함수
2. 함수의 결괏값으로 반환하는 함수
3. 변수에 저장하는 함수 

### 일급 객체

1. 함수의 인자로 전달할 수 있다.
2. 함수의 반환값에 사용할 수 있다.
3. 변수에 담을 수 있다. 

 람다식은 일급 객체의 특징을 가진 이름 없는 함수

### 고차 함수

- 다른 함수를 인자로 사용하거나 함수를 결괏값으로 반환하는 함수

```kotlin
fun main(){
	println(highFunc({x, y -> x + y}, 10, 20))
}

fun highFunc(sum: (Int, Int) -> Int, a: Int, b: Int): Int = sum(a, b)
```

 함수형 프로그램의 정의와 특징
- 순수 함수를 사용해야 한다.
- 람다식을 사용할 수 있다. 
- 고차 함수를 사용할 수 있다.

# 3-3 고차 함수와 람다식

### 일반 함수를 인자나 반환값으로 사용하는 고차 참수

```kotlin
fun main(){
	val res1 = sum(3, 2)
	val res2 = mul(sum(3,3), 3)

	println("res1: $res1, res2: $res2")
}

fun sum(a: Int, b: Int) = a + b
fun mul(a: Int, b: Int) = a * b
```

### 람다식을 인자나 반환값으로 사용하는 고차함수

```kotlin
package chap03.section3

fun main() {
    var result : Int
    val multi = {x: Int, y: Int -> x * y}
    result = multi(10, 20)
    println(result)
}
```

 왜 람다식을 사용하는 걸까?

> 람다식의 사용 목적은 인터페이스가 가지고 있는 메소드를 간편하게 즉흥적으로 구현해서 사용하는 것이 목적이다.

1. 인터페이스를 직접 클래스로 구현해서 메소드를 호출

```java
@FunctionalInterface
public interface TestInterface{
		public int plusAandB(int a, int b)
}

// TestInterfaceImpl.java
public class TestInterfaceImpl implements TestInterface{

		@Override
		public int plusAandB(int a, int b){
				return a + b;
		}
}

public class Main{
		public static void main(String[] args){
				TestInterface t1 = new TestInterfaceImpl();
				System.out.println(t1.plusAandB(3, 4));
		}
}
```

2. 인터페이스를 익명구현객체로 구현해서 메소드를 호출

```java
public class Main{
		public static void main(String[] args){
//				TestInterface t1 = new TestInterfaceImpl();
//				System.out.println(t1.plusAandB(3, 4));

				TestInterface t2 = new TestInterfaceImpl(){

						@Override
						public int plusAandB(int a, int b){
								return a + b;
						}
				}
		}
}
```

3. 람다식을 이용해서 더 간결하게 인터페이스 구현

```java
public class Main{
		public static void main(String[] args){
//				TestInterface t1 = new TestInterfaceImpl();
//				System.out.println(t1.plusAandB(3, 4));

//				TestInterface t2 = new TestInterfaceImpl(){

//						@Override
//						public int plusAandB(int a, int b){
//								return a + b;
//						}
//				}
				TestInterface t3 = (a, b) -> {retrun a + b;};
				System.out.println(t3.plusAandB(3, 4));
		}
}
```

## 람다식과 고차 함수 호출하기

자바나 코틀린은 C/C++에서 사용하는 포인터 주소 연산이 없기 떄문에 '참조에 의한 호출'을 사용하지 않고 '값에 의한 호출'을 사용한다. 

### 값에 의한 호출

```kotlin
package chap03.section3

fun main() {
    val result = callByValue(lambda())
    println(result)
}

fun callByValue(b : Boolean) : Boolean{
    println("callByValue Function")
    return b
}

val lambda: () -> Boolean = {
    println("lambda function")
    true // 마지막 표현식 문장의 결과가 반환
}
```


### 이름에 의한 람다식 호출

```java
package chap03.section3

fun main() {
    val result = callByName(otherlambda)
    println(result)
}

fun callByName(b : () -> Boolean) : Boolean{
    println("callByName Function")
    return b()
}

val otherlambda: () -> Boolean = {
    println("otherlambda function")
    true // 마지막 표현식 문장의 결과가 반환
}
```

### 다른 함수의 참조에 의한 일반 함수 호출

```kotlin
fun sum(a: Int, b: Int) = x + y

funcParam(a: Int, b: Int, c: (Int, Int) -> Int) : Int{}
funcParam(3, 2, ::sum)
```

```kotlin
package chap03.section3

fun main() {
    // 1) 인자와 반환값이 있는 함수
    val res1 = funcParam(3, 2, ::sum)
    println(res1)
    // 2) 인자가 없는 함수
    hello(::text)
    // 3) 일반 변수에 값처럼 할당
    val likeLambda = ::sum
    println(likeLambda(6,6))
}

//fun sum_2(a: Int, b: Int) = a + b

fun text(a: String, b: String) = "Hi! $a $b"

fun funcParam(a: Int, b: Int, c: (Int, Int) -> Int): Int {
    return c(a, b)
}

fun hello(body: (String, String) -> String): Unit {
    println(body("Hello", "World"))
}
```

### :: 표기법 정리

```kotlin
hello(::text)
hello({a, b -> text(a, b)})
hello { a, b -> text(a, b) }
```

## 람다식의 매개변수

```kotlin
package chap03.section3

fun main() {
    // 매개변수 없는 람다식
    noParam({ "Hello World!"})
    noParam{ "Hello World!" }

    // 매개변수 1개 있는 람다식
    oneParam({a -> "Hello World! $a"})
    oneParam{a -> "Hello World! $a"}
    oneParam{ "Hello World! $it"}

    // 매개변수 2개 이상 있는 람다식
    moreParam{a , b -> "Hello World! $a $b"}
    moreParam{_, b -> "Hello World! $b"} // 첫번째 문자열을 사용하지 않고 생략 가능

    // 인자와 함께 람다식을 사용하는 겨우
    withArgs("Arg1", "Arg2", {a, b -> "hello world! $a $b"})
    withArgs("Arg1", "Arg2") {a, b -> "hello world! $a $b"} // 소괄호 바깥으로도 분리 가능 
    

}

fun noParam(out: () -> String) = println(out())

fun oneParam(out: (String) -> String) {
    println(out("OneParam"))
}

fun moreParam(out: (String, String) -> String){
    println(out("OneParam", "TwoParam"))
}

fun withArgs(a: String, b: String, out: (String, String) -> String){
    println(out(a, b))
}
```

### 일반 함수에 람다식 매개변수를 2개 이상 사용하기

```kotlin
package chap03.section3

fun main() {
    twoLambda({a, b -> "Frist $a $b"}, {"Second $it"})
    twoLambda({a, b -> "Frist $a $b"}) {"Second $it"}
}

fun twoLambda(first: (String, String) -> String, second: (String) -> String){
    println(first("OneParam", "TwoParam"))
    println(second("OneParam"))
}
```

({첫번째, 두번째})

({첫번째}), {두번째}

({첫번째}, {두번째}) {세 번째}

# 3-5 코틀린의 다양한 함수 알아보기

## 익명함수

- 일반 함수이지만 이름이 없는 것

```kotlin
fun(x: Int, y: Int): Int = x + y
val add: (Int, Int) -> Int = fun(x, y) = x + y
val result = add(10, 2)
// 
val add = fun(x: Int, y: Int) = x + y
val add = { x: Int, y: Int -> x + y } // 람다식
```

왜 람다식으로 하지 않고 익명 함수를 쓸까?

→ 람다식에서는 return이나 break, continue처럼 제어문을 사용하기 어렵기 때문이다. 함수 본문 조건 식에 따라 함수를 준단하고 반환해야 하는 경우에는 익명 함수를 사용해야 한다. 

## 인라인함수

- 인라인 함수는 함수가 호출되는 곳에 함수 본문의 내용을 모두 복사해 넣어 함수의 분기 없이 처리되기 때문에 코드의 성능을 높일 수 있다.

```kotlin
package chap03.section5

fun main() {
    shortFunc(3){ println("Frist call : $it")}
    shortFunc(5){ println("Second call : $it")}
}

inline fun shortFunc(a: Int, out: (Int) -> Unit){
    println("Before calling out()")
    out(a)
    println("After calling out()")
}
```

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2c6472a4-0ecf-4c58-bf31-8d1772df6d78/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2c6472a4-0ecf-4c58-bf31-8d1772df6d78/Untitled.png)

```kotlin
// 자바로 역컴파일된 파일
public final class InlineFuctionKt {
   public static final void main() {
      *int a$iv = 3;*
      int $i$f$shortFunc = false;
      String var2 = "Before calling out()";
      boolean var3 = false;
      System.out.println(var2);
      int var5 = false;
      String var6 = "Frist call : " + a$iv;
      boolean var7 = false;
      System.out.println(var6);
      var2 = "After calling out()";
      var3 = false;
      System.out.println(var2);
      a$iv = 5;
      $i$f$shortFunc = false;
      var2 = "Before calling out()";
      var3 = false;
      System.out.println(var2);
      var5 = false;
      var6 = "Second call : " + a$iv;
      var7 = false;
      System.out.println(var6);
      var2 = "After calling out()";
      var3 = false;
      System.out.println(var2);
   }
```

인라인 함수가 너무 길면 코드양이 늘어나서 비효율적

## 확장 함수

- 기존 멤버 메서드는 아니지만 기존의 클래스에 내가 원하는 함수를 하나 더 포함시켜 확장하고 싶을 때 사용한다.

```kotlin
package chap03.section5

fun main() {
    val source = "Hello World!"
    val target = "Kotlin"
    println(source.getLongString(target))
}

fun String.getLongString(target: String): String =
        if(this.length > target.length) this else target
```

## 중위 함수

- 클래스의 멤버를 호출할 때 사용하는 점(.)을 생략하고 함수 이름 뒤에 소괄호를 붙이지 않아 직관적인 이름을 사용할 수 있는 표현법
- 중위 함수의 조건
    1. 멤버 메서드 또는 확장 함수여야 한다. 
    2. 하나의 매개변수를 가져야 한다.
    3. infix 키워드를 사용하여 정의한다.

    ```kotlin
    package chap03.section5

    fun main() {
        //일반 표현법
        // val multi = 3.multiply(10)

        //중위 표현법
        val multi = 3 multiply 10
        println("multi : $multi")
    }

    infix fun Int.multiply(x: Int) : Int{
        return  this * x
    }
    ```

## 꼬리재귀 함수

- 스택에 쌓이는 방식이 아닌 꼬리를 무는 형태로 반복하는 함수. tailrec 키워드를 사용한다.

```kotlin
package chap03.section5

fun main() {
    val number = 5
    println("Factorial: $number -> ${factorial(number)}")
}

tailrec fun factorial(n: Int, run: Int = 1): Long{
    return if (n == 1) run.toLong() else factorial(n-1, run*n)
}
```

factorial이나 피보나치 구현이 가능하도록 연습
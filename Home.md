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

   

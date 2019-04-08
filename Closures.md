# Closure

‘Closures are self-contained blocks of functionality that can be passed around and used in your code. Closures in Swift are similar to blocks in C and Objective-C and to lambdas in other programming languages.’

**function** - named code block

**closure** - unnamed code block

Global and nested functions, as introduced in Functions, are actually special cases of closures. Closures take one of three forms

* ‘Global functions are closures that have a name and do not capture any values.’
* ‘Nested functions are closures that have a name and can capture values from their enclosing function.
* Closure expressions are unnamed closures written in a lightweight syntax that can capture values from their surrounding context.

Q . value 를 "cupture" 한다. -> capture 라는 동작이 의미하는 게 뭐에요?

* 나중에 배운다더라

## Expression

Closure expression syntax has the following general form:

{ (**parameters**) -> **return type** in
    **statements**
}



## Syntax Optimization

- Inferring parameter and return value types from context
- Implicit returns from single-expression closures
- Shorthand argument names
- Trailing closure syntax

Closure 로 

* 문법 간소화, 읽기 좋은 코드를 구현하며
* 지연 ?? (질문)
* 주변 컨텍스트의 값을 캡쳐하여 작업 수행 가능

***

### Closure 로 문법 간소화 하는 과정 

**func** performClosure(param: (String) -> Int) {
  param("Swift")
}

* General From

  * performClosure2(param: {(str:String) -> Int **in**

    ​    **return** str.count

    })

* Inferring parameter and return value types from context ( 매개변수와 리턴 타입 추론 )
  * return value type 추론.
    * performClosure2(param: {(str: String) **in** **return** str.count})
  * param type 추론
    * performClosure2(param: {str **in** **return** str.count})

* Shorthand argument names ( 매개변수 이름 축약어 $0 로 사용 )

  * performClosure2(param: {

    ​    **return** $0.count

    })

* Implicit returns from single-expression closures ( return 추론 )

  * performClosure(param: {

      $0.count

    })

* Trailing closure syntax ( 함수의 마지막 매개변수로 Closure 가 들어올 때  )

  * 함수의 () 안에 사용하는 게 아니라 () 뒤에 사용할 수 있음

    * performClosure() {

        $0.count

      }

  * 여기서 더 나아가 () 도 생략하고 Closure 만 사용한다.

    * performClosure { $0.count }

***





​	
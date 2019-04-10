

Apple Swift 공식 페이지에서 설명하는 Closure 란.

‘Closures are self-contained blocks of functionality that can be passed around and used in your code. Closures in Swift are similar to blocks in C and Objective-C and to lambdas in other programming languages.’

**function** - named code block

**closure** - unnamed code block

Global and nested functions, as introduced in Functions, are actually special cases of closures. Closures take one of three forms

* ‘Global functions are closures that have a name and do not capture any values.’
* ‘Nested functions are closures that have a name and can capture values from their enclosing function.
* Closure expressions are unnamed closures written in a lightweight syntax that can capture values from their surrounding context.

**Q . value 를 "cupture" 한다. -> capture 라는 동작이 의미하는 게 뭐에요?**

* 나중에 배운다더라

## Expression

Closure expression syntax has the following general form:

{ (**parameters**) -> **return type** in
    **statements**
}



## Syntax Optimization 하는 네 가지 기준

- Inferring parameter and return value types from context
- Implicit returns from single-expression closures
- Shorthand argument names
- Trailing closure syntax

### Closure를 Optimization 함으로써 얻을 수 있는 것들

* 문법 간소화, 읽기 좋은 코드를 구현하며
* 지연 ?? (질문)
* 주변 컨텍스트의 값을 캡쳐하여 작업 수행 가능 (질문)

***

### Closure 를 Syntax Optimization 하는 과정

* [Closure Playground](https://github.com/changSic/Task/wiki/Closures)

***





​	
https://code.i-harness.com/ko/q/234ab1

Case Class
생성자 인수에만 의존해야 하는 평범하고 불변의 데이터 보유 객체이다.
사용하는 이유
1) 패턴매칭을 하고 싶을때
2) 간결한 초기화 구문 ( Node(1, Leaf(2), None)
3) 암시적으로 정의된 동등한 비교가 있다.

case class 가 Product 인스턴스라 다음과 같은 메소드를 상속받는다.
```scala
def productElement(n: Int): Any
def productArity: Int
def productIterator: Iterator[Any]
```



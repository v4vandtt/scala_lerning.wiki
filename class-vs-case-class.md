Case Class
생성자 인수에만 의존해야 하는 평범하고 불변의 데이터 보유 객체이다.
사용하는 이유
1) 패턴매칭을 하고 싶을때
2) 간결한 초기화 구문 ( Node(1, Leaf(2), None)
3) 암시적으로 정의된 동등한 비교가 있다.
4) Serializable 을 확장한다.

case class 가 Product 인스턴스라 다음과 같은 메소드를 상속받는다.
```scala
def productElement(n: Int): Any
def productArity: Int
def productIterator: Iterator[Any]
```

다음과 같이 접근방식 제한에서도 케이스 클래스를 사용하는 이유를 알 수 있다.
class
```scala
scala> class Animal(name:String)
defined class Animal

scala> val an1 = new Animal("Padddington")
an1: Animal = Animal@748860cc

scala> an1.name
<console>:14: error: value name is not a member of Animal
       an1.name
           ^
```
case class
```scala
scala> case class Animal(name:String)
defined class Animal

scala> val an2 = new Animal("Paddington")
an2: Animal = Animal(Paddington)

scala> an2.name
res12: String = Paddington


scala> an2 == Animal("fred")
res14: Boolean = false

scala> an2 == Animal("Paddington")
res15: Boolean = true
```

다음과 같이 copy 를 사용하여 다른 변수에 할당할 수 있다.
```scala
scala> case class Person(first:String,last:String,age:Int)
defined class Person

scala> val harry = new Person("Harry","Potter",30)
harry: Person = Person(Harry,Potter,30)

scala> harry
res16: Person = Person(Harry,Potter,30)
scala> harry.first = "Saily"
<console>:14: error: reassignment to val
       harry.first = "Saily"
                   ^
scala>val saily =  harry.copy(first="Saily")
res17: Person = Person(Saily,Potter,30)

scala> harry.copy(age = harry.age+1)
res18: Person = Person(Harry,Potter,31)
```

패턴 매칭과 싱글톤
```scala
scala> harry match {
     | case Person("Harry",_,age) => println(age)
     | case _ => println("no match")
     | }
30

scala> case class Person(first :String,last:String,age:Int)
defined class Person

scala> object Fred extends Person("Fred","Jones",22)
defined object Fred
```

참고
https://code.i-harness.com/ko/q/234ab1
# def 에서 implicit
아래 묵시적 함수를 등록한다.
```scala
scala> implicit def string2IntFunc(x: String) = x.toInt
warning: there was one feature warning; re-run with -feature for details
string2IntFunc: (x: String)Int
```

함수 이름만 바꿔서 동일한 함수를 등록해보자.
required: ?{def toInt: ?}  이미 동일한 기능의 함수가 등록되어 있어 등록이 불가하다고 나온다.
똑똑한 놈이다.
```scala
scala> implicit def string2Int(x: String) = x.toInt
<console>:12: error: type mismatch;
found   : x.type (with underlying type String)
required: ?{def toInt: ?}
Note that implicit conversions are not applicable because they are ambiguous:
both method augmentString in object Predef of type (x: String)scala.collection.immutable.StringOps
and method string2IntFunc of type (x: String)Int
are possible conversion functions from x.type to ?{def toInt: ?}
      implicit def string2Int(x: String) = x.toInt
                                           ^
```

다시 돌아와서 우리가 해보고자 했던 암시적 변환을 해보자.
"123" 문자열이 int 로 자동변환되어 max 함수 결과를 리턴해주고 있다.
```scala
scala> math.max("123",111)
res4: Int = 123
```

만약 위에서 implicit 를 정의 하지 않았다면 우린 역시 예상대로 아래와 같은 오류를 봤을 것이다.
```scala
scala> math.max("123",111)
<console>:12: error: overloaded method value max with alternatives:
  (x: Double,y: Double)Double <and>

  (x: Float,y: Float)Float <and>
  (x: Long,y: Long)Long <and>
  (x: Int,y: Int)Int
 cannot be applied to (String, Int)
       math.max("123",111)
            ^
```


# argument 에서  implicit
```scala
case class Currency(symbol :String)

object TypeParameters {
	def printAmount(amount :Double)(implicit currency :Currency) = {
		println(currency.symbol + amount)
	}
}

object Dollar {
	implicit val dollarCurrency = Currency("$")

	def printDollar(value :Dollar) = {
		TypeParameters.printAmount(value)
	}
}
```

두개의  implicit 를 파라미터로 전달하려면 다음과 같이 하면 된다.
```scala
def printAmount(amount :Double)(implicit currency :Currency, currency_detail: CurrencyDetail) = ???
```

다음을 보면 좀더 이해가 쉽다
```scala
scala> def p(implicit i:Int) = print(i)
p: (implicit i: Int)Unit
// defining a val/var/def as implicit 
// means that it will be considered during implicit resolution
scala> implicit val v=2
v: Int = 2
// scope is searched for a implicit value to sue
// v is found as marked implicit
scala> p               
2
// explicit declarations always overrides implicit values
scala> p(1)
1
```
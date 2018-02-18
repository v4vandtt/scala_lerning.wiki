# implicit 매개변수
아래는 이해하기 쉬운 예제이다.
```scala
implicit val x: Int = 100
def plus(p1: Int)(implicit p2: Int) = p1 + p2
println(plus(10))  // 110
println(plus(10)(10))  // 20
```
기본 예제에서 문제는 다음과 같다.
Int 형 다른 implicit x2 가 존재 하면 문제가 생긴다.
컴파일러가 Int 형 암시적 변수를 찾는데 어떤 int 형 변수를 쓸지 모르기 때문에 아래는 오류가 나온다.
```scala
implicit val x: Int = 100
implicit val x2: Int = 230
def plus(p1: Int)(implicit p2: Int) = p1 + p2
println(plus(10))  // 110
println(plus(10)(10))  // 20
```
보면  x, x2 두개가 있으니 어떤걸 써야할지 모른다. 고쳐라.
```scala
scala> println(plus(10))  // 110
<console>:13: error: ambiguous implicit values:
 both value x of type => Int
 and value x2 of type => Int
 match expected type Int
              println(plus(10))  // 110
                          ^
```

코드 가독성을 떨어트릴 수 있으니 주의해서 사용
개별 파라미터가 범위가 아니라 '전체' 파라미터를 범위로 한다.

다른 예제를 보자.

미리 매개변수를 정의
```scala
class A
class B
implicit val b = new B;
```

호출 당하는 함수쪽에서 인자를 implicit 로 설정
```scala
def test(a: A, implicit b:B)
```

함수 b 인자 없이 호출
```scala
test(a)
```


# implicit 클래스
암시적 클래스(implicit class) 키워드는 클래스가 범위내에 있을 때 클래스의 기본 생성자를 암시적으로 변환에 사용할 수 있게 한다.
사용법은 암시 적 클래스를 만들려면 implicit키워드를 적절한 클래스 앞에 놓기 만하면 됩니다.

```scala
object IntUtils {
  implicit class Fishies(val x: Int) {
    def fishes = "Fish" * X
  }
}
> import IntUtils._
> println(3.fishes)
```

다른 객체, 클래스 또는 트레이트에 정의 되어야 한다.
유용한 메소드를 기존 클래스에 추가하는 훌륭한 방법이다. 주의 깊게 사용해야 한다.

# 
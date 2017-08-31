# implicit 매개변수
코드 가독성을 떨어트릴 수 있으니 주의해서 사용
개별 파라미터가 범위가 아니라 '전체' 파라미터를 범위로 한다.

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
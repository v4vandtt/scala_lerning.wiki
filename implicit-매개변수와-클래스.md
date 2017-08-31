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